# 0003: Conduzir o CLI oficial de IA, sem nunca ler, copiar nem guardar as credenciais dele

- **Status:** Accepted
- **Data:** 2026-12-22
- **Requisitos e decisões relacionados:** RN-02, RNF-01, RNF-11, RF-45, DEC-04

## Contexto

Em 2026 a Anthropic proibiu o reuso do token da assinatura por aplicativos de terceiros. Controlar o
Claude Code oficial a partir de outro app é uma zona cinzenta dos termos: não é explicitamente
liberado (design de produto, seção 4). O Dictare precisa de um motor de IA sem cobrar do autor e sem
violar o que é proibido de forma clara.

## Decisão

O app executa `claude` como processo filho, sem interação, no qual o próprio aluno já fez login. O app
nunca lê, copia nem guarda credencial ou token do CLI. Um teste de caminho proibido vai garantir
que nenhum código abre os arquivos de credencial (regra R6, a fiscalizar no scaffold).

## Alternativas consideradas

- **Chave de API do autor.** Anti-objetivo: o autor passaria a pagar a IA de todos.
- **Reusar o token da assinatura do aluno.** É justamente o que os termos proíbem.

## Consequências

- O app depende de o CLI estar instalado e com login; a ausência vira erro tratado (ADR 0004).
- O risco dos termos continua e fica registrado em RNF-01. A mitigação é o motor trocável: se o
  Claude Code deixar de servir, o Codex ou outro entra pela mesma porta.
- O app não consegue verificar a cota do plano por conta própria; só descobre pelo erro do CLI.
