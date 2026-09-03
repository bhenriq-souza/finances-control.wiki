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

## Visão de componentes

Backend e pipeline realizados na Fase 1; o frontend é alvo da Fase 3.

```
[Browser] → Traefik (finances.<env>.homelab.local)
              → /     finances-control-frontend (Fase 3)   ← SPA estática servida por nginx
              → /api  finances-control-backend (dev-apps)  ← processo único, módulos internos
                          → PostgreSQL 16 (dev-apps, DB dedicado; também backend do pg-boss)
                          → Firebase Auth (backend valida o ID token que o frontend obtém via Firebase JS SDK)

GitHub push (develop) → Actions (WIF/OIDC) → Artifact Registry → commit no homelab-gitops (deploy key SSH) → Argo CD sync
```

Hoje o backend responde na raiz de `finances.dev.homelab.local`; o prefixo `/api` entra quando o frontend for publicado (ADR-0001, consequências).

## Caminho evolutivo previsto

`eventos in-process` → `pg-boss` (jobs e agendamento) → `outbox` (quando houver consumidor fora da transação) → `broker dedicado` (BullMQ+Redis, só sob gatilho). O primeiro candidato a virar processo separado é o **worker de importação de CSV**.
