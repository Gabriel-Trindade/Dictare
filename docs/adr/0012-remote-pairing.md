# 0012: Exposição na rede só com pareamento e autenticação (F3)

- **Status:** Proposed
- **Data:** 2026-12-22
- **Requisitos e decisões relacionados:** RF-60, RF-61, RF-62, RF-63, RN-13, RNF-12

Não é decisão aprovada: é uma proposta da F3, sem id de pendência próprio ainda. O protocolo de
pareamento e a guarda do segredo estão em aberto; ver `docs/architecture/pending-decisions.md`.

## Contexto

O celular é o objetivo principal do produto, como controle remoto do computador (design de produto,
seção 1). Isso obriga o núcleo a ouvir fora do `localhost`, e núcleo exposto sem autenticação dá a
qualquer pessoa na rede acesso ao caderno e à cota de IA do aluno (invariante 9 do `CLAUDE.md`).

## Decisão proposta

- O núcleo só escuta além do `localhost` quando o aluno liga o remoto (RF-63); desligado, nada abre.
- Pareamento explícito do celular antes do primeiro uso (RF-61) e autenticação em toda requisição
  (RF-62).
- A conexão passa por uma rede privada (Tailscale) entre o celular e o computador; não existe servidor
  intermediário do autor (ADR 0002).
- Só o crate `remote` abre sockets (regra R5, a fiscalizar no scaffold).

## Alternativas consideradas

- **Retransmissão em nuvem do autor.** Facilita a conexão, mas passa o dado do aluno por um servidor do
  autor e quebra a invariante 2.
- **Porta aberta sem autenticação, em rede local.** Proibida pela invariante 9: rede doméstica não é
  fronteira de confiança.

## Consequências

- Em aberto: protocolo de pareamento (código curto, QR, par de chaves), onde o segredo é guardado e
  como se revoga um celular perdido. Decidir antes de escrever a primeira linha do `remote`.
- O requisito de a interface funcionar fora do app de desktop já está coberto pelo ADR 0009.
- O computador precisa estar ligado; usar o celular com o computador desligado é não-objetivo.
