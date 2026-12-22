# 0004: O motor de IA fica atrás de uma porta; Claude Code primeiro, Codex depois

- **Status:** Accepted
- **Data:** 2026-12-22
- **Requisitos e decisões relacionados:** RF-45, RF-46, RF-47, RF-48, RF-49, DEC-04

## Contexto

O motor de IA é a dependência mais arriscada do produto: depende de um fornecedor, de termos de uso
que podem mudar (ADR 0003) e de um CLI que pode falhar de cinco jeitos diferentes. O design de produto
já pede um motor trocável, com o Claude Code na F1 e o Codex na F2.

## Decisão

O crate `engine` expõe a porta `Engine`. O modo de chamada avulsa (uma pergunta, uma resposta, usado nas
lições) é decidido aqui. O modo de sessão longa, para a conversa falada, está proposto no ADR 0008
(Proposed) e só entra na porta quando o dono o confirmar (PF-03). A porta define o pedido, a
resposta e a taxonomia de erro: CLI ausente, sem login, cota estourada, demora excessiva e saída
inválida. Os adaptadores concretos (Claude Code na F1, Codex na F2) são construídos só no `src-tauri`;
nenhum outro módulo os importa. Os nomes de tipo são planejados e podem mudar no scaffold.

## Alternativas consideradas

- **Amarrar o código ao Claude Code.** Mais simples hoje, mas prende o produto a um fornecedor e a
  termos que não controlamos.
- **Sistema de plugins genérico para motores.** Descartado: há dois motores previstos, e uma porta
  com duas implementações basta. Plugin carregável é superfície sem uso.

## Consequências

- Cada motor novo é um adaptador, sem tocar nos módulos de domínio.
- A taxonomia de erro é parte do contrato: a interface traduz cada variante num texto claro (ADR 0015).
- A porta precisa ser pequena o bastante para o Codex caber nela sem exceções por motor.
