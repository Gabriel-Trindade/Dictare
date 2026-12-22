# 0002: Local primeiro, os dados e o processamento do aluno ficam na máquina dele

- **Status:** Accepted
- **Data:** 2026-12-22
- **Requisitos e decisões relacionados:** RN-01, RNF-10, RNF-61, DEC-03

## Contexto

O produto usa a assinatura de IA que o aluno já paga, então o custo de inferência do autor é zero
(DEC-03). Isso só se sustenta se o autor também não opera servidor nenhum. O caderno do aluno (erros,
vocabulário, nível) é dado pessoal sobre como a pessoa escreve e fala; levá-lo para fora do computador
dela contraria o anti-objetivo do design de produto.

## Decisão

Nenhum servidor do autor e nenhuma telemetria com conteúdo de lição ou caderno. Os dados ficam em
arquivos na máquina do aluno. O único tráfego de saída é o que o CLI oficial de IA faz por conta
própria, sob o login do próprio aluno.

## Alternativas consideradas

- **Sincronização na nuvem do autor.** Resolveria o uso em vários dispositivos, mas cria servidor,
  custo e responsabilidade sobre dado pessoal. Fica fora até a F4 e depende de D-05.
- **Telemetria opcional.** Rejeitada: mesmo opcional, abre um canal por onde conteúdo pode sair, e o
  projeto não tem pergunta de produto que ela responda.

## Consequências

- Sem sincronização entre dispositivos; o backup do caderno é do aluno.
- O celular, na F3, não tem servidor próprio: passa pelo computador do aluno (ADR 0012).
- O diagnóstico de problemas depende de logs locais, sem conteúdo do aluno (RNF-60).
