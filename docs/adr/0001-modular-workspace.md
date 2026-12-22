# 0001: Workspace modular, módulos hexagonais, fronteiras que o build vai fiscalizar

- **Status:** Accepted
- **Data:** 2026-12-22
- **Requisitos e decisões relacionados:** RNF-40, RNF-42, RF-60

## Contexto

O Dictare é mantido por uma pessoa só, que está aprendendo Rust enquanto constrói. Ele ganha o celular
na F3, então o núcleo precisa servir a mais de uma interface sem reescrita. Parte do código será
escrita por IA, e quem revisa é uma pessoa: uma fronteira que só existe em convenção se desfaz sem
ninguém notar. A fronteira precisa ser mecânica, isto é, o build recusa a violação.

## Decisão

Um workspace Cargo com um crate por módulo. Dentro de cada crate de módulo há três camadas:
`domain` (regras puras), `application` (casos de uso e `ports/`) e `adapters` (arquivo, processo,
rede). A superfície pública do módulo é o que o `lib.rs` reexporta; o resto é interno.

Módulos: `shared`, `srs`, `notebook`, `engine`, `teacher`, `lesson`, `voice`, `remote`, mais o
`src-tauri` como raiz de composição. Quem depende de quem está em `docs/architecture/overview.md`.

Regras de arquitetura. Hoje nenhuma tem mecanismo; todas são "a fiscalizar no scaffold", e cada uma
nasce com uma fixture de violação proposital que faz a checagem falhar (a regra sem prova quebra o
build).

| # | Regra | Mecanismo previsto |
|---|---|---|
| R1 | Um módulo depende só da superfície pública de outro; sem ciclo | Cargo, mais varredura de `use` contra vazamento de `pub(crate)` |
| R2 | `domain` e `application` não usam Tauri, HTTP, processo nem I/O de arquivo | teste sobre os caminhos de `use` |
| R3 | `domain` não usa `application` nem `adapters`; `application` não usa `adapters` | teste sobre os caminhos de `use` |
| R4 | `shared` e `srs` não dependem de módulo nem de crate de I/O | lista permitida a partir do `cargo metadata` |
| R5 | Só o `src-tauri` depende do `tauri`; só adaptadores do `engine` criam processos (e os do `voice`, só se o reconhecimento local rodar fora do processo, a decidir no estudo da F1b); só o `remote` abre sockets | lista permitida a partir do `cargo metadata` |
| R6 | Nenhum código lê os arquivos de credencial ou token do CLI de IA | teste de caminho proibido |
| R7 | Adaptadores de entrada não guardam regra de negócio | revisão de código; não é automatizável |
| R8 | Regra nova entra na lista e ganha fixture de violação na mesma change | teste de prova |

## Alternativas consideradas

- **A. Um crate só, com pastas por módulo.** Menor custo, mas a regra vive só num teste que lê os
  `use`; o compilador não ajuda. Descartada: a fronteira fica opcional.
- **C. Um crate por módulo e por camada** (uns 20 crates). O Cargo fiscalizaria tudo, mas é cerimônia
  demais para quem programa e aprende sozinho.
- **Processos separados por módulo.** Custo de comunicação e de empacotamento sem necessidade: nada
  aqui precisa de isolamento de falha ou de escala independente.

## Consequências

- Mais arquivos `Cargo.toml` para manter e uma árvore de diretórios maior.
- O Cargo recusa dependência não declarada e qualquer ciclo entre módulos; a pureza das camadas dentro
  de um crate depende dos testes das regras R2 e R3.
- A fiscalização das regras nasce com o scaffold. Até lá, este ADR descreve a intenção, e nenhum
  documento pode afirmar que a regra já vale.
- Padrões nomeados para estudo: Hexagonal / Ports and Adapters (Alistair Cockburn, 2005) e Bounded
  Context (Eric Evans, 2003).
