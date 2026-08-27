# Roadmap

Fonte de verdade: [docs/roadmap.md](https://github.com/bhenriq-souza/finances-control/blob/main/docs/roadmap.md). Tarefas detalhadas no [backlog](https://github.com/bhenriq-souza/finances-control/blob/main/docs/backlog.md) e no board.

## Fases

| Fase | Objetivo | Estado |
|---|---|---|
| **0 — Fundações** | Repos, board, wiki, kit agentic no backend, ADRs abertos decididos | 🔄 em andamento |
| **1 — Walking skeleton** | Health endpoint → imagem → Artifact Registry → Argo CD → `finances.dev.homelab.local` + DB dedicado. Primeira validação ponta a ponta do CI/CD do homelab | ⏳ |
| **2 — Domínio por fatias** | F001 usuários/auth → F002 contas/cartões → F003 despesas → F004 faturas → F005 receitas → saldo previsto/relatórios → importação CSV. Cada fatia nasce como spec formal | ⏳ |
| **3 — Frontend** | Após ADR-0001; repo próprio, mesmo pipeline | ⏳ |
| **4 — Promoção a prd** | Gates dev→prd, backup do PostgreSQL antes de dados reais | ⏳ |

## Contínuo

- Implementar pacotes `@bhs-dev` faltantes conforme necessidade (`logger`, `middlewares` primeiro)
- Registrar toda decisão relevante como ADR no hub
