# Finances Control

Plataforma de controle financeiro pessoal: despesas, receitas, contas bancárias, cartões de crédito, faturas, orçamentos e relatórios — acessível via web — no computador, no celular e no tablet — e hospedada no cluster K3s homelab.

## Navegação

- **[[Requisitos]]** — o que a plataforma faz (F001–F005) e perfis de usuário
- **[[Arquitetura-e-ADRs]]** — decisões de arquitetura e o que ainda está aberto
- **[[Infraestrutura]]** — onde e como a plataforma roda (cluster, CI/CD, deploy)
- **[[Metodo-Agentic-Driven]]** — como o desenvolvimento funciona (specs, backlog, agentes, merge humano)
- **[[Roadmap]]** — fases do projeto e estado atual

## Repositórios

| Repo | Papel |
|---|---|
| [finances-control](https://github.com/bhenriq-souza/finances-control) | Hub: requisitos, ADRs, roadmap, backlog (fonte de verdade dos docs) |
| [finances-control-backend](https://github.com/bhenriq-souza/finances-control-backend) | API backend (Node/TS, Express 5, TypeORM/PostgreSQL) |
| finances-control-frontend | SPA React 19 + Vite, a criar na Fase 3 ([ADR-0001](https://github.com/bhenriq-souza/finances-control/blob/main/docs/adr/ADR-0001-frontend.md)) |
| [homelab-gitops](https://github.com/bhenriq-souza/homelab-gitops) | Deploys via Argo CD no cluster K3s |
| [typescript-common-packages](https://github.com/bhenriq-souza/typescript-common-packages) | Pacotes `@bhs-dev/*` |

> Esta wiki resume e aponta; a fonte de verdade dos documentos é o diretório [`docs/`](https://github.com/bhenriq-souza/finances-control/tree/main/docs) do repo hub.
