# Baixa de Saldo

← [[Fluxo Macro]] | [[Index]]

## Quando o saldo é baixado

Recomendação inicial (a confirmar em [[Sobre os Saldos]]):

```txt
Solicitação enviada   → sem efeito no saldo
Solicitação aprovada  → reserva saldo
Entrega registrada    → movimentação intermediária
Assinatura recebida   → baixa definitiva do saldo
```

## Estados do saldo por item

O sistema mantém histórico separado de:

- **Saldo licitado** — total contratado na licitação
- **Saldo reservado** — aprovado e aguardando entrega
- **Saldo solicitado** — em pedidos ainda não aprovados
- **Saldo aprovado** — autorizado pelo município
- **Saldo entregue** — fisicamente entregue
- **Saldo recebido** — confirmado com assinatura
- **Saldo restante** — disponível para novas solicitações

## Auditabilidade

Toda movimentação de saldo deve registrar:
- Quem gerou a movimentação
- Em qual pedido
- Data e hora
- Estado anterior e estado novo

## Relacionados

- [[Regras de Licitação]]
- [[Regras de Entrega]]
- [[Teste 09 - Auditoria]]
- [[Sobre os Saldos]]
- [[Epic 06 - Relatórios e Auditoria]]
