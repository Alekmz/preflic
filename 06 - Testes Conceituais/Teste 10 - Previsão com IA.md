# Teste 10 — Previsão com IA

← [[Index]]

Simulação manual do que a IA faria no futuro. Não exige código — apenas raciocínio sobre os dados.

## Cenário

```txt
Histórico da Escola A — Papel sulfite A4:
Janeiro:   10 caixas
Fevereiro: 12 caixas
Março:     11 caixas
Abril:     13 caixas
Maio:      solicitação de 80 caixas
```

## Perguntas para validar

- [ ] O pedido de maio deve gerar alerta automático?
- [ ] Qual seria uma quantidade sugerida com base no histórico?
- [ ] O sistema deve comparar escolas parecidas em vez de apenas o histórico individual?
- [ ] Deve considerar número de alunos, tamanho da unidade ou período do ano?
- [ ] Quais dados precisam ser guardados desde o MVP para treinar a IA depois?
- [ ] A IA apenas sugere ou também pode bloquear pedidos no futuro?
- [ ] Quem valida a recomendação da IA?

## Dados mínimos para IA futura

O MVP deve guardar desde o início:

- Data de cada solicitação
- Item solicitado
- Unidade solicitante
- Quantidade solicitada
- Quantidade aprovada
- Quantidade entregue
- Quantidade recebida

Dados de contexto a confirmar (ver [[Sobre IA Futura]]):

- Número de alunos, pacientes ou atendimentos por unidade
- Período letivo, sazonalidade
- Tipo de unidade

## Relacionados

- [[Regras de IA Futura]]
- [[Fora do Escopo]]
- [[Teste 06 - Pedido Absurdo]]
