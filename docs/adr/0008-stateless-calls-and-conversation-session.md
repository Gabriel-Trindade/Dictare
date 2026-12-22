# 0008: Chamadas sem sessão nas lições; um processo longo só na conversa falada

- **Status:** Proposed
- **Data:** 2026-12-22
- **Requisitos e decisões relacionados:** RN-14, RN-15, RF-31, RF-32, RF-45, RF-50, RNF-34, PF-03

Não é decisão aprovada: aguarda a confirmação do dono (chamada C2 da spec de 22/12/2026; ver PF-03 em
`docs/architecture/pending-decisions.md`).

## Contexto

O design de produto propôs que cada chamada ao motor seja independente (seção 6.8, item 1, decisão
tomada pelo Claude e ainda para revisão do dono, o que mantém este ADR em Proposed). O estudo de
voz de 22/12/2026 mediu a consequência para a conversa falada, na máquina do dono, com Haiku, ferramentas
desligadas e três turnos (**uma execução**, então indicativo e não garantia):

- um processo longo (`claude -p --input-format stream-json`): primeira palavra em 0,5 a 1,2 s;
- uma chamada por turno, com stdin fechado: 2,1 a 2,6 s.

Outros achados do estudo: o stdin precisa ser fechado nas chamadas avulsas (um pipe aberto fez o CLI
esperar uns 3 s); o modelo padrão do dono é o Opus, então toda chamada fixa o modelo com `--model`;
`--bare` não serve, porque aceita só chave de API e nunca o login da assinatura; as configurações
pessoais do aluno vazam para o professor (a execução padrão citou as instruções pessoais do dono).

## Decisão

- **Lições:** chamadas sem sessão. O app monta a cada chamada o arquivo do professor, o resumo do
  caderno e as últimas falas. O app continua dono do estado e o desenho vale igual para o Codex.
- **Conversa falada (F1b):** um processo longo do motor, aberto pelo modo de sessão da porta (ADR 0004).
- **Correção da conversa:** em lote, numa chamada separada depois dela (RN-15), para a voz nunca esperar
  validação de esquema (ADR 0005 continua valendo para essa chamada).
- Toda chamada fixa o modelo explicitamente (RN-14). O estudo da F1b, no módulo de voz, define o
  isolamento das configurações pessoais; a aplicação fica no adaptador do `engine` (RF-50).

## Alternativas consideradas

- **Sempre sessão.** Menos latência em toda parte, mas o estado passa a morar no motor, o app perde o
  controle do que o modelo "lembra" e o desenho não tem paridade com o Codex.
- **Sempre chamada avulsa, inclusive na conversa.** Mais simples, mas 2,1 a 2,6 s por turno estraga a
  naturalidade de uma conversa falada.

## Consequências

- Dois caminhos de execução no adaptador do motor, com ciclos de vida diferentes (processo longo
  precisa de encerramento limpo e reinício em falha).
- A medição é de uma execução; a F1b repete a medição antes de tratar o número como requisito.
- O processo longo mora num adaptador do `engine`, não no `lesson`; o `lesson` só chama o modo de
  sessão da porta.
