---
name: esteira
description: Esteira de entrega do Professor de Idiomas em duas revisões, antes e depois do apply; nunca implementa. Decide o modo pelo progresso do tasks.md da change (nenhuma tarefa marcada, todas marcadas ou apply em andamento). Antes do apply roda escopo, architect-reviewer, security-auditor e ux-accessibility-reviewer preflight, shape só como plano B, e ajusta a forma do tasks.md para o construtor. Depois do apply roda as revisões que vetam, a dieta de testes e o design review.
---

# Esteira de entrega: duas revisões, antes e depois do apply

Esteira de entrega deste repositório. Esta skill é chamada depois do
`/opsx:propose` e depois da construção. Ela faz **duas revisões** e **nunca implementa tarefa do
`tasks.md`**: quem constrói é o `sdd-apply` ou o `/opsx:apply`. Cada chamada roda numa sessão limpa;
o estado mora nos artefatos da change.

| # | Momento | Quem conduz | Sai |
|---|---|---|---|
| 1 | Descobrir | Dono da tarefa + IA (skill `prototipar`, quando houver) | resumo de uma página e capturas aprovadas |
| 2 | Especificar | `/opsx:propose` | artefatos enxutos |
| 3 | **Revisar antes do apply** | **esta skill** | gates feitos, ajustes em `design.md` e `tasks.md` |
| 4 | Revisão do dono | Dono da tarefa | ok para construir |
| 5 | Construir | `sdd-apply` ou `/opsx:apply` | código e tarefas marcadas |
| 6 | **Revisar depois do apply** | **esta skill** | revisões, dieta de testes, design review |
| 7 | Conferir e refinar | Dono da tarefa | tela como ele quer |
| 8 | Fechar | `/opsx:verify` e `/opsx:archive` | change arquivada |

**Ferramentas opcionais.** Ripwire, `agent-browser`, companion do superpowers, `prototipar` e
`sdd-apply`. Cada passo diz o caminho sem elas. Há ripwire quando a skill `ripwire-before-you-build`
está na lista da sessão ou há ferramentas `mcp__ripwire__*`.

## Contratos deste repositório

| Documento | O que governa | Quem consome |
|---|---|---|
| `DESIGN.md` (raiz) | **Sistema visual**: tokens, papéis de cor, tipografia, forma, componentes | `impeccable`, apply, critique |
| `PRODUCT.md` (raiz) | **Verdade de produto**: aluno, posicionamento, restrições duráveis | `impeccable shape`, proposal |
| `docs/superpowers/specs/2026-12-04-professor-de-idiomas-design.md` | **Design do produto**: fases, decisões, anti-objetivos | architect, proposal |
| `docs/conventions/ux-heuristicas.md` | **Heurísticas H1 a H10** e severidade | `ux-accessibility-reviewer` |
| `docs/conventions/multiambiente.md` | **Plataformas** (desktop × celular) | apply, audit |

`DESIGN.md` e `PRODUCT.md` nascem no primeiro Descobrir de tela (`/impeccable init`). Enquanto não
existirem, os passos de design avisam no resumo e seguem pela fonte.

## Divisão de trabalho: agente de UX × impeccable

| | `ux-accessibility-reviewer` (agente) | design review (leitura de `critique` e `audit` do impeccable) |
|---|---|---|
| **Pergunta** | A tela funciona e é usável? | A tela é boa e pertence ao sistema? |
| **Escopo** | Heurísticas H1 a H10, a11y (label, foco, aria), pt-BR, tema, invariantes do `CLAUDE.md` | Conformidade com o `DESIGN.md`, hierarquia visual, ritmo de espaçamento, tipografia, densidade, desempenho percebido, responsividade |
| **Poder** | **Veta** (Blocker, ou 3+ Major) | **Consultivo**: nunca veta sozinho |
| **Formato** | Tabela H1 a H10 + `H<n> · file:line` | Achados de craft com referência ao `DESIGN.md` |

**Exceção única:** um achado do impeccable que coincida com invariante do `CLAUDE.md` (string fora da
tradução, cor semântica usada como enfeite) **é** blocker, mas aí o agente também vai pegá-lo. Se só
o impeccable pegou, trate como Major e corrija. Nunca rode os dois no mesmo escopo.

## Entrada e modo

Nome da change: o que o usuário passou ou, sem nome, a change ativa mais recente em
`openspec/changes/<nome>/` (fora de `archive/`, `proposal.md` mais recente). Depois rode:

```bash
openspec instructions apply --change <nome> --json
```

Leia `progress: { total, complete, remaining }`, `contextFiles` e o array `tasks` (`{ id, description, done }`).
**Fechadas** = `complete` mais as tarefas abertas canceladas: `description` riscada (`~~...~~`) ou com
`CANCELADA`.

| Situação | O que fazer |
|---|---|
| sem `tasks.md` (`contextFiles` sem `tasks`, ou `total == 0`) | não roda nada; diga que falta gerar as tarefas (`/opsx:propose` ou `/opsx:continue`) |
| `complete == 0` | **Revisão antes do apply** |
| fechadas `== total` | **Revisão depois do apply** |
| qualquer outro caso | não roda nada; avise "apply em andamento (`complete`/`total` tarefas)", liste as abertas e diga para terminar a construção com o `sdd-apply` ou o `/opsx:apply` e chamar `/esteira` de novo (ou `/esteira <nome> depois`, se o que falta é só validação manual) |

**Modo forçado:** `/esteira <nome> antes` ou `/esteira <nome> depois` pula a tabela. No modo depois
forçado, liste no resumo as tarefas que ficaram abertas.

Anuncie o modo numa linha antes de começar. Nos dois modos, o fim é um resumo e uma parada.

## Setup do impeccable (uma vez por sessão)

Na **primeira** vez que um step de design for disparar nesta sessão, rode:

```bash
.claude/skills/impeccable/scripts/impeccable context --target <arquivo ou rota alvo>
```

No Windows sem `sh`, troque `impeccable` por `impeccable.cmd`. Ele carrega `PRODUCT.md`, `DESIGN.md`
e o surface brief da tela. **Não rode de novo** nos passos seguintes. Se devolver `CONTEXT_STALE`,
**reporte no resumo final e siga**; nunca conserte drift como efeito colateral de uma change.

## Revisão antes do apply

Roda depois do `/opsx:propose` e **antes** da revisão do dono da tarefa, para ele ler os artefatos já
com o que os gates mudaram. Os gates são consultivos: o que você resolve sozinho (ajustar `design.md`
ou `tasks.md`, aceitar a recomendação padrão do architect) você aplica e segue. Pare para perguntar só
em decisão de produto (o que o aluno vê) ou em alternativa que exige a escolha dele.

### A1. Escopo

Leia o `proposal.md` e ligue as flags:

| Flag | Palavras e sinais |
|---|---|
| `motor?` | "Claude Code", "claude", "codex", "motor", "prompt", "saída estruturada", "esquema", execução de processo |
| `credenciais?` | "login", "token", "credencial", "conta", "assinatura", variável de ambiente, arquivo de configuração da IA |
| `caderno?` | "caderno", "vocabulário", "repetição espaçada", "nível", "arquivo de professor", "migração", persistência local |
| `rede?` | "servidor", "porta", "celular", "PWA", "pareamento", "túnel", "Tailscale", "WebSocket", `0.0.0.0` |
| `voz?` | "voz", "microfone", "áudio", "fala", "escuta", "Whisper", "síntese" |
| `nucleo?` | `src-tauri/`, "comando do Tauri", "capability", "permissão do Tauri", "camada adaptadora" |
| `ui?` | "tela", "página", "modal", "componente", "form", "exercício", "lição", "tema", "responsivo" |
| `newSurface?` | **Tela, fluxo, modal ou preview que não existe ainda**: "nova tela", "novo fluxo", "novo tipo de exercício", "onboarding", "empty state" novo, "redesenho" aprovado pelo dono. **Ajuste pontual em tela existente NÃO liga esta flag.** |

Mostre o escopo numa linha, com `newSurface?`.

### A2. `architect-reviewer` (sempre)

- **Com ripwire:** rode a skill `ripwire-before-you-build` com o objetivo da change e passe ao agente o
  escopo real que ela devolver.
- **Sem ripwire:** invoque o agente só com o nome da change.

Vereditos:
- **APPROVED** → siga.
- **NEEDS_DECISIONS** → mostre a lista `🔄 ALTERNATIVE PROPOSED`, pergunte o que aceitar ou recusar,
  edite `design.md`/`tasks.md` e chame de novo para a checagem final.
- **NEEDS_FIXES** → aplique as correções mecânicas (ou pergunte pelo `/opsx:continue`) e chame de novo.

### A3. `security-auditor` preflight (condicional)

Se QUALQUER uma de {motor, credenciais, rede, nucleo}, OU o proposal fala em executar processo,
caminho de arquivo vindo de fora, HTML vindo da IA, permissão nova do Tauri ou dependência nova →
invoque o `security-auditor` em modo **preflight**.
- **READY_FOR_APPLY** → siga.
- **NEEDS_DESIGN_UPDATES** → acrescente as tarefas de mitigação ao `tasks.md` e chame de novo.

Senão, pule.

### A4. `ux-accessibility-reviewer` preflight (só com `ui?`)

Antes de invocar, **confira você mesmo** se o `proposal.md` tem a seção **"Impacto de UX
(heurísticas)"** com 2 a 4 heurísticas declaradas (invariante 12 do `CLAUDE.md`):
- **Ausente** → infira as 2 a 4 tensionadas pelo proposal, escreva a seção e siga.
- **Presente** → passe a lista ao agente como escopo do preflight.

O preflight confirma que cada heurística declarada tem decisão concreta no `design.md` (carregamento,
vazio e erro com texto pt-BR, inclusive motor ausente, sem login e cota estourada; saída de cada ação;
tema; a11y). Lacuna vira tarefa no `tasks.md`. Não veta. Sem `ui?`, pule.

### A5. `/impeccable shape`, só como plano B

Roda só quando `ui?` e `newSurface?` são verdadeiros **e não há resumo do Descobrir**. Há resumo quando
o `proposal.md` ou o `design.md` citam `docs/superpowers/specs/<data>-<slug>-resumo.md`, ou quando
existe `.superpowers/prototypes/<slug>/aprovado.md` da tela da change.

Faça o setup do impeccable e invoque a skill `impeccable` com `shape <superfície>`. A saída vira o
`design.md`; o que virar trabalho entra no `tasks.md`. Se o `shape` propuser **mudar o que o aluno
vê** de um jeito que o `proposal.md` não previu, **pare e pergunte ao dono do produto**. O `shape`
termina em plano, nunca em código.

### A6. Forma do `tasks.md` para o construtor

O construtor só faz o que está escrito. Confira e, se faltar, acrescente:
- **Grupo de UI termina em polish:** a última tarefa do grupo é `/impeccable polish <arquivos do
  grupo>`. Polimento preserva; nunca redesenha nem amplia escopo.
- **Testes primeiro:** grupo que mexe no caderno, na repetição espaçada, na correção de exercício, na
  validação da saída do motor, em credenciais ou em rede começa por uma tarefa que escreve os testes
  vitais que falham (invariante 15), antes do código.
- **UI aponta para o Descobrir:** quando há resumo, cada tarefa de UI cita o spike e as capturas
  (`.superpowers/prototypes/<slug>/`).
- **Grupo autossuficiente:** cada grupo roda num contexto limpo; o que ele precisa ler está citado nele.
- **Spike do Descobrir sai:** quando o `aprovado.md` lista spike, o último grupo de UI ganha a tarefa
  "remover o spike (`<caminhos do aprovado.md>`)", salvo o arquivo que a implementação reaproveita.
- **Sem tarefa manual:** validação no navegador, typecheck e build finais não viram tarefa; são da
  revisão depois do apply (D2, D5, D6). Se houver, tire.

Sem `ui?`, pule a checagem de polish e de capturas; a de testes primeiro continua.

### A7. Teto de tamanho

| Artefato | Teto |
|---|---|
| `proposal.md` | 60 linhas (uma página) |
| `design.md` | 150 linhas: tabela de decisões e só o que o resumo do Descobrir não cobre |
| `tasks.md` | 1 ou 2 linhas por tarefa; "Validação" só quando não é óbvia |

Proponha a versão condensada sem mudar decisão. Não reescreva sem o ok do dono da tarefa.

### Fim da revisão antes

```
## Revisão antes do apply: <change>
- Escopo: ui <s/n> · newSurface <s/n> · motor · credenciais · caderno · rede · voz · nucleo
- Vereditos: architect <…> · security pre <…|pulado> · ux pre <…|pulado> · shape <rodou|pulado: há resumo do Descobrir|pulado: sem superfície nova>
- Mudou em design.md e tasks.md: <lista curta>
- Tetos: <ok | passou: artefato, linhas>
- Decisões pendentes do dono da tarefa: <lista | nenhuma>
```

Termine com a frase: "Revise os artefatos; para construir, rode o `sdd-apply` ou o `/opsx:apply`.
Depois da construção, rode `/esteira` de novo (revisão depois do apply), antes do `/opsx:verify` e
do `/opsx:archive`." **Pare aqui.** Nunca chame o apply.

## Revisão depois do apply

Roda quando o construtor marcou todas as tarefas (o `sdd-apply` emenda esta revisão sozinho no fim).
Refaça o A1 para ter as flags e leia, no `proposal.md`, as heurísticas declaradas.

**O que a esteira edita aqui.** Ela não implementa tarefa do `tasks.md`, mas aplica as correções da
própria revisão: as pequenas e locais de um veto, as de fidelidade do design review, a dieta de testes
e os comandos de design que o dono da tarefa escolher no painel. Veto que pede mais que isso vira um
**grupo de correções** no fim do `tasks.md` e a revisão para ali:

```
## N. Correções da revisão depois do apply
- [ ] N.1 <o que corrigir, em que arquivo> (veto do <agente>: <porquê em uma linha>)
```

### D1. `code-quality-reviewer` (sempre, veta)

- **Com ripwire:** antes do agente, rode `ripwire-change-check` e `ripwire-quality-bar` e passe ao
  agente o que voltar.
- **Sem ripwire:** o agente recebe só o diff.

**APPROVED** → siga. **VETOED** → corrija os Blockers pequenos e locais e chame de novo; o resto vira o
grupo de correções.

### D2. `ux-accessibility-reviewer` postflight (só com `ui?`, veta)

Invoque sobre o diff, com as heurísticas declaradas como gate. Ele devolve a tabela **H1 a H10** e os
achados no formato `H<n> · file:line: o que o aluno observa → consequência`.
- **APPROVED** → siga. **VETOED** → como no D1.
- Itens em "Fora de escopo de review" **não vetam**: vão para "Decisões pendentes do dono do produto".

### D3. `security-auditor` postflight (quando o A3 valia, veta)

Mesmas condições do A3. Invoque em modo **postflight** sobre o diff. **APPROVED** → siga.
**REJECTED** → liste Critical e High; o que é local, corrija; o resto vira o grupo de correções.

### D4. Dieta de testes

Liste os testes que o diff criou ou mudou (`git diff --name-only --diff-filter=AM
$(git merge-base main HEAD) -- '*.test.ts' '*.test.tsx' 'src-tauri/tests/**'`, os módulos Rust com
`#[cfg(test)]` tocados, mais os novos ainda fora do git). Aplique a invariante 15 do `CLAUDE.md`:
- **Fica o vital:** caderno e repetição espaçada, correção de exercício, validação da saída do motor,
  credenciais e rede, migração de formato, regra de negócio.
- **Sai:** teste de visual (texto na tela, classe, ordem, posição, "renderiza"), de andaime e repetido.

Antes de apagar, **copie** cada arquivo que vai mexer para `.superpowers/review/<change>/dieta/<caminho>`.
Arquivo novo da change: apague o arquivo ou o caso. Arquivo que já existia: tire só os casos que o diff
criou ou mudou. **Reporte a lista com o motivo de cada um** e o comando de volta
(`cp .superpowers/review/<change>/dieta/<caminho> <caminho>`). Depois rode os testes que ficaram nos
arquivos tocados (`npx vitest related --run <arquivos> --reporter=dot` e `cargo test <módulo>`).

### D5. Design review (só com `ui?`)

Leia `design-review.md`, nesta pasta, e siga. Sem `ui?`, pule.

### D6. Checagem de pronto

Confira o subconjunto aplicável e marque cada item como ok, n/a ou falhou (com o quê):
- A implementação satisfaz o proposal e as specs da change; invariantes do `CLAUDE.md` respeitadas.
- Regra de negócio no núcleo ou em função pura; nada de regra na interface (invariante 5).
- Nenhuma leitura de credencial da IA; nenhum dado do aluno saindo da máquina (invariantes 1 e 2).
- Toda saída do motor validada; erro tratado com texto pt-BR (invariantes 4 e 6).
- Caderno: o app é dono, migração presente se o formato mudou (invariante 3).
- Rede: nada exposto sem pareamento e autenticação (invariante 9).
- UI com carregamento, vazio, erro e sucesso; claro, escuro e larguras conferidos (o D5 cobre).
- Spike do Descobrir removido, salvo o que a implementação reaproveitou.
- Checagens, uma vez cada, aqui no fim: `npm run lint`; testes relevantes; `openspec validate <change>
  --strict` se artefato do OpenSpec mudou; `cargo clippy` e `cargo test`; typecheck e build
  (`npm run build`), **salvo** se já passaram nesta sessão (último lote do `sdd-apply`) e D1 a D5 não
  mexeram em código.

### Fim da revisão depois

```
## Revisão depois do apply: <change>
- Escopo: ui <s/n> · newSurface <s/n> · motor · credenciais · caderno · rede · voz · nucleo
- Vereditos: code-quality <…> · ux post <…|pulado> · security post <…|pulado>
- Corrigido pela revisão: <lista curta>
- Dieta de testes: apagados <n> (<arquivo ou caso: motivo>) · ficaram <n>
- Design review: fidelidade <n corrigidos, n no painel> · escolhidos pelo dono da tarefa <lista|nenhum> · passada final <ok|achados>
- Pronto: <ok / n/a / falhou, por item que importa>
- Decisões pendentes do dono do produto: <lista | nenhuma>
```

Termine com: "Para fechar: `/opsx:verify` e `/opsx:archive`." **Pare aqui.** Não sugira mensagem de
commit: o commit é do dono da tarefa.

## Comandos impeccable sugeridos e avulsos

| Comando | Quando |
|---|---|
| `/impeccable clarify <tela>` | Copy, labels e mensagens de erro (H2/H9 com foco em texto) |
| `/impeccable adapt <tela>` | Adaptar para viewport ou ambiente específico (ex.: celular na F3) |
| `/impeccable harden <tela>` | Estados de erro, i18n, casos de borda |
| `/impeccable onboard <tela>` | Primeiro uso, empty state, ativação (ex.: o construtor de professores) |
| `/impeccable layout` · `typeset` · `colorize` | Ajuste focado de espaçamento, tipografia ou cor |
| `/impeccable distill` · `quieter` · `bolder` | Ajuste de intensidade da tela |
| `/impeccable live` | Iteração visual no navegador com variantes |
| `/impeccable extract <alvo>` | Promover padrão repetido a token ou componente do sistema |
| `/impeccable document` | Regenerar `DESIGN.md` quando o sistema visual tiver drifted |

## Guardrails

- **Nunca implemente tarefa do `tasks.md`** e nunca chame `/opsx:apply` nem o `sdd-apply`.
- Com apply em andamento (parte das tarefas marcada), não rode revisão nenhuma.
- Gates que vetam (D1, D2, D3): a revisão corrige só o que é pequeno e local; o resto vira o grupo de
  correções no `tasks.md`.
- **Shape, polish e design review nunca ampliam o escopo da change.** Achado que só se resolve
  redesenhando vai para "Decisões pendentes do dono do produto".
- **Nunca rode os dois reviews de UI no mesmo escopo.** Achado repetido nos dois é sinal de que a
  fronteira rompeu: reporte uma vez só.
- `impeccable context` roda **uma vez por sessão**. `CONTEXT_STALE` é reportado, nunca consertado
  como efeito colateral.
- Typecheck e build completos no máximo uma vez por sessão, no D6.
- Sem sugestão de mensagem de commit: o commit é do dono da tarefa.
- Concentre os vereditos nos resumos; não despeje a saída crua dos agentes.
- "skip design" → modo antes sem o A5; modo depois sem o D5.
