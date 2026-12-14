# payments-api

[Português](README.pt.md) · English

Created by the platform's `onboard-app` (platform-gitops) from its service skeleton.
Owned by `platform`.

```
push to main ─▶ ci-templates service-release: build ▶ test ▶ scan ▶ push to ECR apps/payments-api
             ─▶ pull request in app-gitops pinning the digest (apps/payments-api/values.yaml)
             ─▶ merge ─▶ Argo CD deploys it in app-payments-api, behind the gateway at /payments-api
```

| Endpoint | |
|---|---|
| `GET /` | `{"service":"payments-api","message":"…","pod":"<pod name>"}` |
| `GET /healthz` | 200 while the process is alive — liveness |
| `GET /readyz` | 200 while serving, 503 once shutting down — readiness |

## What the platform expects of a service

- **Listens on 8080**, with **`/healthz` and `/readyz`**: the service chart's defaults.
- **A numeric non-root user** (`USER 65532`) and **a read-only root filesystem**.
- **No HIGH or CRITICAL vulnerability with a fix available**: the release scan fails
  before anything is pushed.

## Where it lives on the platform

| | |
|---|---|
| How it runs | `apps/payments-api/values.yaml` in app-gitops |
| Namespace and Application | `tenants/registry/payments-api.yaml` in platform-gitops |
| Image | ECR `apps/payments-api`, tag = commit |
| Release secrets | `ECR_PUSH_ROLE_ARN`, `GITOPS_APP_CLIENT_ID`, `GITOPS_APP_PRIVATE_KEY`, set by onboard-app |

## Locally

```bash
docker build -t payments-api . && docker run --rm -p 8080:8080 payments-api
curl localhost:8080/
```
