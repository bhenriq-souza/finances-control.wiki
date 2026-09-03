# Requisitos

Resumo — texto completo em [docs/business-requirements.md](https://github.com/bhenriq-souza/finances-control/blob/main/docs/business-requirements.md).

## Funcionalidades

| ID | Funcionalidade | Essência |
|---|---|---|
| **F001** | Cadastro de usuários | Conta com nome/email/senha, login social Google, privilégios concedidos pelo admin |
| **F002** | Bancos, contas e cartões | Contas com saldo, cartões com limite/fechamento/vencimento, saldo previsto por período, importação CSV |
| **F003** | Despesas | Fixas/variáveis/parceladas, categorias customizáveis, status (Aberto, Previsto, Pago, Vencido, Verificando), reflexo em saldo/limite, parcelas futuras automáticas |
| **F004** | Faturas de cartão | Agrupam despesas do cartão; pagamento libera limite; resumo visualizável |
| **F005** | Receitas | Fixas/variáveis, status (Aberto, Previsto, Recebido, Vencido, Verificando), reflexo no saldo |

## Regras de saldo (síntese)

- **Aberto** → reflete no saldo da conta / limite do cartão.
- **Pago/Recebido** → reflete no momento da baixa e congela.
- **Previsto** → não reflete no saldo atual; entra apenas no **saldo previsto** de um período.

## Requisitos não funcionais

- **Responsividade** — experiência agradável, não apenas funcional, no browser do computador, do celular e do tablet. Layouts, navegação e tabelas de lançamentos se adaptam a cada tamanho de tela; breakpoints definidos pela identidade visual (FC-006), frontend mobile-first ([ADR-0001](https://github.com/bhenriq-souza/finances-control/blob/main/docs/adr/ADR-0001-frontend.md)).

## Perfis de usuário

- **ADMIN**: gerencia usuários, contas e permissões
- **BILLER**: gerencia faturas, pagamentos e assinaturas
- **VIEWER**: apenas visualização

## Modelo de dados

Diagrama inicial: [billing-control-database-schema.jpg](https://github.com/bhenriq-souza/finances-control/blob/main/docs/assets/billing-control-database-schema.jpg) — entidades `User`, `UserProfile`, `Bank`, `BankAccount`, `CreditCard`, `CreditCardStatements`, `Expenses`, `ExpenseType`, `Earning`, `EarningType`, `EntryStatus`.

## Insumo da Fase 2: planilha legada

A [análise da planilha legada](https://github.com/bhenriq-souza/finances-control/blob/main/docs/legacy-spreadsheet-analysis.md) — sistema em uso desde out/2024 — extrai dinâmicas validadas (saldo previsto com carry-forward, janela de fatura como intervalo de datas, parcelamento), evidências que viram critérios de aceite nas specs FCB-008 a FCB-015 e dados de seed (19 tipos de despesa, 12 contas, 8 cartões, ~2.300 lançamentos). O formato do CSV de importação sai das colunas já em uso.
