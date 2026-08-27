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

## Perfis de usuário

- **ADMIN**: gerencia usuários, contas e permissões
- **BILLER**: gerencia faturas, pagamentos e assinaturas
- **VIEWER**: apenas visualização

## Modelo de dados

Diagrama inicial: [billing-control-database-schema.jpg](https://github.com/bhenriq-souza/finances-control/blob/main/docs/assets/billing-control-database-schema.jpg) — entidades `User`, `UserProfile`, `Bank`, `BankAccount`, `CreditCard`, `CreditCardStatements`, `Expenses`, `ExpenseType`, `Earning`, `EarningType`, `EntryStatus`.
