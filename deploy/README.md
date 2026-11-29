# deploy/

Manifests de l'application, synchronisés par Argo CD (Application `kube-app` du repo kube-infra) (#55).
kustomize : une base commune et un overlay par environnement.

```
deploy/
├── base/              Deployment, Service, ConfigMap, PodDisruptionBudget, Job de migration, ServiceMonitor
└── overlays/
    ├── local/         kind : APP_URL https://app.127.0.0.1.sslip.io
    └── prod/          AWS : APP_URL https://app.<IP publique de kube-1>.sslip.io
```

## Ce qui est déployé

| Ressource | Rôle |
|---|---|
| Deployment `kube-app` | 3 replicas, anti-affinité requise sur `kubernetes.io/hostname` : une copie par nœud |
| Service `kube-app` | `http` 80 → 8080 (Ingress `app` de kube-infra), `metrics` 9090 (Prometheus, #58) |
| ConfigMap `kube-app-config` | config non sensible (base, logs sur stderr, session en cookie) |
| Job `kube-app-migrate` | `php artisan migrate --force`, une fois par synchronisation, avant le Deployment |
| PodDisruptionBudget | au moins 2 copies pendant un drain de nœud |
| ServiceMonitor `kube-app` | Prometheus lit `/metrics` (port 9090) de chaque replica toutes les 30 s (#58) |

Secrets, scellés dans kube-infra (`platform/kube-app`) : `kube-app-secrets` (`APP_KEY`, `DB_PASSWORD`) et
`ghcr-pull` (pull de l'image privée, #38).

- Sondes : `startupProbe`, `readinessProbe` et `livenessProbe` sur `/healthz` (ne touche pas la base).
- Conteneur non-root (UID 33), sans élévation de privilèges ni capabilities, requests et limits :
  conforme aux ValidatingAdmissionPolicies.
- `/metrics` répond seulement sur le port 9090 ; sur le port 8080 (celui de l'Ingress), Apache renvoie 403.
- Mise à jour : `maxSurge: 0`, `maxUnavailable: 1` (avec l'anti-affinité, un 4e pod n'aurait pas de nœud).

## Image

`ghcr.io/killianbelet/kube-app:<SHA>`, construite par `.github/workflows/image.yml`. Après un push sur `develop`,
la CI écrit le SHA dans `deploy/base/kustomization.yaml` (`newTag`) ; Argo CD déploie la nouvelle image.

## Vérifier

```bash
kubectl kustomize deploy/overlays/local            # rendu, sans cluster
kubectl -n app get pods -o wide                     # 3 pods Running, un par nœud
kubectl -n app get job kube-app-migrate             # Complete
curl -k https://app.127.0.0.1.sslip.io/healthz      # ok
curl -k -o /dev/null -w '%{http_code}\n' https://app.127.0.0.1.sslip.io/metrics   # 403
```

Métriques : dans Prometheus (`/targets`), le job `kube-app` a 3 targets `up` ; dans Grafana, dashboard
« Application kube-app » (dossier kube12, repo kube-infra).

| Métrique | Source |
|---|---|
| `app_up`, `app_db_up`, `app_counter_total` | `/metrics` de l'app (`routes/web.php`) |
| requêtes, latence, erreurs | Traefik (`traefik_service_requests_total`, `traefik_service_request_duration_seconds`) : PHP ne garde rien entre deux requêtes |
