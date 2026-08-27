# Arquitetura e ADRs

ADRs completos em [docs/adr/](https://github.com/bhenriq-souza/finances-control/tree/main/docs/adr).

## Decidido

| ADR | Decisão |
|---|---|
| [ADR-0000](https://github.com/bhenriq-souza/finances-control/blob/main/docs/adr/ADR-0000-hosting.md) | Hospedagem no cluster K3s homelab, deploy via GitOps existente |
| [ADR-0002](https://github.com/bhenriq-souza/finances-control/blob/main/docs/adr/ADR-0002-backend.md) | Backend Node/TS + Express 5 + OpenAPI, repo novo `finances-control-backend` no padrão `ts-express-app` + pacotes `@bhs-dev`; `control-backend` (2025, MongoDB) arquivado como referência |
| [ADR-0004](https://github.com/bhenriq-souza/finances-control/blob/main/docs/adr/ADR-0004-database.md) | PostgreSQL 16 do cluster + TypeORM com migrations; database dedicado à app |

## Em aberto

| ADR | Pendência | Tarefa |
|---|---|---|
| [ADR-0001](https://github.com/bhenriq-souza/finances-control/blob/main/docs/adr/ADR-0001-frontend.md) | Stack do frontend | FC-001 |
| [ADR-0003](https://github.com/bhenriq-souza/finances-control/blob/main/docs/adr/ADR-0003-architecture-style.md) | Monolito modular vs microservices | FC-002 |
| [ADR-0005](https://github.com/bhenriq-souza/finances-control/blob/main/docs/adr/ADR-0005-queue.md) | Mensageria/filas (recomendação: adiar broker) | FC-002 |
| [ADR-0006](https://github.com/bhenriq-souza/finances-control/blob/main/docs/adr/ADR-0006-auth.md) | **Draft**: Firebase Auth (email/senha + Google) + RBAC próprio | FC-003 |

## Visão de componentes (alvo da Fase 1)

```
[Browser] → Traefik (finances.dev.homelab.local)
              → finances-control-backend (dev-apps)
                  → PostgreSQL 16 (dev-apps, DB dedicado)
                  → Firebase Auth (validação de ID token)

GitHub push (develop) → Actions (WIF/OIDC) → Artifact Registry → commit no homelab-gitops → Argo CD sync
```
