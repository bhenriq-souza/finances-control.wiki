# Arquitetura e ADRs

ADRs completos em [docs/adr/](https://github.com/bhenriq-souza/finances-control/tree/main/docs/adr).

## Decidido

| ADR | Decisão |
|---|---|
| [ADR-0000](https://github.com/bhenriq-souza/finances-control/blob/main/docs/adr/ADR-0000-hosting.md) | Hospedagem no cluster K3s homelab, deploy via GitOps existente |
| [ADR-0001](https://github.com/bhenriq-souza/finances-control/blob/main/docs/adr/ADR-0001-frontend.md) | **Frontend React 19 + Vite, SPA pura**, repo próprio `finances-control-frontend`: TanStack Router/Query, react-hook-form + zod, cliente gerado do OpenAPI do backend, Tailwind + shadcn/ui, Firebase JS SDK; mobile-first; imagem estática nginx com config em runtime; mesma origem do backend via `/api` no Traefik |
| [ADR-0002](https://github.com/bhenriq-souza/finances-control/blob/main/docs/adr/ADR-0002-backend.md) | Backend Node/TS + Express 5 + OpenAPI, repo novo `finances-control-backend` no padrão `ts-express-app` + pacotes `@bhs-dev`; `control-backend` (2025, MongoDB) arquivado como referência |
| [ADR-0003](https://github.com/bhenriq-souza/finances-control/blob/main/docs/adr/ADR-0003-architecture-style.md) | **Monolito modular** com fronteiras verificadas por gate automatizado; extração de serviço só sob gatilhos explícitos |
| [ADR-0004](https://github.com/bhenriq-souza/finances-control/blob/main/docs/adr/ADR-0004-database.md) | PostgreSQL 16 do cluster + TypeORM com migrations; database dedicado à app |
| [ADR-0005](https://github.com/bhenriq-souza/finances-control/blob/main/docs/adr/ADR-0005-queue.md) | **Eventos de domínio in-process** desde o dia 1; `pg-boss` sobre o PostgreSQL para trabalho assíncrono; broker dedicado adiado |
| [ADR-0006](https://github.com/bhenriq-souza/finances-control/blob/main/docs/adr/ADR-0006-auth.md) | **Firebase Auth** (email/senha + Google), no projeto Firebase já existente; backend valida o ID token com `firebase-admin` e lê o papel do banco a cada requisição; usuário novo nasce sem perfil; primeiro Admin por email de bootstrap em secret; credenciais via Secret Manager + ExternalSecret |
| [ADR-0007](https://github.com/bhenriq-souza/finances-control/blob/main/docs/adr/ADR-0007-monetary-representation.md) | **Dinheiro como inteiro de centavos**: `numeric(14,2)` no banco, `amountCents` inteiro na aplicação e na API, resto do rateio na primeira parcela, arredondamento half-up simétrico num helper único, BRL implícito, parser dedicado para `1.234,56`, formatação só na exibição |

## Em aberto

Nenhum ADR de produto em aberto. Decisões locais do backend (organização interna, bibliotecas pontuais, formato de migration) vivem em `specs/adr/` daquele repositório.

## Módulos do backend (ADR-0003)

`identity` (F001) · `accounts` (F002) · `expenses` (F003) · `statements` (F004) · `earnings` (F005) · `reporting` · `imports` · `platform`

**Regras de fronteira:** acesso só pela interface pública do módulo; sem acesso a repositórios/entidades de outro módulo; efeitos que não são invariantes viajam como evento de domínio; `reporting` é o único autorizado a ler múltiplos contextos (somente leitura); tudo verificado por gate no CI.

## A regra que orienta o desenho

> **Invariantes financeiras resolvem-se na mesma transação.** Saldo de conta, limite disponível de cartão e geração de parcelas nunca dependem de processamento assíncrono — consistência eventual aqui permitiria decidir sobre dados incorretos (duas despesas concorrentes validando contra o mesmo limite desatualizado).

O assíncrono fica reservado ao que de fato o exige: importação de CSV e jobs agendados (Aberto→Vencido, fechamento de fatura, recorrência mensal).

> **Dinheiro nunca é ponto flutuante** — `numeric(14,2)` no banco e inteiro de centavos no código e na API ([ADR-0007](https://github.com/bhenriq-souza/finances-control/blob/main/docs/adr/ADR-0007-monetary-representation.md)); no frontend, valores só viram texto na apresentação, via `Intl.NumberFormat` (ADR-0001).

## Persistência: o que toda spec de domínio já encontra pronto

A [spec 0003](https://github.com/bhenriq-souza/finances-control-backend/blob/develop/specs/0003-persistence.md) do backend fixou, de uma vez, o que as specs `0010`+ não precisam mais decidir:

- **Uma conexão por processo** (`AppDataSource`, injetada); nenhum módulo abre a sua.
- **Schema só muda por migration versionada** — `synchronize` é sempre `false`, e quem aplica é um **initContainer**, nunca o boot da aplicação ([ADR local 0001](https://github.com/bhenriq-souza/finances-control-backend/blob/develop/specs/adr/0001-migration-execution.md)). Migration que falha barra o rollout; a réplica anterior continua servindo.
- **Convenções de schema**: tabelas e colunas em `snake_case`, PK `uuid` com `gen_random_uuid()`, `created_at`/`updated_at` em `timestamptz` (UTC) mantidos pelo trigger `set_updated_at()` do banco, FK com `on delete restrict`, nomes prefixados por tipo (`pk_`, `fk_`, `uq_`, `idx_`, `ck_`).
- **Dinheiro** em `numeric(14,2)`, convertido para inteiro de centavos por um transformer único na fronteira do ORM (ADR-0007).
- **Readiness real**: `/health` é liveness puro e nunca toca o banco; `/health/ready` sonda a conexão e responde 503 quando ela está fora — o pod sai do balanceamento sem ser reiniciado.
- **Testes contra PostgreSQL de verdade**, em container local e no CI. Nenhuma credencial versionada, em lugar nenhum.

A baseline de schema é deliberadamente mínima — só a função compartilhada. As tabelas de negócio nascem fatia a fatia, cada uma com a spec que a justifica.

## Identidade: quem chama e o que pode

A [spec 0010](https://github.com/bhenriq-souza/finances-control-backend/blob/develop/specs/0010-identity.md) implementa o [ADR-0006](https://github.com/bhenriq-souza/finances-control/blob/main/docs/adr/ADR-0006-auth.md). O que ficou valendo:

- **Sem endpoint de cadastro.** O usuário nasce no Firebase; o registro local aparece na primeira requisição autenticada, numa transação. Projeto Firebase: `financial-control-472211`.
- **O perfil é lido do banco a cada requisição**, nunca de um claim do token. É o que faz conceder e revogar acesso valer na hora, em vez de esperar a validade do token expirar.
- **Perfil é um só por usuário** (`ADMIN`, `BILLER`, `VIEWER`), e quem se cadastra nasce **sem nenhum**: sem perfil, só `GET /users/me` responde — é por ela que o cliente descobre que a conta aguarda aprovação. Acesso a dado financeiro exige decisão humana.
- **Duas travas no serviço, junto da escrita:** ninguém altera o próprio perfil, e a operação que deixaria a plataforma sem `ADMIN` é recusada.
- **O primeiro Admin vem de um email em secret**, e esse mecanismo só promove — nunca rebaixa nem revoga.
- **`firebase-admin` fica confinado a um adaptador** por trás da porta `TokenVerifier`, com regra no gate `boundaries`. Sem isso, nenhum teste de autorização rodaria sem rede e sem projeto Firebase.
- **Falhas distintas onde o cliente reage diferente:** `TOKEN_EXPIRED` (renove), `UNAUTHENTICATED` (refaça o login), `AUTH_UNAVAILABLE` 503 (o provedor caiu, não é a sua credencial), `PROFILE_PENDING` (espere um Admin), `FORBIDDEN` (seu perfil não alcança).
- **O token nunca entra em log**, inteiro ou em pedaço. O que se registra é o motivo e o correlation-id.

Precedente para as próximas specs: **enumerado de domínio é `text` com CHECK nomeado**, não tipo `enum` do PostgreSQL — acrescentar um valor vira uma linha de migration, em vez do ritual de `ALTER TYPE`.

## Visão de componentes

Backend e pipeline realizados na Fase 1; o frontend é alvo da Fase 3.

```
[Browser] → Traefik (finances.<env>.homelab.local)
              → /     finances-control-frontend (Fase 3)   ← SPA estática servida por nginx
              → /api  finances-control-backend (dev-apps)  ← processo único, módulos internos
                          → PostgreSQL 16 (dev-apps, DB `finances_dev` com role próprio; também backend do pg-boss)
                          → Firebase Auth, projeto financial-control-472211
                            (backend valida o ID token que o frontend obtém via Firebase JS SDK)

GitHub push (develop) → Actions (WIF/OIDC) → Artifact Registry → commit no homelab-gitops (deploy key SSH) → Argo CD sync
```

Hoje o backend responde na raiz de `finances.dev.homelab.local`; o prefixo `/api` entra quando o frontend for publicado (ADR-0001, consequências).

## Caminho evolutivo previsto

`eventos in-process` → `pg-boss` (jobs e agendamento) → `outbox` (quando houver consumidor fora da transação) → `broker dedicado` (BullMQ+Redis, só sob gatilho). O primeiro candidato a virar processo separado é o **worker de importação de CSV**.
