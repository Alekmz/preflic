# Validação do Sistema

← [[Fluxo Macro]] | [[Index]]

Verificações automáticas antes de enviar a solicitação para aprovação. Mesmo sem IA, regras simples já podem existir no MVP.

## Verificações possíveis

- Existe saldo disponível?
- A unidade tem permissão para solicitar esse item?
- A quantidade solicitada está dentro do limite?
- A unidade já consumiu muito desse item?
- Existe pedido semelhante em aberto?
- A justificativa foi preenchida?
- A quantidade parece fora do padrão histórico?

## Alerta de consumo anormal (sem IA)

```txt
Se a unidade costuma pedir 10 caixas/mês e solicitou 100:
→ Alerta: "Quantidade muito acima do consumo médio da unidade."
```

O sistema alerta — a decisão final fica com o aprovador.

## Resultado da validação

- **Bloqueada**: saldo insuficiente (vai para análise especial)
- **Alerta**: quantidade fora do padrão (segue para aprovação com flag)
- **Liberada**: tudo dentro do esperado

## Próxima etapa

- [[05 - Aprovação]]

## Regras relacionadas

- [[Regras de Solicitações]]

## Relacionados

- [[Teste 06 - Pedido Absurdo]]
- [[Teste 07 - Falta de Saldo]]
- [[Sobre os Saldos]]
