# 0006: O app é dono do caderno; a IA propõe sugestões estruturadas

- **Status:** Accepted
- **Data:** 2026-12-22
- **Requisitos e decisões relacionados:** RN-03, RN-11, RF-10, RF-11, RF-13, RF-14, RF-17

## Contexto

O caderno guarda os erros recorrentes, o vocabulário com histórico de revisão e o nível por pilar. É
ele que torna o professor adaptativo, então precisa ser confiável e legível. Deixar o modelo editar o
arquivo inteiro mistura geração de texto com integridade de dado.

## Decisão

A IA devolve sugestões estruturadas (erros observados, palavras novas, ajuste de nível). O app as
valida (ADR 0005) e as mescla; a IA nunca reescreve o arquivo. O aluno pode editar o caderno à mão, e
o app valida o arquivo ao carregar. As regras de mescla são código do crate `notebook`.

## Alternativas consideradas

- **A IA mantém o texto do caderno.** Cada chamada reescreveria o arquivo e, com o tempo, derivaria,
  esqueceria entradas ou corromperia o formato.
- **Formato opaco, só o app lê.** Mais simples de validar, mas contraria a promessa de arquivos
  legíveis e editáveis (ADR 0002).

## Consequências

- A mescla (deduplicar erros, somar ocorrências, reagendar palavras) é regra de negócio testável, sem
  depender do modelo.
- O formato concreto do arquivo está em aberto e é tratado no ADR 0013.
- Arquivo editado à mão e inválido vira erro tratado ao carregar, com texto claro para o aluno.
