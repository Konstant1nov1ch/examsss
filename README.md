Пинчук Константин Константинович M4106



Развёртывание `exam-web` в namespace `exam-k8s`: Namespace, ConfigMap с `index.html`,
Deployment (2 реплики, probes, resources, монтирование HTML из ConfigMap) и
ClusterIP-Service `8080→80`.

Проверено локально в реальном кластере (k3s в Docker): `apply` → оба пода `Running`,
`port-forward 8080:8080` + `curl localhost:8080` → **HTTP 200** со страницей из ConfigMap.

Подробности и команды — [task1-k8s/README.md](task1-k8s/README.md).

```bash
kubectl apply -f task1-k8s/
kubectl get all -n exam-k8s
kubectl -n exam-k8s port-forward service/exam-web-service 8080:8080
curl http://localhost:8080
```

---

## Задание 2 — (`task2-ctf/`)

Цель: `http://89.169.160.128:8080`. Флаг получен под админской учётной записью.

**Флаг:** `ITMO{sql_injection_to_unsigned_jwt_admin}`

Цепочка: **SQL Injection** (SQLite, обход логина `' OR 1=1 -- -`) →
**JWT `alg:none`** (подделка токена с `role:admin` без подписи) → доступ к `/admin`.

