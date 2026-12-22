# Design review (D5 do modo depois)

**Para quê:** o dono da tarefa olha a tela e sente qual comando de design ela pede. Esta etapa põe na frente
dele o construído, o protótipo aprovado e as sugestões, e corrige sozinha só o que é infidelidade.
Não repete heurística: H1 a H10 e a11y básica são do `ux-accessibility-reviewer` (D2).

Pastas: `<proto>` = `.superpowers/prototypes/<slug>/` (capturas `<largura>-<tema>.png` e
`aprovado.md`); `<rev>` = `.superpowers/review/<change>/`. O `<slug>` vem do resumo do Descobrir citado
no `proposal.md` ou no `design.md`; sem citação, procure `<proto>` com o nome da change.

## 0. Qual caminho

| Tem `agent-browser` | Tem `<proto>/aprovado.md` | Caminho |
|---|---|---|
| sim | sim | completo: passos 1 a 6 |
| sim | não | passos 1, 3, 4, 5 e 6, sem inventário de fidelidade (não há com o que comparar) |
| não | qualquer | **plano B**: pela fonte (fim deste arquivo) |

## 1. Capturas do construído

- Mesmas larguras e temas que existem em `<proto>` (padrão: `1366`, `1920`, `390`, tema `claro`; o
  `escuro` quando o protótipo tem). A rota e o estado vêm da linha `Telas capturadas` do `aprovado.md`.
- A interface precisa estar de pé com os dados de demonstração (`npm run dev`, seção "Comandos" do
  `CLAUDE.md`; confira a porta que ele imprimiu antes de subir outro). Sessão:
  `agent-browser --session review --headed open http://localhost:<porta>/<rota>`.
- **Celular:** com o servidor de pé, exponha-o (`expor-mock`, skill `prototipar`, seção 4.1) e entregue
  ao dono da tarefa o link `celular` junto com o caminho das capturas. Pare o túnel ao fim do D5.
- Depois de qualquer correção em hook, recarregue e confira se os dados de demonstração continuam.
- Para cada largura: `agent-browser set viewport <largura> <altura>` (768, 1080, 844) e
  `agent-browser screenshot <rev>/construido-<largura>-<tema>.png`. Copie as do protótipo para
  `<rev>/prototipo-<largura>-<tema>.png`, para o painel achar as duas lado a lado.

## 2. Fidelidade ao protótipo

Inventário dos elementos principais do protótipo aprovado (título, número ou gráfico principal, ações,
blocos, estados que o `aprovado.md` cita). Para cada um, um veredito:

| Veredito | O que fazer |
|---|---|
| **bate** | nada |
| **adaptou** (com motivo) | anote o motivo; vai para o painel como informação |
| **falta** ou **contradiz**, e se resolve localmente sem mudar escopo | **corrija agora**, recapture e liste em "Fidelidade, já corrigido" |
| **falta** ou **contradiz**, e pede mais que isso | item do painel, com o porquê |
| **acrescentou sem aprovação** | item do painel; não remova sozinho |

`agent-browser diff screenshot --baseline <rev>/prototipo-<largura>-<tema>.png` ajuda a achar
diferença de posição e cor; o veredito é seu.

## 3. Craft

Faça o setup do impeccable uma vez (`impeccable context --target <rota>`) e leia a tela com os olhos do
`critique` e do `audit`, sem repetir heurística:
- **critique:** hierarquia (o olho vai ao lugar certo?), ritmo de espaçamento, tipografia na rampa do
  `DESIGN.md`, cor semântica (verde acerto, vermelho erro, nunca decoração), consistência com as
  telas vizinhas;
- **audit:** a11y além do agente (contraste nos dois temas, alvo de toque), desempenho percebido
  (animação leve: só `transform`, `opacity`, `stroke-dashoffset`, roda uma vez e para), responsivo nas
  três larguras.

Achado de contraste ou tema se corrige agora (invariante 13). Achado de craft pontual e barato
(espaçamento, estado faltando, `aria-label`): corrija agora e liste em "já corrigido".

## 4. O que a tela pede

Até **cinco** sugestões, cada uma presa a uma área da tela, com o comando do impeccable que a resolve
(`bolder`, `quieter`, `animate` leve, `delight`, `layout`, `typeset`, `colorize`, `clarify`, `distill`,
`adapt`) e uma linha de porquê. Prefira o que nasce da fidelidade e do craft; não invente sugestão para
completar cinco.

**Carta coringa**, quando a skill `prototipar` existe na máquina
(`~/.claude/skills/prototipar/scripts/sortear.mjs`): rode
`node ~/.claude/skills/prototipar/scripts/sortear.mjs --modo <operate|persuade> --instaladas <as da sessão> [--dados]`
(sem `--registrar`), pegue a primeira carta da mão `coringa` que não é a base (`impeccable`) e
escreva como ela caberia nesta tela, pelo `comoUsar` e respeitando os `cuidados`. Sem a `prototipar`,
sem coringa.

Achado que **só se resolve redesenhando** não entra como sugestão: vai para "Decisões pendentes do
dono do produto" no resumo.

## 5. Painel 1A e a espera

Copie `templates/painel-design-review.html` (desta pasta) e preencha:
- **Sem companion:** grave em `<rev>/painel.html` e dê ao dono da tarefa o caminho para abrir no navegador.
- **Com o companion do superpowers de pé:** grave o painel como tela nova na pasta de telas
  (`screen_dir`), copie as capturas para lá e ponha `data-src="/files/"` no `<div class="dr">`.

Cada sugestão e a coringa levam `data-choice="<comando>:<área>"` (ex.: `bolder:numero-principal`) e
`onclick="typeof toggleSelect==='function'&&toggleSelect(this)"`. Depois **pare e espere**: o dono da tarefa
marca no painel (os cliques chegam em `state_dir/events` do companion) ou escreve no chat. Sem
companion, o botão "Rodar os escolhidos" mostra a lista para ele colar no chat.

Quando a escolha chegar:
1. Rode cada comando escolhido na sua área, preservando o escopo da change (polimento preserva;
   nada de feature nova nem copy factual trocada).
2. Recapture as larguras afetadas.
3. **Passada final**, só sobre o que o design review mudou: `code-quality-reviewer` e
   `ux-accessibility-reviewer` (este só com `ui?`). Corrija o que vetarem, se for local.

Não há laço: o que sobrar é refino do dono da tarefa. Siga para o D6.

## Plano B: sem `agent-browser`

Rode o passo 3 pela fonte (os arquivos tocados pela change, o `DESIGN.md` e o `aprovado.md`, se houver)
e o passo 4 com as sugestões que a fonte sustenta. **Peça as capturas** a quem está rodando: as
larguras 1366×768, 1920×1080 e 390×844, no tema claro (e escuro se a change mexe em cor), salvas em
`<rev>/construido-<largura>-<tema>.png`. Com as capturas na pasta, faça os passos 2 e 5 normalmente.
