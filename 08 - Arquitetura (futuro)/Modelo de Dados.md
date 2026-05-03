# Modelo de Dados

← [[Index]]

Esta seção será preenchida após a validação dos [[Critérios de Aceite]] e a resposta das [[Dúvidas Abertas]] — especialmente [[Sobre os Saldos]] e [[Sobre os Itens]].

## Entidades previstas

### Licitação
- id, número, modalidade, objeto, fornecedor, vigência, valor total, status

### Item
- id, licitação_id, nome, unidade de medida, quantidade total, valor unitário, status

### Unidade
- id, nome, tipo (escola, saúde, FME...), responsáveis

### Distribuição de Saldo
- item_id, unidade_id, quantidade reservada, quantidade consumida, quantidade restante

### Solicitação
- id, unidade_id, item_id, quantidade solicitada, justificativa, status, data

### Aprovação
- solicitação_id, aprovador_id, quantidade aprovada, motivo, data

### Entrega
- solicitação_id, responsável entrega, quantidade entregue, data, status

### Recebimento (Assinatura)
- entrega_id, responsável recebimento, quantidade recebida, divergência, assinatura, data

### Movimentação de Saldo (histórico)
- item_id, unidade_id, tipo de movimentação, quantidade, saldo antes, saldo depois, data

## Relacionados

- [[Decisões Técnicas]]
- [[Stack Técnico]]
- [[Sobre os Saldos]]
