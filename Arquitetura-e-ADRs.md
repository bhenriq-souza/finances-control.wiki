# Arquitetura e ADRs

ADRs completos em [docs/adr/](https://github.com/bhenriq-souza/finances-control/tree/main/docs/adr).

## Decidido

| ADR | Decisão |
|---|---|
| [ADR-0000](https://github.com/bhenriq-souza/finances-control/blob/main/docs/adr/ADR-0000-hosting.md) | Hospedagem no cluster K3s homelab, deploy via GitOps existente |
| [ADR-0002](https://github.com/bhenriq-souza/finances-control/blob/main/docs/adr/ADR-0002-backend.md) | Backend Node/TS + Express 5 + OpenAPI, repo novo `finances-control-backend` no padrão `ts-express-app` + pacotes `@bhs-dev`; `control-backend` (2025, MongoDB) arquivado como referência |
| [ADR-0003](https://github.com/bhenriq-souza/finances-control/blob/main/docs/adr/ADR-0003-architecture-style.md) | **Monolito modular** com fronteiras verificadas por gate automatizado; extração de serviço só sob gatilhos explícitos |
| [ADR-0004](https://github.com/bhenriq-souza/finances-control/blob/main/docs/adr/ADR-0004-database.md) | PostgreSQL 16 do cluster + TypeORM com migrations; database dedicado à app |
| [ADR-0005](https://github.com/bhenriq-souza/finances-control/blob/main/docs/adr/ADR-0005-queue.md) | **Eventos de domínio in-process** desde o dia 1; `pg-boss` sobre o PostgreSQL para trabalho assíncrono; broker dedicado adiado |

## Em aberto

| ADR | Pendência | Tarefa |
|---|---|---|
| [ADR-0001](https://github.com/bhenriq-souza/finances-control/blob/main/docs/adr/ADR-0001-frontend.md) | Stack do frontend | FC-001 |
| [ADR-0006](https://github.com/bhenriq-souza/finances-control/blob/main/docs/adr/ADR-0006-auth.md) | **Draft**: Firebase Auth (email/senha + Google) + RBAC próprio | FC-003 |

## Módulos do backend (ADR-0003)

`identity` (F001) · `accounts` (F002) · `expenses` (F003) · `statements` (F004) · `earnings` (F005) · `reporting` · `imports` · `platform`

**Regras de fronteira:** acesso só pela interface pública do módulo; sem acesso a repositórios/entidades de outro módulo; efeitos que não são invariantes viajam como evento de domínio; `reporting` é o único autorizado a ler múltiplos contextos (somente leitura); tudo verificado por gate no CI.

## A regra que orienta o desenho

> **Invariantes financeiras resolvem-se na mesma transação.** Saldo de conta, limite disponível de cartão e geração de parcelas nunca dependem de processamento assíncrono — consistência eventual aqui permitiria decidir sobre dados incorretos (duas despesas concorrentes validando contra o mesmo limite desatualizado).

O assíncrono fica reservado ao que de fato o exige: importação de CSV e jobs agendados (Aberto→Vencido, fechamento de fatura, recorrência mensal).

## Visão de componentes (alvo da Fase 1)

```
[Browser] → Traefik (finances.dev.homelab.local)
              → finances-control-backend (dev-apps)  ← processo único, módulos internos
                  → PostgreSQL 16 (dev-apps, DB dedicado; também backend do pg-boss)
                  → Firebase Auth (validação de ID token)

GitHub push (develop) → Actions (WIF/OIDC) → Artifact Registry → commit no homelab-gitops → Argo CD sync
```

## Caminho evolutivo previsto

`eventos in-process` → `pg-boss` (jobs e agendamento) → `outbox` (quando houver consumidor fora da transação) → `broker dedicado` (BullMQ+Redis, só sob gatilho). O primeiro candidato a virar processo separado é o **worker de importação de CSV**.
