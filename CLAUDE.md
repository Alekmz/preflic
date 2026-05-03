# Preflic — Gestão de Saldos de Licitações Municipais

Sistema web para municípios controlarem saldos de licitações, distribuírem itens entre unidades (escolas, saúde, FME, secretarias) e rastrearem o ciclo completo: solicitação → aprovação → entrega → assinatura digital → baixa de saldo.

## Stack

- **Frontend + API**: Next.js (App Router)
- **Backend**: Node.js (via Next.js API routes ou servidor separado, a definir)
- **Banco de dados**: PostgreSQL + Prisma ORM (a confirmar)
- **Autenticação**: NextAuth / Auth.js com perfis de acesso (admin, gestor de unidade, aprovador, almoxarifado, auditor)

## Documentação de negócio

Toda a documentação está no vault Obsidian em `brain/preflic/`. Antes de implementar qualquer coisa:

1. Ler o fluxo relevante em `02 - Fluxos/`
2. Verificar as regras em `03 - Regras de Negócio/`
3. Conferir se há dúvidas em aberto em `07 - Dúvidas Abertas/`

## Fluxo de desenvolvimento

```txt
1. /plan     → planejar antes de qualquer tarefa não trivial
2. Explore   → buscar código existente antes de criar
3. Implementar
4. /simplify → revisar: reuso, qualidade, eficiência
5. /review   → revisão de PR
6. /security-review → em flows de aprovação, assinatura e relatórios
```

## Perfis de usuário

| Perfil | Pode fazer |
|---|---|
| Administrador Municipal | tudo — cadastra licitações, distribui saldo, aprova |
| Gestor de Unidade | solicita, acompanha, assina recebimento |
| Aprovador Setorial | revisa e encaminha solicitações do seu setor |
| Almoxarifado | registra entrega, solicita assinatura |
| Auditor | somente leitura em tudo |

## Estados do saldo por item

```txt
disponível → reservado (na aprovação) → entregue → consumido (na assinatura)
```

## Diretrizes

- Explorar antes de implementar — não reinventar o que já existe
- Sem comentários óbvios no código; nomes de variáveis/funções devem ser autoexplicativos
- Sem abstrações prematuras — três linhas parecidas são melhores que um helper desnecessário
- Sem tratamento de erros para cenários impossíveis — validar apenas nas bordas do sistema
- Segurança: todo endpoint de aprovação e assinatura deve verificar perfil do usuário autenticado
- Preferir editar arquivos existentes a criar novos

## Comandos úteis

```bash
# desenvolvimento
npm run dev

# build
npm run build

# testes
npm test

# lint
npm run lint
```

(Atualizar conforme o projeto for configurado.)
