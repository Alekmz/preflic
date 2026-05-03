# Preflic — Gestão de Saldos de Licitações Municipais

Sistema web para controle centralizado de saldos de licitações, distribuição entre unidades e rastreabilidade completa do consumo.

---

## Fluxo Central

```txt
Município realiza licitação
        ↓
Cadastra licitação + itens no sistema
        ↓
Define saldo total por item
        ↓
Distribui ou reserva saldo para unidades
        ↓
Unidades solicitam quantidade necessária
        ↓
Sistema valida saldo e histórico
        ↓
Município aprova, ajusta ou recusa
        ↓
Item ou serviço é entregue
        ↓
Unidade assina digitalmente o recebimento
        ↓
Sistema baixa o saldo consumido
        ↓
Relatórios e histórico ficam disponíveis
```

---

## Navegação

### Entendimento
- [[Projeto]] — objetivo, hipótese, nome provisório
- [[Problema]] — dores atuais dos municípios
- [[Próximos Passos]] — o que validar antes de codar

### Usuários
- [[Administrador Municipal]]
- [[Gestor de Unidade]]
- [[Aprovador Setorial]]
- [[Almoxarifado]]
- [[Auditor]]

### Fluxos
- [[Fluxo Macro]] — visão geral do processo completo
- [[01 - Cadastro de Licitação]]
- [[02 - Distribuição de Saldo]]
- [[03 - Solicitação da Unidade]]
- [[04 - Validação do Sistema]]
- [[05 - Aprovação]]
- [[06 - Status do Pedido]]
- [[07 - Entrega e Assinatura]]
- [[08 - Baixa de Saldo]]

### Regras de Negócio
- [[Regras de Licitação]]
- [[Regras de Unidades]]
- [[Regras de Solicitações]]
- [[Regras de Entrega]]
- [[Regras de IA Futura]]

### MVP
- [[Escopo do MVP]]
- [[Fora do Escopo]]
- [[Critérios de Aceite]]

### Backlog
- [[Epic 01 - Entendimento do Domínio]]
- [[Epic 02 - Gestão de Licitações e Saldos]]
- [[Epic 03 - Solicitações das Unidades]]
- [[Epic 04 - Aprovação Municipal]]
- [[Epic 05 - Entrega e Assinatura Digital]]
- [[Epic 06 - Relatórios e Auditoria]]

### Testes Conceituais
- [[Teste 01 - Simulação de Licitação com Saldo]]
- [[Teste 02 - Simulação de Pedido de Unidade]]
- [[Teste 03 - Aprovação Parcial]]
- [[Teste 04 - Entrega Parcial]]
- [[Teste 05 - Assinatura Digital]]
- [[Teste 06 - Pedido Absurdo]]
- [[Teste 07 - Falta de Saldo]]
- [[Teste 08 - Remanejamento de Saldo]]
- [[Teste 09 - Auditoria]]
- [[Teste 10 - Previsão com IA]]

### Dúvidas Abertas
- [[Sobre o Município]]
- [[Sobre as Unidades]]
- [[Sobre os Itens]]
- [[Sobre os Saldos]]
- [[Sobre Assinatura Digital]]
- [[Sobre Aprovação]]
- [[Sobre IA Futura]]

### Arquitetura (futuro)
- [[Stack Técnico]] — Next.js + Node.js
- [[Modelo de Dados]]
- [[Decisões Técnicas]]

### Agentes e Skills
- [[Agentes e Skills do Projeto]] — fluxo de desenvolvimento com Claude Code

---

## Status

- [x] Ideia documentada
- [x] Usuários mapeados
- [x] Fluxos detalhados
- [x] Regras de negócio listadas
- [x] Backlog inicial criado
- [x] Testes conceituais definidos
- [ ] Dúvidas abertas respondidas
- [ ] Critérios de aceite validados
- [ ] Arquitetura técnica definida
- [ ] Desenvolvimento iniciado
