# 0011: Voz local e sempre pulável, sem reconhecimento de fala na nuvem

- **Status:** Accepted
- **Data:** 2026-12-22
- **Requisitos e decisões relacionados:** RN-07, RN-09, RF-55, RF-56, RF-57, RF-58, DEC-05

## Contexto

A escuta e a conversação são dois dos quatro pilares, mas o app roda no trabalho, em reunião, em lugar
sem microfone. O reconhecimento de fala do navegador pode enviar o áudio a um servidor, o que quebra a
promessa de que os dados do aluno não saem do computador (ADR 0002). Além disso, os modelos de
transcrição tendem a normalizar a palavra mal pronunciada, então a transcrição não avalia sotaque com
honestidade.

## Decisão

- Síntese de fala e reconhecimento de fala **locais**. A proposta para o reconhecimento é um Whisper
  local; a escolha final é do estudo técnico da F1b.
- Nenhum reconhecimento de fala na nuvem.
- A voz é sempre pulável e nunca obrigatória, em qualquer exercício (RN-07).
- Promessa de produto (DEC-05): prática de conversa. O app confere o que foi dito (palavras,
  gramática, vocabulário), sem nota de pronúncia (RN-09).

## Alternativas consideradas

- **Reconhecimento de fala do navegador.** Grátis e pronto, mas pode enviar áudio a terceiros.
- **API de transcrição em nuvem.** Qualidade alta, mas custo para o autor ou para o aluno e dado
  saindo da máquina.
- **Prometer nota de pronúncia.** Promessa que a transcrição não consegue sustentar.

## Consequências

- O reconhecimento local pode rodar fora do processo do app. Por isso a regra R5 admite criar processo
  em adaptadores do `voice`, se o estudo da F1b decidir assim; se não for preciso, a regra aperta de novo.
- Peso extra de instalação (modelo de fala) e consumo de CPU a medir na F1b.
- A F1b abre com o estudo técnico: gasto de cota de uma conversa de 10 minutos, reconhecimento local no
  italiano e no russo do dono, isolamento de configuração e teste de escuta das vozes locais.
