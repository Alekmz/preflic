# Dúvidas Abertas — Sobre os Saldos

← [[Index]]

Esta é a dúvida mais crítica a resolver antes do desenvolvimento. Ver [[Fluxo Macro]] para contexto.

## Perguntas em aberto

- [ ] **Quando o saldo é baixado?** Na aprovação, na entrega ou na assinatura?
- [ ] O saldo reservado pode voltar para o município se não for utilizado?
- [ ] Uma unidade pode pedir acima do saldo reservado para ela?
- [ ] O município pode remanejar saldo de uma unidade para outra?
- [ ] O sistema deve trabalhar com saldo financeiro, saldo físico ou ambos?
- [ ] Existe prazo para uso do saldo reservado?
- [ ] O que acontece com saldo não consumido ao fim da vigência da licitação?

## Recomendação inicial

```txt
Solicitação enviada   → não reserva saldo
Solicitação aprovada  → reserva saldo
Entrega registrada    → movimentação intermediária
Assinatura recebida   → baixa definitiva do saldo
```

Isso cria quatro estados: disponível → reservado → entregue → consumido.

## Impacto das respostas

- Define [[08 - Baixa de Saldo]] completamente
- Define o [[Modelo de Dados]] (campos de saldo por item)
- Afeta [[02 - Distribuição de Saldo]]

## Relacionados

- [[Regras de Licitação]]
- [[Regras de Entrega]]
- [[Critérios de Aceite]]
