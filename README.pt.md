# payments-api

Português · [English](README.md)

Criado pelo `onboard-app` da plataforma (platform-gitops) a partir do skeleton de
serviço. Time dono: `platform`.

```
push na main ─▶ ci-templates service-release: build ▶ test ▶ scan ▶ push para o ECR apps/payments-api
             ─▶ pull request no app-gitops fixando o digest (apps/payments-api/values.yaml)
             ─▶ merge ─▶ o Argo CD faz o deploy em app-payments-api, atrás do gateway em /payments-api
```

| Endpoint | |
|---|---|
| `GET /` | `{"service":"payments-api","message":"…","pod":"<nome do pod>"}` |
| `GET /healthz` | 200 enquanto o processo está vivo — liveness |
| `GET /readyz` | 200 enquanto atende, 503 depois que começa a desligar — readiness |

## O que a plataforma espera de um serviço

- **Escutar na porta 8080**, com **`/healthz` e `/readyz`**: os padrões do chart service.
- **Um usuário numérico, não root** (`USER 65532`) e **sistema de arquivos raiz
  somente leitura**.
- **Nenhuma vulnerabilidade HIGH ou CRITICAL com correção disponível**: o scan do
  release falha antes de qualquer push.

## Onde ele fica na plataforma

| | |
|---|---|
| Como ele roda | `apps/payments-api/values.yaml` no app-gitops |
| Namespace e Application | `tenants/registry/payments-api.yaml` no platform-gitops |
| Imagem | ECR `apps/payments-api`, tag = commit |
| Segredos do release | `ECR_PUSH_ROLE_ARN`, `GITOPS_APP_CLIENT_ID`, `GITOPS_APP_PRIVATE_KEY`, definidos pelo onboard-app |

## Localmente

```bash
docker build -t payments-api . && docker run --rm -p 8080:8080 payments-api
curl localhost:8080/
```
