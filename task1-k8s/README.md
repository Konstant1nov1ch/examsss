
## Состав

| Файл | Объект |
|------|--------|
| [01-namespace.yaml](01-namespace.yaml)   | Namespace `exam-k8s` |
| [02-configmap.yaml](02-configmap.yaml)   | ConfigMap `exam-web-html` с `index.html` |
| [03-deployment.yaml](03-deployment.yaml) | Deployment `exam-web` (2 реплики) |
| [04-service.yaml](04-service.yaml)       | Service `exam-web-service` (ClusterIP) |

### Ключевые параметры

- **Deployment** `exam-web`: образ `nginx:1.27-alpine`, `replicas: 2`,
  `containerPort: 80`, `readinessProbe` + `livenessProbe` (HTTP GET `/`),
  заданы `resources.requests` и `resources.limits`.
  `index.html` подключается из ConfigMap через `volumeMounts` + `subPath`.
- **Service** `exam-web-service`: тип `ClusterIP`, порт `8080` → `targetPort: 80`,
  селектор `app: exam-web`.

## Применение

```bash
kubectl apply -f .
```

## Проверка

```bash
kubectl get all -n exam-k8s
```

Проброс порта:

```bash
kubectl -n exam-k8s port-forward service/exam-web-service 8080:8080
```

```bash
curl http://localhost:8080
```

В ответе вернётся HTML-страница из ConfigMap 

## Удаление

```bash
kubectl delete namespace exam-k8s
```
