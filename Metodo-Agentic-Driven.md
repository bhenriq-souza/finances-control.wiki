# Método Agentic-Driven

O projeto segue **spec-driven development executado por agentes de IA, com controle humano no merge**. O método vem da pesquisa do MBA/TCC do autor e dos repos `langgraph-agents` (kit enxuto) e `gemini-adk-factory` (baseline corporativo).

## Princípio-raiz

> O comportamento vive em `specs/`, o trabalho vive em `docs/backlog.md`. Não improvise além da spec — tarefa ambígua corrige a spec primeiro.

## Ciclo por tarefa

1. **new-spec** — escreve/revisa a spec normativa e gera tarefas no backlog
2. **implement-task** — branch a partir de `develop` atualizada, implementa exatamente os contratos, escreve os testes mapeados
3. **check** — roda o orquestrador único de quality gates (o CI invoca o mesmo comando)
4. **finish-task** — verifica Definition of Done, rebase, push, abre PR e **para**
5. **Humano** revisa e faz o merge (squash); branch deletada

## Papéis

| Agente faz | Humano faz (exclusivo) |
|---|---|
| Specs/ADRs, backlog, branch, implementação, testes, gates, PR, wiki/docs | Aprovar spec (`draft`→`approved`), revisar PR, **merge**, decidir deploy/release |

## Artefatos por repo de código

- `AGENTS.md` — manual único (CLAUDE.md é um stub apontando para ele)
- `specs/NNNN-*.md` — 8 seções fixas, IDs rastreáveis `AC-*`/`INV-*`/`ERR-*` citados em código e testes
- `specs/adr/` — ADRs imutáveis (aqui, os ADRs de produto vivem no hub)
- `docs/backlog.md` — tarefas **What / Where / Done when**; toda tarefa referencia um `AC-*` ou `INV-*`
- 1 tarefa = 1 branch = 1 PR; Conventional Commits com rodapé `Task: T-xxxx-yy`
- Branch protection: 1 aprovação, required check (**ativação faseada** — habilitar o required check só depois do 1º PR de tooling, senão deadlock)

## Regras de conduta

- Nunca inventar resultado de teste — colar o resumo real
- Tarefa ambígua → parar e corrigir a spec em PR separado
- Nunca afrouxar gate para passar; supressões explícitas e justificadas
- Nunca commitar secrets; deploy exige confirmação humana
- **Documentação e wiki sempre atualizadas**: toda mudança de decisão, fase, backlog ou infra atualiza os docs afetados no mesmo PR e a wiki logo após o merge — wiki defasada é defeito, não dívida

## Controle do trabalho neste projeto

- Backlog de alto nível: [docs/backlog.md do hub](https://github.com/bhenriq-souza/finances-control/blob/main/docs/backlog.md), espelhado como **issues** (`FC-*` no hub, `FCB-*` no backend, `FCF-*` no frontend quando o repo existir) e agregado no **board** (GitHub Projects v2)
- O kit completo é instalado em cada repo de código na tarefa de seed — feito no backend (FCB-001); o `finances-control-frontend` receberá o mesmo kit ao ser criado (Fase 3)
