# 0010: A lição é salva a cada resposta

- **Status:** Accepted
- **Data:** 2026-12-22
- **Requisitos e decisões relacionados:** RN-06, RF-25, RNF-20, RNF-21

## Contexto

A cota do plano de IA pode estourar no meio de uma lição, e o app pode ser fechado a qualquer momento.
Perder 10 exercícios já respondidos por causa disso é um anti-objetivo: a experiência de estudo não pode
punir o aluno por um limite que ele não controla.

## Decisão

O estado da lição é gravado a cada resposta. Depois de cota estourada ou de o app fechar, a lição
retoma de onde parou, sem refazer exercícios respondidos nem chamar de novo o motor para o lote já
gerado.

**Consequência proposta (não decidida):** a gravação usa escrita atômica de arquivo (escrever num
temporário e renomear), para uma queda no meio da escrita não deixar o arquivo pela metade. Vira
decisão quando o formato de armazenamento for escolhido (ADR 0013).

## Alternativas consideradas

- **Gravar só no fim da lição.** Mais simples, e perde tudo na queda.
- **Log de eventos com reconstrução do estado.** Resistente a falha, mas complexidade sem necessidade
  para um arquivo pequeno de uma pessoa só.

## Consequências

- Muitas gravações pequenas por lição; o formato escolhido precisa tolerar isso sem custo perceptível.
- O resumo e a correção em segundo plano também precisam ser retomáveis, não só as respostas.
