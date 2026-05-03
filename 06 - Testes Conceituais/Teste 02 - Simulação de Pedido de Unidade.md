# Teste 02 — Simulação de Pedido de Unidade

← [[Index]]

## Cenário

Criar 5 solicitações fictícias com diferentes situações.

```txt
Pedido A: Escola A solicita 30 caixas de papel           → normal
Pedido B: Escola B solicita 200 caixas de papel          → acima do normal
Pedido C: Unidade de Saúde solicita 50 kits de limpeza   → normal
Pedido D: FME solicita 40 horas de manutenção            → normal
Pedido E: Secretaria de Obras solicita item não disponível para ela → sem permissão
```

## Perguntas para validar

- [ ] Quais pedidos seriam aprovados?
- [ ] Existe regra para limitar quantidade por pedido?
- [ ] A justificativa é obrigatória em todos os casos?
- [ ] Quem deve aprovar cada pedido?
- [ ] Pedidos fora do padrão geram alerta ou são bloqueados?
- [ ] O Pedido E é bloqueado pelo sistema ou devolvido pelo aprovador?

## Resultado esperado

Decisões registradas em [[Regras de Solicitações]] e [[Sobre Aprovação]].

## Relacionados

- [[Epic 03 - Solicitações das Unidades]]
- [[Teste 06 - Pedido Absurdo]]
