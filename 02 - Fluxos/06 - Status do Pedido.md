# Status do Pedido

← [[Fluxo Macro]] | [[Index]]

## Estados possíveis

```txt
Rascunho
Enviado
Em análise
Aprovado
Aprovado parcialmente
Recusado
Aguardando entrega
Entregue parcialmente
Entregue
Recebido com assinatura
Cancelado
```

## Transições de estado

```txt
Rascunho          → Enviado (unidade submete)
Enviado           → Em análise (aprovador visualiza)
Em análise        → Aprovado / Aprovado parcialmente / Recusado / Devolvido
Aprovado          → Aguardando entrega
Aguardando entrega → Entregue parcialmente / Entregue
Entregue          → Recebido com assinatura
```

## Quem vê o quê

- [[Gestor de Unidade]]: vê status dos seus próprios pedidos
- [[Aprovador Setorial]]: vê pedidos do seu setor
- [[Administrador Municipal]]: vê todos os pedidos
- [[Auditor]]: vê todos, somente leitura

## Relacionados

- [[Epic 03 - Solicitações das Unidades]]
- [[Regras de Solicitações]]
