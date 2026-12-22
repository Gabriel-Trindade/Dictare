# Registros de decisão de arquitetura (ADR)

Cada decisão significativa de arquitetura do Dictare vira um ADR: um arquivo curto com o contexto, a
decisão, as alternativas descartadas e as consequências, para quem chegar depois entender o porquê e não
só o resultado. O formato segue Architecture Decision Records (Michael Nygard, 2011).

## Índice

| ADR | Decisão | Status |
|---|---|---|
| [0001](0001-modular-workspace.md) | Workspace modular, módulos hexagonais, fronteiras que o build vai fiscalizar | Accepted |
| [0002](0002-local-first.md) | Local primeiro: dados e processamento do aluno ficam na máquina dele | Accepted |
| [0003](0003-official-cli-no-credentials.md) | Conduzir o CLI oficial de IA; nunca ler, copiar nem guardar as credenciais dele | Accepted |
| [0004](0004-engine-port.md) | O motor de IA fica atrás de uma porta; Claude Code primeiro, Codex depois | Accepted |
| [0005](0005-engine-output-validation.md) | Toda saída do motor é validada contra um esquema antes do uso | Accepted |
| [0006](0006-notebook-ownership.md) | O app é dono do caderno; a IA propõe sugestões estruturadas | Accepted |
| [0007](0007-spaced-repetition-by-app.md) | A repetição espaçada é calculada pelo app | Accepted |
| [0008](0008-stateless-calls-and-conversation-session.md) | Chamadas sem sessão nas lições; um processo longo só na conversa falada | Proposed |
| [0009](0009-interface-adapter-layer.md) | A interface chega ao núcleo só por uma camada adaptadora | Accepted |
| [0010](0010-save-every-answer.md) | A lição é salva a cada resposta | Accepted |
| [0011](0011-local-voice.md) | Voz local e sempre pulável; sem reconhecimento de fala na nuvem | Accepted |
| [0012](0012-remote-pairing.md) | Exposição na rede só com pareamento e autenticação (F3) | Proposed |
| [0013](0013-storage-format.md) | Formato de armazenamento do arquivo do professor e do caderno | Proposed |
| [0014](0014-license.md) | Licença do projeto | Proposed |
| [0015](0015-interface-localization.md) | Internacionalização da interface: catálogos, chaves estáveis, o núcleo devolve códigos | Proposed |

## Status

- **Proposed:** proposta em discussão. Não vale como decisão e nenhum código se apoia nela.
- **Accepted:** decisão tomada e em vigor.
- **Superseded por NNNN:** substituída por outro ADR, que passa a valer.

Escolha pendente nunca vira decisão aprovada: fica Proposed e tem uma linha em
`docs/architecture/pending-decisions.md`.

## Modelo

```markdown
# NNNN: Título

- **Status:** Proposed | Accepted | Superseded por NNNN
- **Data:** AAAA-MM-DD
- **Requisitos e decisões relacionados:** RF-nn, RNF-nn, RN-nn, DEC-nn, D-nn

## Contexto
## Decisão
## Alternativas consideradas
## Consequências
```

Nome do arquivo: `NNNN-titulo-em-ingles.md`. Texto em português do Brasil. Padrões e técnicas nomeados
levam autor e ano na primeira vez que aparecem, para quem quiser estudar.

## Protocolo de decisão

1. **Decisão significativa de arquitetura vira ADR.** Escolha pequena e reversível não vira; o
   `design.md` da change diz por que não virou.
2. **Decisão de negócio ou de produto vira `DEC-nn`** em `docs/requirements/requirements.md`.
3. **Decisão ainda não tomada vira `D-nn` ou `PF-nn`** em `docs/architecture/pending-decisions.md`, com
   o impacto e o momento em que passa a bloquear o trabalho ("fica bloqueante em").
4. **Ninguém decide pendência no código**, nem pessoa nem IA: pergunta ao dono.
