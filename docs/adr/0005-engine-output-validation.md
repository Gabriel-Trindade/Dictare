# 0005: Toda saída do motor é validada contra um esquema antes do uso

- **Status:** Accepted
- **Data:** 2026-12-22
- **Requisitos e decisões relacionados:** RF-46, RF-13, RNF-22

## Contexto

A saída de um modelo de linguagem é texto probabilístico: pode vir truncada, com campo faltando ou em
formato diferente do pedido. O caderno do aluno é um arquivo que vive meses; um dado inválido gravado
hoje quebra o aluno mais tarde, longe da causa.

## Decisão

Todo pedido ao motor declara um esquema de saída, e toda resposta é validada contra ele antes de
qualquer uso. Resposta inválida vira o erro tratado `InvalidOutput`, nunca dado gravado. A política de
nova tentativa (quantas vezes, com que prompt) não é decidida aqui: fica para a change do motor e está
registrada como PF-04 em `docs/architecture/pending-decisions.md`.

## Alternativas consideradas

- **Confiar no JSON que o modelo devolve.** Funciona na maior parte das vezes, e é nas outras que o
  caderno corrompe.
- **Tentar "consertar" a saída inválida por código.** Adivinhar a intenção do modelo gera dado
  plausível e errado, pior que um erro claro.

## Consequências

- Esquema versionado por tipo de pedido, mantido junto da porta do `engine`.
- O esquema entra no prompt e custa tokens a cada chamada.
- Toda mudança de formato de resposta passa por versão de esquema, o que casa com a migração do
  caderno (RF-16).
