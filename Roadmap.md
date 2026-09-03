# Roadmap

Fonte de verdade: [docs/roadmap.md](https://github.com/bhenriq-souza/finances-control/blob/main/docs/roadmap.md). Tarefas detalhadas no [backlog](https://github.com/bhenriq-souza/finances-control/blob/main/docs/backlog.md) e no board.

## Fases

| Fase | Objetivo | Estado |
|---|---|---|
| **0 — Fundações** | Repos, board, wiki, kit agentic no backend, ADRs abertos decididos | ✅ concluída em 2026-09-03 — ADR-0006 (auth) e ADR-0007 (representação monetária) aceitos |
| **1 — Walking skeleton** | Health endpoint → imagem → Artifact Registry → Argo CD → `finances.dev.homelab.local` + DB dedicado. Primeira validação ponta a ponta do CI/CD do homelab | 🔄 pipeline validado em 2026-08-28; falta o DB dedicado (FCB-006) |
| **2 — Domínio por fatias** | F001 usuários/auth → F002 contas/cartões → F003 despesas → F004 faturas → F005 receitas → saldo previsto/relatórios → importação CSV. Cada fatia nasce como spec formal, com a [análise da planilha legada](https://github.com/bhenriq-souza/finances-control/blob/main/docs/legacy-spreadsheet-analysis.md) como insumo. Modo de trabalho: sessão única com subagentes até a spec `0012`; a revisão dela é o piloto de Agent Teams (FC-007) — ver [[Metodo-Agentic-Driven]] | ⏳ |
| **3 — Frontend** | React 19 + Vite, SPA pura ([ADR-0001](https://github.com/bhenriq-souza/finances-control/blob/main/docs/adr/ADR-0001-frontend.md)); repo próprio `finances-control-frontend`, mesmo pipeline, mesma origem do backend via `/api`; responsivo em desktop, celular e tablet | ⏳ identidade visual (FC-006) pode correr em paralelo à Fase 2 |
| **4 — Promoção a prd** | Gates dev→prd, backup do PostgreSQL antes de dados reais | ⏳ |

**Marco 2026-08-28** — o CI/CD do homelab rodou ponta a ponta pela primeira vez: push em `develop` → imagem no Artifact Registry → commit no GitOps → Argo CD `Synced/Healthy` → `GET finances.dev.homelab.local/health` = 200.

## Contínuo

- Implementar pacotes `@bhs-dev` faltantes conforme necessidade (`logger`, `middlewares` primeiro)
- Registrar toda decisão relevante como ADR no hub
