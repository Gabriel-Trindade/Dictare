# 0013: Formato de armazenamento do arquivo do professor e do caderno

- **Status:** Proposed
- **Data:** 2026-12-22
- **Requisitos e decisões relacionados:** D-03, D-04, RF-03, RF-13, RF-16

Não é decisão aprovada: ver D-04 em `docs/architecture/pending-decisions.md`. A escolha do formato é do
dono; este ADR só organiza as opções.

## Contexto

Já está decidido que os dados são arquivos legíveis e editáveis, validados ao carregar com uma versão de
esquema (RF-13, RF-16). O que não está decidido é o formato concreto, nem se existe um índice. Essa
escolha é cara de desfazer: depois que o caderno de alguém existe, mudar o formato é migração.

## Decisão

Nada decidido além do que o Contexto já fixa: arquivos legíveis, editáveis e versionados. O formato
concreto (D-04) e o esquema de ids (D-03) aguardam o dono. A escolha bloqueia a primeira escrita do
caderno e a de qualquer agregado persistido.

## Alternativas consideradas

| Opção | Arquivo do professor | Caderno | Pontos fortes | Pontos fracos |
|---|---|---|---|---|
| A | Markdown com frontmatter YAML | JSON versionado | professor legível e com bom diff; o texto do arquivo vai quase direto para o prompt; JSON estrito é fácil de validar | dois formatos para manter |
| B | YAML | YAML | um formato só | YAML aceita ambiguidades que o validador precisa pegar; edição à mão erra mais |
| C | como A | índice em SQLite | consulta rápida de palavras vencidas | dado deixa de ser legível; dependência extra; contraria RN-11 e RF-17 no caderno |

Recomendação de quem escreveu este ADR: **A**. O arquivo do professor é prosa com poucos campos (bom
para Markdown), e o caderno é estrutura que o app precisa validar (bom para JSON). A decisão é do dono.

## Consequências

- Escolhido o formato, este ADR passa a Accepted e D-03 (esquema de ids) tende a ser resolvido junto,
  porque o id vive dentro do arquivo; D-03 só bloqueia no primeiro agregado persistido.
- A escrita atômica proposta no ADR 0010 se aplica a qualquer das opções e vira decisão junto com
  este ADR.
