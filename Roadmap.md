# Roadmap

Fonte de verdade: [docs/roadmap.md](https://github.com/bhenriq-souza/finances-control/blob/main/docs/roadmap.md). Tarefas detalhadas no [backlog](https://github.com/bhenriq-souza/finances-control/blob/main/docs/backlog.md) e no board.

## Fases

| Fase | Objetivo | Estado |
|---|---|---|
| **0 — Fundações** | Repos, board, wiki, kit agentic no backend, ADRs abertos decididos | ✅ concluída em 2026-09-03 — ADR-0006 (auth) e ADR-0007 (representação monetária) aceitos |
| **1 — Walking skeleton** | Health endpoint → imagem → Artifact Registry → Argo CD → `finances.dev.homelab.local` + DB dedicado. Primeira validação ponta a ponta do CI/CD do homelab | ✅ concluída em 2026-09-17 — pipeline validado em 2026-08-28, DB dedicado e migrations em 2026-09-17 |
| **2 — Domínio por fatias** | F001 usuários/auth → F002 contas/cartões → F003 despesas → F004 faturas → F005 receitas → saldo previsto/relatórios → importação CSV. Cada fatia nasce como spec formal, com a [análise da planilha legada](https://github.com/bhenriq-souza/finances-control/blob/main/docs/legacy-spreadsheet-analysis.md) como insumo. Modo de trabalho: sessão única com subagentes até a spec `0012`; a revisão dela é o piloto de Agent Teams (FC-007) — ver [[Metodo-Agentic-Driven]] | 🔄 F001 concluída em 2026-09-17 (spec `0010` identity); próxima é F002 (spec `0011` accounts) |
| **3 — Frontend** | React 19 + Vite, SPA pura ([ADR-0001](https://github.com/bhenriq-souza/finances-control/blob/main/docs/adr/ADR-0001-frontend.md)); repo próprio `finances-control-frontend`, mesmo pipeline, mesma origem do backend via `/api`; responsivo em desktop, celular e tablet | ⏳ identidade visual (FC-006) pode correr em paralelo à Fase 2 |
| **4 — Promoção a prd** | Gates dev→prd, backup do PostgreSQL antes de dados reais | ⏳ |

**Marco 2026-08-28** — o CI/CD do homelab rodou ponta a ponta pela primeira vez: push em `develop` → imagem no Artifact Registry → commit no GitOps → Argo CD `Synced/Healthy` → `GET finances.dev.homelab.local/health` = 200.

**Marco 2026-09-17** — a aplicação passou a ter estado. Database `finances_dev` e role `finances_app` dedicados no PostgreSQL do cluster, credencial entregue ao pod pelo External Secrets Operator, migrations aplicadas por um initContainer antes de a app subir, e `GET finances.dev.homelab.local/health/ready` respondendo 200 com `database: up`. Formalizado na [spec 0003](https://github.com/bhenriq-souza/finances-control-backend/blob/develop/specs/0003-persistence.md) do backend — ver [[Arquitetura-e-ADRs]].

**Marco 2026-09-17 (segundo)** — a primeira fatia vertical ficou de pé. Um ID token do Firebase chega à aplicação em `dev`, o registro local nasce na primeira requisição autenticada e, sem perfil concedido por um Admin, nenhuma outra rota responde. Verificado no cluster com token real, não só em teste.

## Contínuo

- Implementar pacotes `@bhs-dev` faltantes conforme necessidade (`logger`, `middlewares` primeiro)
- Registrar toda decisão relevante como ADR no hub
