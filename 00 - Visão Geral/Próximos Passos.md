# Próximos Passos

← [[Index]]

A ideia estará madura para desenvolvimento quando as [[Dúvidas Abertas]] abaixo estiverem respondidas e os [[Testes Conceituais]] validados.

## Antes de pensar em código

### 1. Responder as dúvidas essenciais

- [[Sobre o Município]] — quem é o usuário central, quem aprova
- [[Sobre os Saldos]] — quando o saldo baixa: na aprovação, entrega ou assinatura?
- [[Sobre Assinatura Digital]] — nível de formalidade necessário
- [[Sobre Aprovação]] — todo pedido precisa de aprovação?
- [[Sobre as Unidades]] — cada unidade tem saldo próprio ou é centralizado?

### 2. Rodar os testes conceituais

Simular os fluxos com dados fictícios, sem código:

- [[Teste 01 - Simulação de Licitação com Saldo]]
- [[Teste 02 - Simulação de Pedido de Unidade]]
- [[Teste 03 - Aprovação Parcial]]
- [[Teste 04 - Entrega Parcial]]
- [[Teste 05 - Assinatura Digital]]

### 3. Validar o modelo de saldo

A maior decisão de negócio antes do código:

```txt
Solicitação enviada   → não reserva saldo
Solicitação aprovada  → reserva saldo
Entrega registrada    → movimentação
Assinatura recebida   → baixa definitiva do saldo
```

Isso diferencia:
- saldo disponível
- saldo reservado
- saldo entregue
- saldo consumido de fato

### 4. Definir distribuição de saldo

Escolher o modelo antes de desenvolver:

- **Opção A**: distribuição fixa por unidade
- **Opção B**: saldo centralizado, unidades solicitam
- **Opção C**: modelo híbrido (parte fixa, parte em reserva)

Ver [[02 - Distribuição de Saldo]] para detalhes.

### 5. Definir arquitetura técnica

Apenas após os pontos acima:

- [[Stack Técnico]] — Next.js + Node.js (já decidido)
- [[Modelo de Dados]] — entidades e relacionamentos
- [[Decisões Técnicas]] — ADRs

## Relacionados

- [[Critérios de Aceite]]
- [[Escopo do MVP]]
- [[Fluxo Macro]]
