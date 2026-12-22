# 0007: A repetição espaçada é calculada pelo app

- **Status:** Accepted
- **Data:** 2026-12-22
- **Requisitos e decisões relacionados:** RN-04, RF-40, RF-43, D-02

## Contexto

Combater o esquecimento de vocabulário é um dos objetivos centrais. O agendamento das revisões roda
toda vez que o aluno abre o app e precisa ser instantâneo e gratuito em cota de IA.

## Decisão

O agendamento é função pura no crate `srs`: recebe o estado da palavra, a nota da revisão e "hoje", e
devolve a próxima data. "Hoje" é o dia local do aluno, vindo de um relógio injetado, com os instantes
gravados em UTC. O algoritmo (SM-2, FSRS ou outro) **não é decidido aqui**: é a pendência D-02,
bloqueante na primeira tarefa do `srs`.

## Alternativas consideradas

- **A IA agenda as revisões.** Lento, gasta a cota do aluno e dá resultados diferentes a cada chamada.

## Consequências

- Testável sem rede nem relógio real, porque o tempo entra por parâmetro.
- Trocar o algoritmo depois exige migração; por isso o histórico de revisão deve guardar o
  bastante para recalcular o estado; os campos exatos dependem de D-02 e do formato (D-04).
- O crate `srs` não depende de nenhum módulo nem de crate de I/O (regra R4, a fiscalizar no scaffold).
