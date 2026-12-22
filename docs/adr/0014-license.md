# 0014: Licença do projeto

- **Status:** Proposed
- **Data:** 2026-12-22
- **Requisitos e decisões relacionados:** D-01, D-05, DEC-02, RNF-02

Não é decisão aprovada: ver D-01 em `docs/architecture/pending-decisions.md`. Precisa ser confirmada
pelo dono antes da primeira publicação.

## Contexto

O Dictare é open source desde o primeiro dia e gratuito (DEC-02). A licença define o que terceiros podem
fazer com o código: usar, modificar, redistribuir e vender.

## Proposta

**AGPL-3.0.** Quem modificar e distribuir, ou oferecer o app como serviço em rede, precisa abrir o código
da versão modificada. Isso protege contra uma cópia comercial fechada. Se houver monetização no futuro
(D-05), o conteúdo vendido (pacotes de tema, vozes) ficaria fora do repositório, com licença própria
(design de produto, seção 8).

## Alternativas consideradas

- **MIT e Apache-2.0.** Máxima adoção e menos atrito, mas permitem fork fechado e comercial.
- **GPL-3.0.** Copyleft forte, mas sem a cláusula de rede: um serviço hospedado a partir de código
  modificado não precisaria abrir nada.

## Consequências

- A AGPL afasta algumas empresas que proíbem a licença; para um app pessoal de aprendizado, o custo é
  baixo.
- Contribuições externas ficam sob a mesma licença; vale um aviso de contribuição no `CONTRIBUTING`
  quando o repositório for aberto a contribuidores.
- Antes de publicar: conferir a compatibilidade da licença com as dependências (RNF-02).
