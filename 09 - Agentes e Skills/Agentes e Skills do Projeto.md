# Agentes e Skills do Projeto

← [[Index]]

Configuração dos agentes Claude Code e skills usados em cada etapa do desenvolvimento do Preflic.

---

## Fluxo de desenvolvimento com agentes

```txt
Tarefa nova
    ↓
/plan  → Planejar implementação antes de codar
    ↓
Explore → Explorar codebase, encontrar padrões reutilizáveis
    ↓
Implementar
    ↓
/simplify → Revisar código: reuso, qualidade, eficiência
    ↓
/review → Revisar PR completo
    ↓
/security-review → Verificar vulnerabilidades (especialmente em flows públicos)
```

---

## Agentes disponíveis

### Explore
**Quando usar:** antes de implementar qualquer coisa nova.

Busca arquivos, símbolos, padrões e referências na codebase. Evita reimplementar o que já existe.

```txt
Exemplos de uso:
- "onde o saldo é calculado?"
- "quais rotas de API existem para solicitações?"
- "como a autenticação está implementada?"
```

### Plan
**Quando usar:** para tarefas não triviais — qualquer coisa que envolva múltiplos arquivos ou decisões de design.

Gera plano de implementação passo a passo antes de executar. Permite validar a abordagem antes de escrever código.

```txt
Exemplos de uso:
- Implementar o fluxo de aprovação de solicitações
- Criar o modelo de dados de licitações
- Implementar a assinatura digital de recebimento
```

### general-purpose
**Quando usar:** pesquisas complexas, tarefas multi-etapa, exploração ampla da codebase.

---

## Skills disponíveis

### /init
**Quando usar:** uma vez, para inicializar o `CLAUDE.md` do projeto com contexto e diretrizes.

Já executado — ver `CLAUDE.md` na raiz do projeto.

---

### /simplify
**Quando usar:** após implementar qualquer feature ou correção.

Revisa o código alterado buscando:
- Oportunidades de reuso de código existente
- Simplificações sem perda de clareza
- Problemas de qualidade ou eficiência

**Regra:** executar sempre antes de commitar.

---

### /review
**Quando usar:** antes de mergear qualquer PR.

Faz revisão completa do pull request — lógica, cobertura, clareza, edge cases.

---

### /security-review
**Quando usar:** em flows que envolvem dados públicos, autenticação, assinatura digital e qualquer endpoint de aprovação ou licitação.

Sistema municipal lida com dados sensíveis — segurança é crítica.

```txt
Áreas prioritárias para security review:
- Autenticação e autorização por perfil
- Endpoints de aprovação de solicitações
- Registro de assinatura digital
- Upload de anexos
- Relatórios com dados de consumo
```

---

### /schedule
**Quando usar:** para criar rotinas automáticas — ex: agente que verifica saldos próximos do vencimento semanalmente.

---

### /claude-api
**Quando usar:** quando integrar a IA futura de previsão de consumo (fora do MVP).

---

## Skills por etapa do MVP

| Etapa | Agente/Skill |
|---|---|
| Planejar implementação | `/plan` |
| Explorar codebase | `Explore` |
| Implementar | — |
| Revisar código | `/simplify` |
| Revisar PR | `/review` |
| Revisar segurança | `/security-review` (flows críticos) |
| Rotinas automáticas | `/schedule` |
| IA futura | `/claude-api` |

---

## Diretrizes de qualidade

- **Sempre** explorar antes de implementar — não reinventar o que já existe
- **Sempre** planejar antes de tarefas complexas — alinhar abordagem
- **Sempre** simplificar após implementar — sem código desnecessário
- **Nunca** commitar sem revisar a security de flows de aprovação e assinatura
- **Preferir** editar arquivos existentes a criar novos
- **Preferir** soluções simples — três linhas parecidas são melhores que abstração prematura

## Relacionados

- [[Stack Técnico]]
- [[Escopo do MVP]]
- [[Decisões Técnicas]]
