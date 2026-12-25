# Catalog canary migration and release checks

Team Catalog owns `catalog-config` and its release PRs. The platform team owns the chart pins, Argo CD policy, synthetic traffic and the two shared checks. Run the Kubernetes checks below as a platform operator in the local `kind-argocd` lab. Team members use Argo CD with their own login.

## Migration gates

1. Review and merge the Catalog values first. With v1.0.0, dev stays at one pod and prod scales from two to four without a pod template change. Verify both Deployments are available and both Services still return 6.7.0. Stop if the source revision or objects differ.
2. Merge the platform dev change. It adds Catalog-only traffic under the existing loadgen Application and enables the three Catalog actions. The generator uses separate, bounded, sequential GETs to the existing Services. It inherits the loadgen namespace policy. Catalog namespaces stay outside the mesh.
3. Verify dev first. The v2.0.0 Rollout must serve the same image and keep the database reference, message and migration hook. With one replica dev moves directly to 100%. Verify the new rollout hash, endpoint readiness, traffic and both metrics below. Check the prod Deployment still has four ready replicas. Resolve any discrepancies before approving the prod change.
4. Only then review the prod chart pin. Recheck the latest merged platform state and CI. Do not merge it while any release is in progress. The first Rollout creates a baseline. Its initial health does not prove that an analyzed version update has run.

Each chart switch uses `PruneLast=true` with automated sync. The original Deployment can be pruned in the final wave after the new resources are healthy. Reserve space for both sets of pods during overlap (up to eight Catalog pods in prod). Both controllers use the existing Service selector and the same image. Keep the Service, namespace and Application in place. Do not use force, replace, or manual deletion. Check the rendered diff and stop if the Service or selector would be replaced.

Before either chart switch, watch endpoints in one terminal and repeatedly test the Service in another. Set `ns` to the environment being migrated. A proxy GET checks the internal Service and does not require a public route.

```bash
ns=catalog-dev
kubectl --context kind-argocd -n "$ns" get endpointslice -l kubernetes.io/service-name=catalog -w
```

```bash
ns=catalog-dev
while true; do
  date -Is
  kubectl --context kind-argocd --request-timeout=4s get --raw "/api/v1/namespaces/$ns/services/http:catalog:http/proxy/" | jq -e '{version, hostname}'
  sleep 1
done
```

Stop the loop with Ctrl+C. If any check fails, hold subsequent merges. Recovery is described below.

## Readiness and metrics

Run for dev and repeat for prod after its own migration. Check the config SHA in source 2 and the chart tag in source 1. Expect no old Deployment after sync. Require a healthy Rollout, ready Service endpoints and unchanged checkout versions.

```bash
ns=catalog-dev
argocd app get "$ns" -o json | jq '[.spec.sources[0].targetRevision,.status.sync.revisions[1],.status.sync.status,.status.health.status]'
kubectl --context kind-argocd -n "$ns" get deploy,rollout,rs,svc
kubectl --context kind-argocd -n "$ns" get pods -l app.kubernetes.io/name=catalog -L rollouts-pod-template-hash
kubectl --context kind-argocd -n loadgen get deploy catalog-loadgen
kubectl --context kind-argocd get rollouts -A
```

Wait for a full one-minute window of samples. Test the stable hash below. During an update use `.status.currentPodHash` for the candidate. Use the live templates to avoid testing a different query.

```bash
hash=$(kubectl --context kind-argocd -n "$ns" get rollout catalog -o jsonpath='{.status.stableRS}')
function query_catalog_prometheus() {
  curl -fsSG http://localhost:9090/api/v1/query --data-urlencode "query=$1" |
    jq -e 'if .status == "success" and (.data.result | length > 0) and all(.data.result[]; (.value[1] | test("^(NaN|[+-]?Inf)$") | not)) then .data.result else error("missing or invalid data") end'
}
function check_catalog_signals() {
  local filter name expr
  [[ "$ns" =~ ^catalog-(dev|prod)$ && -n "$hash" ]] || return 1
  filter="namespace=\"$ns\",app_kubernetes_io_name=\"catalog\",rollouts_pod_template_hash=\"$hash\""
  query_catalog_prometheus "up{$filter}" || return 1
  query_catalog_prometheus "sum(rate(http_requests_total{$filter}[1m]))" || return 1
  query_catalog_prometheus "sum(rate(http_request_duration_seconds_count{$filter,path=\"root\"}[1m]))" || return 1
  query_catalog_prometheus "count_over_time(http_request_duration_seconds_bucket{$filter,le=\"+Inf\"}[1m])" || return 1
  for name in success-rate latency; do
    expr=$(kubectl --context kind-argocd get clusteranalysistemplate "$name" -o jsonpath='{.spec.metrics[0].provider.prometheus.query}') || return 1
    printf '%s\n' "$name"
    query_catalog_prometheus "$(printf '%s' "$expr" | sed -e "s/{{args.namespace}}/$ns/g" -e 's/{{args.app}}/catalog/g' -e "s/{{args.new-hash}}/$hash/g")" || return 1
  done
}
check_catalog_signals
```

Require one healthy target per ready pod, nonzero root traffic, at least two samples per active series, success rate at least 0.95 and finite p95 at most 0.5 seconds. Empty results, NaN and probe-only traffic fail the readiness gate. The shared checks include probes and scrapes. Do not infer user traffic from those checks alone.

## Controlled release after both gates pass

Use a separately approved image-only PR in Catalog dev, verify the image, then use the same image in prod. Record the previous config SHA and image first. Watch the release before merging. Pod shares of 1/4, 2/4 and 3/4 approximate traffic shares. The first timed pause starts background analysis for the Latest hash. No manual promotion is expected.

```bash
ns=catalog-prod
kubectl argo rollouts get rollout catalog --context kind-argocd -n "$ns" --watch
```

In another terminal, match the AnalysisRun to the new revision and hash. Expect both metrics to succeed, the old ReplicaSet to scale down, four new ready replicas and a matching event. In Radar, inspect the Catalog Service, endpoints, Rollout, ReplicaSets, events, traffic from catalog-loadgen and both checkout Rollouts.

```bash
ns=catalog-prod
kubectl --context kind-argocd -n "$ns" get analysisrun --sort-by=.metadata.creationTimestamp
read -r -p "New AnalysisRun name> " run
kubectl --context kind-argocd -n "$ns" get analysisrun "$run" -o json | jq '.status | {phase,metrics:[.metricResults[]? | {name,phase,successful,failed,error,measurements}]}'
kubectl --context kind-argocd -n release-log logs deploy/release-log --since=30m | jq -Rc 'sub("^[^ ]+ ";"") | fromjson? | select(.namespace=="catalog-prod" and .rollout=="catalog") | {namespace,rollout,event,image}'
argocd app get catalog-prod -o tree=detailed
```

## Troubleshooting and recovery

- AnalysisRun Error or no samples. Inspect the failed measurement time. In Prometheus Targets check port 9898, /metrics and the scrape annotations. Compare the pod hash with the query and check the generator. Replay the query at the measurement time. Never convert missing data to success.
- Stalled release. Inspect the current step, pause duration, rollout conditions, PreSync hook and events. Investigate unavailable pods and scheduling before retrying.
- PermissionDenied. Verify the actual team login and project. A visible action is not proof of permission. Run the policy check below as the platform operator. Catalog may resume, abort and retry only in project catalog. Restart, promote-full, skip and pause are disallowed. Test execution only in a separately authorized exercise.
- No endpoints or failed HTTP checks. Compare the Service selector, target port, readiness and EndpointSlice addresses. Check for competing owners, missing configuration and image-pull errors. Keep the old healthy pods available.
- If a chart migration fails, restore only the affected Application pin to v1.0.0 via a reviewed PR, keeping PruneLast enabled in both directions. Verify Deployment readiness, endpoints and HTTP before any further changes. If sync is stuck, involve the platform operator. Avoid deleting the Application. Revert the Catalog values only after the old controller is healthy.
- If a later release fails, confirm stable traffic first. Revert the precise image change via a Catalog PR. An automatic abort does not correct Git. If the bad image already became stable, the revert is another release. Verify availability, metrics and checkout health again.

```bash
kubectl --context kind-argocd -n catalog-prod describe rollout catalog
kubectl --context kind-argocd -n catalog-prod get events --sort-by=.metadata.creationTimestamp
kubectl --context kind-argocd -n catalog-prod get svc catalog -o jsonpath='{.spec.selector}{"\n"}{.spec.ports}'
kubectl --context kind-argocd -n catalog-prod get endpointslice -l kubernetes.io/service-name=catalog
for obj in catalog/catalog-dev catalog/catalog-prod checkout/checkout-prod platform/argocd; do
  for verb in resume abort retry restart promote-full; do
    printf '%s %s ' "$obj" "$verb"
    argocd admin settings rbac can catalog-dev "action/argoproj.io/Rollout/$verb" applications "$obj" --namespace argocd --context kind-argocd
  done
done
```
