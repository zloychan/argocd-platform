# Checkout release runbook

The platform team owns delivery settings and the webhook. Team-checkout owns release PRs, rollout decisions and incident notes. For this lab the Argo CD account is `checkout-dev` and its project is `checkout`. It covers both `checkout-dev` and `checkout-prod`.

## Check the platform before enabling checkout subscriptions

The platform operator works in the kind-argocd context. Merge the platform PR first. Confirm that root and namespaces have reconciled the new platform commit and that the release-log Application exists. Wait for the three applications and check the Service has a ready endpoint on port 8080.

```bash
argocd app wait argocd --sync --health --timeout 300
argocd app wait release-log --sync --health --timeout 300
argocd app wait argo-rollouts --sync --health --timeout 300
kubectl -n release-log get deploy,service,pods
kubectl -n release-log get endpointslice -l kubernetes.io/service-name=release-log
kubectl -n argo-rollouts get cm argo-rollouts-notification-configmap -o json | jq '.data | keys'
kubectl -n argo-rollouts get cm argo-rollouts-config -o json | jq -r '.data.trafficRouterPlugins'
```

Expect the release-log webhook, both templates and both triggers. Keep the Gateway API plugin at v0.17.0. Verify team access below before merging the checkout PR. If a check fails, keep subscriptions off and fix the platform PR first.

After the checkout merge, check that both Applications have reconciled the merged config SHA and are healthy. Expect two subscriptions per Rollout, deadline abort enabled only in prod and the same images as before. A subscription alone need not generate a new release event.

```bash
for ns in checkout-dev checkout-prod; do
  argocd app get "$ns" -o json | jq '[.status.sync.revisions[1],.status.sync.status,.status.health.status]'
  kubectl -n "$ns" get rollout checkout -o json | jq '{
    image: .spec.template.spec.containers[0].image,
    subscribed: [.metadata.annotations | keys[] | select(endswith(".release-log"))],
    abortOnDeadline: (.spec.progressDeadlineAbort // false)
  }'
done
```

## Who may do what

The team retains application read and sync, log read and project read. Its only resource actions are on Rollouts in project `checkout`. Use the team login for decisions. Kubernetes permissions are separate.

| Action | Team-checkout | Platform team |
| --- | --- | --- |
| Resume one reviewed pause | Yes | Yes |
| Abort an unsafe release | Yes | Yes |
| Retry after an abort | Yes | Yes |
| Restart, skip a step or promote-full | No | Escalate for incident review |
| Change RBAC, analysis templates or notification destinations | Propose a PR | Review and manage through Git |

### Check access after the platform change

For both checkout apps expect Yes for resume, abort and retry and No for the others. Every action on the catalog app must return No. Run the loop without shell errexit since a normal denial exits with code 1. Stop on any unexpected answer or CLI error.

```bash
for scope in checkout/checkout-dev checkout/checkout-prod catalog/catalog-dev; do
  for verb in resume abort retry restart promote-full skip-current-step pause; do
    printf '%s %s ' "$scope" "$verb"
    argocd admin settings rbac can checkout-dev "action/argoproj.io/Rollout/$verb" applications "$scope" --namespace argocd --context kind-argocd
  done
done
```

Use a **separate terminal** for the team login. Enter the password only at the prompt. The local Traefik certificate is self-signed. Use the insecure option only on this local lab endpoint.

```bash
team_config="$HOME/.config/argocd/m08-team"
argocd login argocd.localtest.me:8443 --grpc-web --insecure --username checkout-dev --config "$team_config"
argocd account get-user-info --config "$team_config"
argocd account can-i get applications checkout/checkout-prod --config "$team_config"
argocd account can-i get applications catalog/catalog-dev --config "$team_config"
argocd app actions list checkout-prod --kind Rollout --resource-name checkout --config "$team_config"
```

Expect the team identity, then yes and no. In Argo CD 3.5.6, `account can-i` rejects detailed `action/...` verbs. The action list shows availability for the current rollout state. Neither proves authorization for a named action. Confirm actual execution only during an approved release or drill. Never probe a denial by trying a disruptive operation in prod.

## Ship one change

Run the team commands from the terminal with the verified team login.

1. In `~/Desktop/platform/checkout-config`, start with a clean working tree and create a branch from the latest `origin/main`. For an image release, edit only `image.tag` in `helm/dev.yaml` or `helm/prod.yaml`. Review the diff and open a PR for the chosen environment.
2. Render with the chart tag pinned in `argocd-platform/apps/checkout-<env>.yaml`. Dev uses Gateway API and prod uses Istio. Check the image, steps, routing, analysis and both release-log annotations. Review dev before promoting a change to prod.
3. After review and merge, confirm that Argo CD sees the config commit in the second source. Check the operation revision too. If an older operation is still running, ask the platform team to investigate before retrying.
4. Watch the Rollout and its AnalysisRun. A synced Application only confirms agreement with Git. Check traffic, the stable hash, the image and ready replicas before declaring success.

```bash
argocd app get checkout-prod -o tree=detailed --config "$team_config"
argocd app get checkout-prod -o json --config "$team_config" | jq '[.status.sync.revisions[1], .status.operationState.syncResult.revisions[1], .status.operationState.phase]'
argocd app actions list checkout-prod --kind Rollout --resource-name checkout --config "$team_config"
```

## A release is paused

Dev has timed pauses at 20% and 50%. Prod first holds one canary for requests with `x-canary: true`. Check the candidate image and responses through the Istio gateway. Normal traffic should still reach stable. If the test passes and the team approves, resume once. The subsequent 5%, 25% and 50% pauses last two minutes each. Successful analysis does not shorten them.

```bash
argocd app actions run checkout-prod resume --kind Rollout --group argoproj.io --namespace checkout-prod --resource-name checkout --config "$team_config"
```

For a future approved `6.13.0` prod release, use the PR process above. In a separate Ubuntu terminal, have the platform operator run `kubectl -n istio-ingress port-forward svc/istio-ingress 8090:80`. Compare the responses with and without the header. Expect the current stable version without the header and 6.13.0 with it.

```bash
curl -fsS -H 'Host: checkout.localtest.me' http://127.0.0.1:8090/ | jq '{version,hostname}'
curl -fsS -H 'Host: checkout.localtest.me' -H 'x-canary: true' http://127.0.0.1:8090/ | jq '{version,hostname}'
```

## Check the analysis and release log

Use the Argo CD resource tree or ask the platform operator for the read-only checks below on `kind-argocd`. Match the AnalysisRun hash to the new ReplicaSet. Inspect phase, message and measurements. Failed measurements indicate a threshold breach. An Error can mean missing samples or a provider failure. Check Prometheus targets and query the canary hash at the measurement time. Continue watching later steps even if the background analysis ends early.

```bash
kubectl argo rollouts get rollout checkout -n checkout-prod
kubectl -n checkout-prod get analysisrun --sort-by=.metadata.creationTimestamp
read -r -p "AnalysisRun name> " run
kubectl -n checkout-prod get analysisrun "$run" -o json | jq '.status | {phase,metrics:[.metricResults[]? | {name,phase,successful,failed,error}]}'
kubectl -n release-log logs deploy/release-log --since=30m | jq -R 'sub("^[^ ]+ ";"") | fromjson? | select(.namespace=="checkout-prod" and .rollout=="checkout") | {event,rollout,namespace,image}'
```

The platform operator checks for a new line with the correct namespace, Rollout name, image and event (`completed` or `aborted`). The log is ephemeral and shared across environments. Correlate it with the release time. Missing events require checking the subscriptions, notification ConfigMap, controller delivery errors and Service endpoints. Never copy credentials or unredacted diagnostic dumps into a PR or incident note.

## Abort, retry or revert

**Abort** a release if traffic is failing, the candidate is wrong or the evidence makes further exposure unsafe. In prod, a 120-second lack of progress can also abort the rollout. An intentional pause is expected. After an abort, verify that traffic has returned to stable, check ready endpoints and test the user-facing route.

```bash
argocd app actions run checkout-prod abort --kind Rollout --group argoproj.io --namespace checkout-prod --resource-name checkout --config "$team_config"
```

**Retry** only after an abort caused by a resolved transient issue, when the desired version is still safe. Confirm the reason, stable capacity and working metrics first. Watch the next attempt from the beginning.

```bash
argocd app actions run checkout-prod retry --kind Rollout --group argoproj.io --namespace checkout-prod --resource-name checkout --config "$team_config"
```

**Revert** a bad release in `checkout-config`. Abort preserves the desired version in Git. From the latest `origin/main`, identify the exact release commit, inspect it and revert it on a new branch. For a merge commit, verify its mainline parent first. For a squash commit, use the following commands after reviewing the SHA. Then review the diff and open a PR.

```bash
cd ~/Desktop/platform/checkout-config
git fetch origin
git status -sb
git log origin/main -5 --oneline -- helm/prod.yaml
read -r -p "Reviewed release commit> " release_sha
git show --stat "$release_sha"
```

Proceed only with a clean working tree and a reviewed single-parent commit containing just the intended change.

```bash
git switch --no-track -c "revert/prod-$release_sha" origin/main
git revert --no-edit "$release_sha"
git diff --check origin/main...HEAD
git diff origin/main...HEAD -- helm/prod.yaml
git push -u origin HEAD
```

After review and merge, confirm the reverted SHA, Synced/Healthy, the stable image and traffic. Record what failed, detection, owner, correction and prevention in `checkout-config/docs/incidents/`.

Escalate to the platform team for denied actions that should be allowed, missing webhook events, unhealthy controllers, unbound routes, failed traffic restoration, ambiguous rollback commits or unavailable metrics. Include the environment, times, commit and rollout revision. Keep self-healing and the existing traffic-weight ownership rules in place.
