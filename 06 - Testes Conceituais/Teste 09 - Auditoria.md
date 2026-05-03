# Teste 09 — Auditoria

← [[Index]]

## Cenário

Escolher um pedido e tentar responder todas as perguntas abaixo apenas com os dados do sistema.

```txt
Pedido: Escola A — 30 caixas de papel — Licitação 001/2026
```

## Perguntas para validar

- [ ] Quem solicitou?
- [ ] Quando solicitou?
- [ ] Qual quantidade foi solicitada?
- [ ] Quem aprovou?
- [ ] Qual quantidade foi aprovada?
- [ ] Quando foi aprovado?
- [ ] Quem entregou?
- [ ] Quem recebeu?
- [ ] Quando recebeu?
- [ ] Houve assinatura? Quem assinou?
- [ ] O saldo foi baixado corretamente?
- [ ] Houve divergência entre aprovado e entregue?

## Objetivo do teste

- Verificar se o fluxo gera rastreabilidade suficiente
- Identificar campos obrigatórios que podem estar faltando
- Validar se os relatórios básicos respondem essas perguntas

## Resultado esperado

Lista de campos obrigatórios confirmados em [[Regras de Solicitações]] e [[Regras de Entrega]].

## Relacionados

- [[Epic 06 - Relatórios e Auditoria]]
- [[Auditor]]
