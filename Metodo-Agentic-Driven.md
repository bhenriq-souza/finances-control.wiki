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

## Agent Teams — quando usar (decidido em 2026-09-03)

Agent Teams (Claude Code, experimental) põe várias sessões completas para trabalhar como um time: cada teammate tem contexto próprio, não herda a conversa do lead, e o custo em tokens escala linearmente com o número de teammates. Times **não economizam tokens** — compram tempo de calendário e verificação cruzada. Por isso o projeto fixa um gatilho objetivo, registrado no [roadmap, Fase 2](https://github.com/bhenriq-souza/finances-control/blob/main/docs/roadmap.md#fase-2--dom%C3%ADnio-por-fatias-verticais):

- **Até a spec `0012` (expenses)**: sessão única com subagentes. Fase 1 e as specs de identity e accounts são seriais e decisórias.
- **Piloto** ([FC-007](https://github.com/bhenriq-souza/finances-control/issues/13)): a revisão da spec `0012` com três revisores que debatem entre si (domínio vs. planilha legada; ADRs e invariantes; testabilidade). Custo único, sem coordenação de código, com decisão go/no-go registrada.
- **Time de implementação**: só com duas ou mais specs aprovadas ao mesmo tempo em módulos disjuntos (candidatos: expenses, earnings, dispatcher) e agenda humana para revisar PRs em paralelo. Um teammate por módulo, em worktree e branch próprios; `backlog.md`, `openapi.yaml`, migrations e `platform` ficam com o lead.
- **Fase 3**: janela de maior retorno — telas F001–F005 disjuntas e frontend/backend em paralelo sobre o contrato OpenAPI.

As regras acima não mudam o ciclo por tarefa nem os papéis: teammates abrem PRs, o merge continua humano.

## Execução paralela com subagentes — experimento (2026-10-06 a 08, rodadas 1–5)

Antes de um time de implementação, o backend testou **subagentes em paralelo dentro de uma sessão única**. Cada subagente roda num git worktree próprio, implementa uma tarefa e para no commit. O lead revisa o diff contra a spec, roda os gates, abre o PR e resolve no rebase os conflitos de arquivos compartilhados. O merge continua humano.

| Rodada | Tarefas | Resultado |
|---|---|---|
| 1 — 2 subagentes | T-0004-01, T-0012-03 | gates verdes na 1ª tentativa; devolver a tarefa ao subagente só para abrir o PR dobrou o custo dele |
| 2 — 3 subagentes | T-0004-02, T-0012-01, T-0014-01 | gates verdes na 1ª tentativa; ~60–75 mil tokens por subagente; o `npm run check` serial no lead virou o gargalo |
| 3 — 5 subagentes, um banco por worktree | T-0004-03, T-0012-02, T-0014-02, T-0013-01, T-0017-01 | 5 PRs verdes e mergeados; 3 tarefas retomadas: uma por revisão do lead e duas paradas em gate ou em arquivo fora da lista, decididas pelo responsável; ~53–149 mil tokens por subagente; US$ 9,32 no total (5,52 nos subagentes, 3,80 no lead); sem disputa de CPU nem timeout com 5 bancos |
| 4 — 4 subagentes, gate antes do lançamento | T-0002-01, T-0012-04, T-0014-03, T-0018-01 | 4 PRs verdes e mergeados; nenhuma parada em gate ou arquivo; ~3–6 min por subagente, 3 PRs abertos ~24 min após o lançamento; 2 tarefas retomadas: divergência entre tarefas irmãs e um deadlock real pego pelo `npm run check` do lead (corrigido em PR próprio) |
| 5 — 4 subagentes, convenção das irmãs no briefing | T-0012-06, T-0014-04, T-0018-02, FCB-019 (item 3) | 4 PRs verdes e mergeados sem rebase; nenhuma retomada nem parada; ~1–8 min por subagente, os 4 PRs abertos 11 min após o lançamento; `npm run check` do `develop` combinado verde |

**O que mudou depois:**
- O lead abre os PRs.
- Cada worktree pode subir o próprio PostgreSQL de teste.
- `.claude/worktrees/` fica fora dos gates.
- Arquivos compartilhados são aceitos quando a mudança é só acréscimo.
- Worktrees são removidos assim que não são mais necessários.

**O que a rodada 3 ensinou:**
- As paradas não vieram de spec ambígua. Vieram de tarefas que eram as primeiras do seu tipo: o primeiro import entre módulos de domínio, que o gate proibia apesar de a spec exigir, e o primeiro pacote só ESM. Antes de lançar uma tarefa assim, o lead confere o caminho mais curto.
- Spec aprovada e gate podem divergir. Quem corrige o gate é o lead, num PR próprio, e nunca o subagente.
- Tarefas irmãs divergem no que a spec não fixa. O briefing passa a apontar um arquivo de referência.
- A revisão do lead pegou duas regras de fronteira que nunca disparavam: o dependency-cruiser compara o caminho resolvido do pacote.

**O que a rodada 4 ensinou:**
- Conferir antes as tarefas que são as primeiras do seu tipo, e mergear o PR de gate antes de lançar, eliminou as paradas da rodada 3.
- O `npm run check` do lead pegou um deadlock que só aparecia com outros checks em paralelo. Ele continua obrigatório.
- Tarefas irmãs também divergem no comportamento provisório do que a spec deixa para depois. O briefing passa a fixá-lo.
- A mensagem de commit de cada subagente fica no diretório Git do próprio worktree, e o lead confere o `git log -1` antes do PR.
- Permissão negada a um subagente é uma parada: a decisão vai ao responsável.

**O que a rodada 5 ensinou:**
- Fixar no briefing a convenção das tarefas irmãs, e não só apontar um arquivo de referência, eliminou a divergência entre elas.
- Com quatro `npm run check` em paralelo, suítes antigas estouram o timeout padrão do Jest; a saída que vai para o PR é a do lead, rodada um por vez.
- Quando os PRs entram sem rebase, o lead roda o `npm run check` no `develop` depois do último merge, porque nenhum check anterior viu a combinação.

O experimento de custo e contexto foi encerrado na rodada 4; daqui em diante mede-se só o tempo.

O limite real não é custo, e sim o grafo de dependências do backlog e a revisão humana dos PRs.

Regras completas: [playbook de execução paralela](https://github.com/bhenriq-souza/finances-control-backend/blob/develop/docs/parallel-execution.md). Decisão registrada no [roadmap, Fase 2](https://github.com/bhenriq-souza/finances-control/blob/main/docs/roadmap.md#fase-2--dom%C3%ADnio-por-fatias-verticais).

## Controle do trabalho neste projeto

- Backlog de alto nível: [docs/backlog.md do hub](https://github.com/bhenriq-souza/finances-control/blob/main/docs/backlog.md), espelhado como **issues** (`FC-*` no hub, `FCB-*` no backend, `FCF-*` no frontend quando o repo existir) e agregado no **board** (GitHub Projects v2)
- O kit completo é instalado em cada repo de código na tarefa de seed — feito no backend (FCB-001); o `finances-control-frontend` receberá o mesmo kit ao ser criado (Fase 3)
