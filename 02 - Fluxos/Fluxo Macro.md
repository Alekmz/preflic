# Fluxo Macro

← [[Index]]

Visão completa do processo, do início da licitação até o consumo do saldo pela unidade.

```txt
Município realiza licitação
        ↓
Cadastra licitação no sistema
        ↓
Cadastra itens ou serviços licitados
        ↓
Define quantidade total licitada
        ↓
Distribui ou reserva saldo para unidades
        ↓
Unidades solicitam quantidade necessária
        ↓
Sistema valida saldo e histórico
        ↓
Município aprova, ajusta ou recusa
        ↓
Pedido é autorizado
        ↓
Item ou serviço é entregue
        ↓
Unidade assina digitalmente o recebimento
        ↓
Sistema baixa o saldo consumido
        ↓
Relatórios e histórico ficam disponíveis
```

## Fluxo detalhado por etapa

1. [[01 - Cadastro de Licitação]]
2. [[02 - Distribuição de Saldo]]
3. [[03 - Solicitação da Unidade]]
4. [[04 - Validação do Sistema]]
5. [[05 - Aprovação]]
6. [[06 - Status do Pedido]]
7. [[07 - Entrega e Assinatura]]
8. [[08 - Baixa de Saldo]]

## Decisão crítica antes do desenvolvimento

**Quando o saldo é baixado?**

Recomendação inicial:

```txt
Solicitação enviada   → não reserva saldo
Solicitação aprovada  → reserva saldo
Entrega registrada    → movimentação pendente
Assinatura recebida   → baixa definitiva do saldo
```

Isso cria quatro estados distintos de saldo:
- Saldo disponível
- Saldo reservado
- Saldo entregue
- Saldo consumido

Ver [[Sobre os Saldos]] para resolver esta dúvida.
