# Runbook

## checkout-prod видит новый коммит, но в ConfigMap остался прежний баннер

- **Где проверить.** В `argocd app get checkout-prod --show-operation` смотрим SyncWindow, Sync Status и время последней операции. В Radar открываем `argocd/checkout-prod` и сравниваем `status.sync.revisions[1]` с хешем `checkout-config/main`. Если они совпадают, сверяем `status.operationState.syncResult.revisions[1]`. В `checkout-prod/checkout-config` проверяем только `data.PODINFO_UI_MESSAGE`.
- **Причина.** При `Sync Denied` смотрим `argocd proj windows list checkout`. В учебном случае каждую минуту начиналось новое часовое окно deny для checkout-prod. Пока оно действовало, Argo CD видел правку и сохранял предыдущий успешный результат Sync.
- **Исправление.** Согласовываем окончание заморозки с платформой. Через PR в `argocd-platform` убираем из `projects/checkout.yaml` только согласованное временное окно. Ждём, когда `projects` прочитает коммит и появится `Sync Allowed`. Проверяем, что у checkout-prod последняя операция завершилась с `Succeeded`, её вторая ревизия совпала с коммитом баннера, а значение в ConfigMap совпало с `message` в `helm/prod.yaml`. Запущенный процесс получает переменную окружения при старте и может показывать старый текст.
- **Профилактика.** Перед включением окна сверяем расписание и длительность, назначаем время снятия запрета и ответственного.
- **Кто отвечает.** Команда checkout сверяет ревизии и текст. Команда платформы меняет окно и подтверждает возобновление синхронизации.
