# Dictare: base de arquitetura e requisitos, plano de implementação

> **Para quem executa:** SUB-SKILL OBRIGATÓRIA: usar `superpowers:executing-plans` (execução inline,
> numa sessão por bloco). Os passos usam checkbox (`- [ ]`). Não usar `subagent-driven-development`.

**Meta:** entregar a documentação de arquitetura, os ADRs, os requisitos, os documentos de módulo e a
passada de renome do Dictare, sem escrever código.

**Arquitetura:** documentos em `docs/`, em português do Brasil, no repositório do Dictare. O
conteúdo descreve um workspace Cargo com um crate por módulo (hexagonal dentro de cada um); as
regras de arquitetura só serão fiscalizadas no scaffold, e os documentos dizem isso.

**Stack:** Markdown, Mermaid para diagramas, `python -I` e `grep` para verificar.

**Spec:** `docs/superpowers/specs/2026-12-22-dictare-architecture-and-requirements-design.md`
(aprovada pelo dono em 22/12/2026). Leia-a inteira antes de começar: este plano a refere por seção.
O design de produto `docs/superpowers/specs/2026-12-04-professor-de-idiomas-design.md` e o
`CLAUDE.md` são as fontes do conteúdo.

**Repositório de trabalho:** `C:\Users\gabri\OneDrive\Documentos\github\professor-de-idiomas`. Todos
os caminhos abaixo são relativos a ele.

## Restrições globais

- Documentação de arquitetura, ADRs, requisitos, módulos e pendências em **português do Brasil**.
  Código, identificadores, comentários, commits, PR e artefatos do OpenSpec em **inglês**. Nomes de
  arquivo e ids (`RF-01`, `ADR 0004`) em inglês.
- **Sem travessão (U+2014) nem meia-risca (U+2013)** em nada que se escreva. Intervalo numérico por
  extenso ("01 a 09").
- **Nenhuma menção a sistema, empresa ou pacote de terceiros usado como referência** (V2 confere). A
  arquitetura é apresentada como própria do Dictare.
- **Não commitar, não criar branch.** O repositório não tem commits. No fim de cada bloco, oferecer a
  mensagem de commit e esperar o dono pedir. Se um dia houver commit: sem `Co-Authored-By`.
- Regra de arquitetura só aparece como "fiscalizada" quando existir mecanismo. Hoje nenhuma existe:
  escrever sempre "a fiscalizar no scaffold".
- Decisão pendente nunca vira "Accepted". Escolha pendente fica em `pending-decisions.md`.
- Os ids e títulos da seção "Registro de ids" abaixo são a fonte única; nenhum documento inventa id.
- Modo Professor: ao fim de cada tarefa, explicar ao dono o que foi feito e por quê, em poucas linhas.
- Papéis: Construtor = Sonnet, inline. Os checkpoints do fim de cada bloco são revisão do Opus (agente
  `cerebro`; se não existir na sessão, `general-purpose` com `model: opus`), uma só por bloco.

## Foco da revisão

Modos de falha que a spec implica e nenhuma tarefa de escrita pega sozinha, do mais provável ao menos:

1. Documento afirmando que uma regra (R1 a R8) já é fiscalizada. Pego em V7.
2. ADR com status "Accepted" cuja decisão ainda é só proposta (0008, 0012 a 0015). Pego em V5.
3. Id citado num ADR ou módulo sem definição nos requisitos. Pego em V6.
4. Edição do `CLAUDE.md` que quebra a regra "os quatro READMEs mudam juntos", ou renumera as
   invariantes que ADRs citam. Pego na Tarefa 14.
5. Renome tocando o que não deve (`.superpowers/`, `.claude/skills/impeccable/`) ou deixando
   `{{APP_NAME}}` para trás. Pego na Tarefa 15.

## Comandos de verificação (V1 a V7)

Rode no Bash, na raiz do repositório. "Sai vazio" significa nenhuma linha de saída.

- **V1, travessões** (nos arquivos novos): 
  `python -I -c 'import pathlib,sys; ds=("docs/adr","docs/architecture","docs/requirements","docs/superpowers/plans","docs/superpowers/specs/2026-12-22-dictare-architecture-and-requirements-design.md"); ps=[p for d in ds if pathlib.Path(d).exists() for p in (pathlib.Path(d).rglob("*.md") if pathlib.Path(d).is_dir() else [pathlib.Path(d)])]; bad=[str(p) for p in ps if "\u2014" in p.read_text(encoding="utf-8") or "\u2013" in p.read_text(encoding="utf-8")]; print(bad); sys.exit(1 if bad else 0)'`
  Esperado: `[]` (pastas que ainda não existem são ignoradas).
- **V2, referências de terceiros** (os colchetes impedem que este comando se ache a si mesmo):
  `grep -rIniE 'm[a]mba|n[e]xus|nestcr[m]|arch[u]nit' --exclude-dir=.git --exclude-dir=.superpowers --exclude-dir=impeccable . ; true`
  Esperado: sai vazio.
- **V3, links relativos** (argumento: pasta): 
  `python -I -c 'import re,sys,pathlib; bad=[(str(p),m) for p in pathlib.Path(sys.argv[1]).rglob("*.md") for m in re.findall(r"\]\(([^)#]+)(?:#[^)]*)?\)", p.read_text(encoding="utf-8")) if not m.startswith("http") and not (p.parent/m).resolve().exists()]; print(bad); sys.exit(1 if bad else 0)' docs/adr`
  Esperado: `[]` e código 0.
- **V4, ids duplicados:** `grep -hoE '^### (RF|RNF|RN)-[0-9]+' docs/requirements/requirements.md | sort | uniq -d; grep -hoE '^\| (DEC|D)-[0-9]+' docs/requirements/requirements.md | sort | uniq -d`
  Esperado: sai vazio.
- **V5, ADRs completos:** `for f in docs/adr/0*.md; do grep -q "$(basename $f)" docs/adr/README.md || echo "fora do índice: $f"; done; grep -L '^- \*\*Status:\*\*' docs/adr/0*.md; ls docs/adr/0*.md | wc -l`
  Esperado: nenhuma linha "fora do índice", nenhum arquivo listado pelo `grep -L`, e `15`.
- **V6, ids definidos:** `for id in $(grep -rohE '\b(RF|RNF|RN|DEC|D)-[0-9]+' docs/adr docs/architecture | sort -u); do grep -qE "^### $id:|^\| $id \|" docs/requirements/requirements.md || echo "indefinido: $id"; done`
  Esperado: sai vazio.
- **V7, nada "fiscalizado" sem mecanismo:** `grep -rniE 'fiscalizad[oa]s? (pelo|pelos|por)|já (é|são) fiscalizad' docs/adr docs/architecture docs/requirements ; true`
  Esperado: sai vazio (a única forma permitida é "a fiscalizar no scaffold").

## Registro de ids (fonte única)

**Formato.** Requisito: título `### RF-nn: Título` seguido de uma tabela de atributos (Ator, Fase,
Prioridade, Origem) e de critérios em Dado / Quando / Então. Decisão: linha de tabela que começa com
`| DEC-nn |` ou `| D-nn |`. Fases: F1, F1b, F1c, F2, F3, F4. Prioridade: Essencial, Importante,
Desejável. Origem: Design (design de 04/12), Estudo de voz (seção 12 do mesmo design), Novo.

**RN (regras de negócio, 01 a 15).** 01 nenhum dado do aluno vai a servidor do autor; 02 o app nunca
lê credenciais da IA do aluno; 03 a IA propõe, o app valida e mescla (a IA nunca reescreve o
caderno); 04 a repetição espaçada é calculada pelo app; 05 exercício fechado é corrigido localmente
e resposta aberta pela IA em segundo plano; 06 a lição é salva a cada resposta; 07 voz é sempre
pulável; 08 o modo discreto é só leitura e escrita; 09 não há nota de pronúncia; 10 o idioma da
interface vem do sistema operacional com inglês de reserva; 11 o arquivo do professor é livre e o
caderno é editável mas validado ao carregar; 12 cada professor tem o próprio caderno; 13 nada é
exposto na rede sem pareamento e autenticação; 14 toda chamada ao motor fixa o modelo explicitamente;
15 a correção da conversa vem em lote, depois dela, numa chamada separada.

**RF (títulos; fase; prioridade).**
- Professor (01 a 07): 01 entrevista monta o professor (F1; Essencial); 02 nível medido por pilar
  dentro da entrevista (F1; Essencial); 03 arquivo do professor legível e editável (F1; Essencial);
  04 vários professores, cada um com seu caderno (F1; Importante); 05 professor de exemplo "inglês
  para devs em busca de vaga internacional" (F1; Essencial); 06 compartilhar e importar arquivo de
  professor (F2; Desejável; origem Novo); 07 entrevista no idioma nativo do aluno e professor no
  idioma-alvo conforme o nível (F1; Importante).
- Caderno (10 a 17): 10 erros recorrentes (F1; Essencial); 11 vocabulário com histórico de revisão
  (F1; Essencial); 12 nível estimado por pilar (F1; Essencial); 13 validação ao carregar, saída
  inválida vira erro tratado e nunca dado corrompido (F1; Essencial); 14 mescla das sugestões da IA
  (F1; Essencial); 15 palavras marcadas na leitura entram na repetição espaçada (F1; Importante); 16
  migração entre versões de formato (F1; Importante); 17 edição manual do caderno (F1; Desejável).
- Lição (20 a 33): 20 lote de uns 10 exercícios gerado no início, a partir do arquivo do professor
  e do resumo do caderno (F1; Essencial); 21 exercícios fechados (múltipla escolha, completar
  lacunas, ordenar palavras) corrigidos na hora pelo app (F1; Essencial); 22 respostas abertas
  corrigidas pela IA em segundo plano, o aluno segue (F1; Essencial); 23 a correção aponta erros e o
  que soa "não nativo" (F1; Essencial); 24 resumo completo no fim da lição (F1; Essencial); 25 salva
  a cada resposta e retomável (F1; Essencial); 26 escolha de modo, discreto ou completo, com pulo
  por exercício (F1b; Importante); 27 leitura com textos reais sobre os temas do aluno, nível
  avançado (F1; Importante); 28 escrita de situações reais, como e-mail, comentário de code review e
  resposta de entrevista (F1; Importante); 29 progressão de iniciante (F1; Importante); 30 conversa
  escrita na mesma tela da conversa falada (F1b; Importante; origem Estudo de voz, proposta); 31
  sessão de conversa falada com um processo longo do motor (F1b; Essencial); 32 correção e novas
  palavras extraídas em lote depois da conversa (F1b; Essencial); 33 escritas não latinas: alfabeto,
  transliteração e teclado na tela (F1c; Importante).
- Repetição espaçada (40 a 43): 40 agendamento das revisões pelo app (F1; Essencial); 41 sessão de
  revisão das palavras vencidas (F1; Essencial); 42 estatísticas de palavras retidas e revisões em
  dia (F1; Importante); 43 vencimento pelo dia local do aluno (F1; Essencial).
- Motor (45 a 50): 45 executar o CLI oficial sem interação, com modelo explícito (F1; Essencial); 46
  saída estruturada pedida e validada contra esquema (F1; Essencial); 47 erros tratados com mensagem
  clara: CLI ausente, sem login, cota estourada, demora, saída inválida (F1; Essencial); 48 progresso
  visível durante a espera e texto chegando aos poucos quando o motor permitir (F1; Importante); 49
  motor selecionável, Claude Code e Codex (F2; Importante); 50 isolar as configurações pessoais do
  usuário do professor (F1b; Importante; origem Estudo de voz).
- Voz (55 a 58, todas F1b): 55 escuta com síntese de fala local (Essencial); 56 conversação com
  reconhecimento de fala local, sem nuvem (Essencial); 57 voz sempre pulável (Essencial); 58
  verificar o que foi dito (palavras, gramática, vocabulário), sem nota de pronúncia (Essencial).
- Remoto (60 a 63, todas F3): 60 a mesma interface servida ao celular como PWA em rede privada
  (Essencial); 61 pareamento do celular (Essencial); 62 autenticação em toda requisição (Essencial);
  63 escuta além do localhost só com o remoto ligado (Essencial).
- Aplicação e interface (65 a 69): 65 idioma da interface pelo sistema operacional, com inglês de
  reserva e troca nas configurações (F1; Essencial); 66 catálogos en e pt-BR na F1 e es, fr, de na
  F2 (F1; Importante); 67 telas de orientação do primeiro uso (F2; Importante); 68 instalação simples
  (F2; Importante); 69 landing page (F2; Desejável).

**RNF (grupos e sementes).**
- Legal e de plataforma (01 a 09): 01 só o CLI oficial em que o usuário já fez login, com risco
  residual dos termos da Anthropic registrado; 02 licença do projeto (D-01).
- Segurança e privacidade (10 a 19): 10 sem telemetria com conteúdo de lição ou caderno; 11 nenhuma
  leitura de credencial; 12 exposição na rede só com pareamento; 13 logs sem conteúdo de lição.
- Confiabilidade (20 a 29): 20 salvar a cada resposta; 21 escrita atômica de arquivo (proposta); 22
  saída inválida do motor vira erro tratado; 23 migração do caderno sem perda.
- Desempenho e custo de cota (30 a 39): 30 correção fechada instantânea, sem chamar o motor; 31 lote
  gerado no início, sem espera por exercício; 32 meta de chamadas por lição: gerar o lote, corrigir
  as abertas e atualizar o caderno (proposta, não medida); 33 app enxuto, na ordem de 10 MB (meta do
  design); 34 referência de voz: primeira palavra em 0,5 a 1,2 s com processo longo, contra 2,1 a
  2,6 s por chamada (Haiku, 3 turnos, uma execução, medição do estudo de voz).
- Manutenibilidade (40 a 49): 40 fronteiras fiscalizadas pelo build (R1 a R8, a fiscalizar no
  scaffold); 41 dieta de testes (invariante 15); 42 regra de negócio no núcleo ou em função pura.
- Portabilidade (50 a 59): 50 Windows primeiro; 51 macOS e Linux depois; 52 a mesma interface roda
  no navegador pela camada adaptadora.
- Observabilidade (60 a 69): 60 logs locais sem conteúdo do aluno; 61 nenhuma telemetria remota.
- Usabilidade, acessibilidade e internacionalização (70 a 79): 70 as 10 heurísticas de Nielsen em
  toda mudança de interface; 71 contrato visual `DESIGN.md` e contraste em tema claro e escuro; 72
  navegação por teclado; 73 paridade de chaves entre catálogos de idioma; 74 texto da interface
  nunca fixo no componente.

**DEC.** 01 o nome é Dictare; 02 open source e gratuito (dono, 22/12/2026); 03 o aluno traz a
própria assinatura de IA, custo de inferência do autor zero; 04 motor: Claude Code primeiro (plano
Pro ou Max), Codex depois; 05 promessa de voz: prática de conversa, sem nota de pronúncia; 06 idiomas
da interface por fase (en e pt-BR na F1, es, fr, de na F2, zh-CN candidato, idiomas da direita para a
esquerda fora); 07 o primeiro usuário é o dono, depois devs que já pagam IA.

**D (em aberto).** 01 licença (AGPL-3.0 proposta); 02 algoritmo de repetição espaçada; 03 esquema de
ids; 04 formato de armazenamento; 05 monetização; 06 colisão do nome Dictare; 07 conjunto final de
idiomas e política para escrita da direita para a esquerda.

**ADRs (arquivo; status).** 0001 `modular-workspace` (Accepted); 0002 `local-first` (Accepted); 0003
`official-cli-no-credentials` (Accepted); 0004 `engine-port` (Accepted); 0005
`engine-output-validation` (Accepted); 0006 `notebook-ownership` (Accepted); 0007
`spaced-repetition-by-app` (Accepted); 0008 `stateless-calls-and-conversation-session` (Proposed,
até o dono confirmar); 0009 `interface-adapter-layer` (Accepted); 0010 `save-every-answer`
(Accepted); 0011 `local-voice` (Accepted); 0012 `remote-pairing` (Proposed); 0013 `storage-format`
(Proposed); 0014 `license` (Proposed); 0015 `interface-localization` (Proposed).

---

## Bloco 1: ADRs

### Tarefa 1: ADRs 0001 a 0003

**Papel:** construtor

**Arquivos:** criar `docs/adr/0001-modular-workspace.md`, `docs/adr/0002-local-first.md`,
`docs/adr/0003-official-cli-no-credentials.md`.

**Ler antes:** spec seções 4, 6.1 a 6.3; `CLAUDE.md` invariantes 1, 2, 9; design de produto seções 3
e 4.

**Interfaces:** consome o "Registro de ids". Produz os três arquivos que o índice da Tarefa 5 lista.

**Formato de todo ADR** (repetido aqui porque cada tarefa vê só a si mesma): título `# NNNN: Título`,
depois a lista `- **Status:**`, `- **Data:** 2026-12-22`, `- **Requisitos e decisões relacionados:**`
(ids do registro, separados por vírgula), e as seções `## Contexto`, `## Decisão`, `## Alternativas
consideradas`, `## Consequências`. Em português. Tamanho típico: 25 a 45 linhas. Nomes de padrão com
autor e ano na primeira vez que aparecem.

- [x] **Passo 1:** escrever o 0001. Contexto: app de uma pessoa só, aprendendo Rust, que ganha o
  celular na F3, e código escrito também por IA, então fronteira precisa ser mecânica. Decisão:
  workspace Cargo, um crate por módulo, camadas `domain`, `application` (com `ports`) e `adapters`
  dentro; superfície pública = reexportação no `lib.rs`; módulos e dependências da spec 6.2; regras
  R1 a R8 da spec 6.3, todas "a fiscalizar no scaffold", R7 só por revisão. Alternativas: A (um crate,
  regra só em teste), C (crate por camada, uns 20 crates), processos separados (custo sem
  necessidade). Consequências: mais `Cargo.toml`; a fiscalização nasce no scaffold; padrões
  Hexagonal (Cockburn, 2005) e Bounded Context (Evans, 2003). Relacionados: RNF-40, RNF-42.
- [x] **Passo 2:** escrever o 0002. Decisão: nenhum servidor do autor, nenhuma telemetria com
  conteúdo; dados em arquivos na máquina do aluno; o único tráfego de saída é o que o CLI oficial de
  IA faz por conta própria. Alternativas: sincronização na nuvem (fora até a F4, D-05), telemetria
  opcional (rejeitada). Consequências: sem sincronização entre dispositivos; backup é do aluno; o
  celular passa pelo computador (ADR 0012). Relacionados: RN-01, RNF-10, RNF-61, DEC-03.
- [x] **Passo 3:** escrever o 0003. Contexto: a Anthropic proibiu em 2026 o reuso de token de
  assinatura; controlar o CLI oficial por outro app é zona cinzenta dos termos (design de produto
  seção 4). Decisão: executar `claude` como processo filho sem interação; nunca ler, copiar nem
  guardar credencial; teste de caminho proibido (R6, a fiscalizar no scaffold). Alternativas: chave
  de API do autor (anti-objetivo), reusar o token da assinatura (proibido pelos termos). Consequências:
  depende de o CLI estar instalado e logado; o risco dos termos continua (RNF-01) e é mitigado pelo
  motor trocável (ADR 0004). Relacionados: RN-02, RNF-01, RNF-11, RF-45, DEC-04.
- [x] **Passo 4:** verificar. Antes: `ls docs/adr` falha. Depois: `ls docs/adr/000[1-3]*.md` lista 3
  arquivos; V1 imprime `[]`; V2 sai vazio; `grep -c '^## ' docs/adr/0001-modular-workspace.md`
  imprime 4.

### Tarefa 2: ADRs 0004 a 0007

**Papel:** construtor

**Arquivos:** criar `0004-engine-port.md`, `0005-engine-output-validation.md`,
`0006-notebook-ownership.md`, `0007-spaced-repetition-by-app.md`, todos em `docs/adr/`.

**Ler antes:** design de produto seções 6.3, 6.4, 6.8 (itens 5), `CLAUDE.md` invariantes 3, 4, 7.

**Interfaces:** mesmo formato da Tarefa 1.

- [x] **Passo 1:** 0004. Decisão: porta `Engine` no crate `engine` com dois modos (avulso e sessão
  longa); adaptadores concretos (Claude Code na F1, Codex na F2) construídos só no `src-tauri`;
  taxonomia de erro: CLI ausente, sem login, cota, demora, saída inválida. Alternativas: amarrar ao
  Claude Code (dependência de um fornecedor), sistema de plugins genérico (sem necessidade).
  Relacionados: RF-45 a RF-49, DEC-04.
- [x] **Passo 2:** 0005. Decisão: todo pedido ao motor declara um esquema de saída e toda resposta é
  validada antes do uso; inválida vira `InvalidOutput`, nunca dado gravado. A política de nova
  tentativa fica para a change do motor (registrar como PF-04 nas pendências). Alternativas: confiar
  no JSON, "consertar" saída inválida (corrompe). Consequências: esquema versionado por tipo de
  pedido; custo de tokens do esquema. Relacionados: RF-46, RF-13, RNF-22.
- [x] **Passo 3:** 0006. Decisão: a IA devolve sugestões estruturadas (erros observados, palavras
  novas); o app valida e mescla; a IA nunca reescreve o arquivo; edição manual permitida e validada ao
  carregar. Alternativas: a IA mantém o texto do caderno (deriva e corrupção), formato opaco
  (contraria "legível"). Consequências: regras de mescla são código do `notebook`; formato no ADR
  0013. Relacionados: RN-03, RN-11, RF-10, RF-11, RF-13, RF-14, RF-17.
- [x] **Passo 4:** 0007. Decisão: o agendamento é função pura no crate `srs`; "hoje" é o dia local do
  aluno por relógio injetado, instantes em UTC; o algoritmo (SM-2, FSRS ou outro) é D-02 e não é
  decidido aqui. Alternativas: a IA agenda (lento e gasta cota). Consequências: trocar o algoritmo
  exige migração, então o histórico de revisão guarda o bastante para recalcular. Relacionados: RN-04,
  RF-40, RF-43, D-02.
- [x] **Passo 5:** verificar: `ls docs/adr/000[4-7]*.md` lista 4; V1 imprime `[]`; V2 sai vazio.

### Tarefa 3: ADRs 0008 a 0011

**Papel:** construtor

**Arquivos:** criar `0008-stateless-calls-and-conversation-session.md`,
`0009-interface-adapter-layer.md`, `0010-save-every-answer.md`, `0011-local-voice.md`.

**Ler antes:** design de produto seções 6.2, 6.5, 6.6, 6.8 e 12; `CLAUDE.md` invariantes 5, 8, 10.

**Interfaces:** mesmo formato da Tarefa 1.

- [x] **Passo 1:** 0008, status **Proposed** (aguarda o dono, chamada C2; escrever essa frase no
  ADR). Contexto e números do estudo de voz: primeira palavra em 0,5 a 1,2 s com processo longo,
  contra 2,1 a 2,6 s por chamada (Haiku, 3 turnos, uma execução, então tratar como indicativo); o
  stdin precisa ser fechado nas chamadas avulsas (pipe aberto fez o CLI esperar uns 3 s); o modelo é
  fixado com `--model`; `--bare` não serve (só aceita chave de API); configurações pessoais vazam
  para o professor. Decisão: lições com chamadas sem sessão (o app monta arquivo do professor, resumo
  do caderno e últimas falas); conversa falada com um processo longo; correção em lote depois.
  Alternativas: sempre sessão (estado no motor, sem paridade com Codex), sempre avulsa na conversa
  (latência). Relacionados: RN-14, RN-15, RF-31, RF-32, RF-45, RF-50, RNF-34.
- [x] **Passo 2:** 0009. Decisão: a interface só chega ao núcleo por uma camada adaptadora, com três
  implementações previstas: IPC do Tauri (F1), simulada para `npm run dev` com dados de demonstração,
  HTTP e WebSocket (F3). Adaptadores de entrada não guardam regra de negócio (R7, só por revisão).
  Alternativas: servidor HTTP local desde a F1 (superfície de rede cedo), componentes chamando o
  Tauri direto (bloqueia celular e demonstração). Relacionados: RNF-42, RNF-52, RF-60.
- [x] **Passo 3:** 0010. Decisão: o estado da lição é gravado a cada resposta; a lição retoma de onde
  parou depois de cota estourada ou app fechado. Consequência **proposta** (marcar assim dentro do
  ADR): escrita atômica de arquivo (temporário e renomeação). Alternativas: gravar só no fim (perde
  tudo), log de eventos (sem necessidade). Relacionados: RN-06, RF-25, RNF-20, RNF-21.
- [x] **Passo 4:** 0011. Decisão: síntese e reconhecimento de fala locais (proposta de reconhecimento:
  Whisper local, decidida no estudo da F1b); sem reconhecimento na nuvem, porque o do navegador pode
  enviar áudio a servidor e quebra a invariante 2; voz sempre pulável; promessa de produto: prática de
  conversa, sem nota de pronúncia, porque o modelo de transcrição normaliza palavra mal pronunciada.
  Consequência: R5 admite processo no `voice` se o reconhecimento rodar fora do processo (chamada C7).
  Relacionados: RN-07, RN-09, RF-55 a RF-58, DEC-05.
- [x] **Passo 5:** verificar: `ls docs/adr/000[8-9]*.md docs/adr/001[0-1]*.md` lista 4; V1 `[]`; V2
  vazio; `grep -l 'Proposed' docs/adr/0008*.md` lista o 0008.

### Tarefa 4: ADRs 0012 a 0015 (todos Proposed)

**Papel:** construtor

**Arquivos:** criar `0012-remote-pairing.md`, `0013-storage-format.md`, `0014-license.md`,
`0015-interface-localization.md`.

**Ler antes:** design de produto seções 6.6, 8, 10, 11; spec seção 6.5 e D-01 a D-07.

**Interfaces:** mesmo formato; os quatro com `Status: Proposed` e a frase "Não é decisão aprovada:
ver D-nn em pending-decisions.md".

- [x] **Passo 1:** 0012 (F3). Proposta: o núcleo escuta além do localhost só com o remoto ligado;
  pareamento do celular e autenticação em toda requisição; rede privada (Tailscale) e nenhum servidor
  intermediário do autor. Alternativas: retransmissão em nuvem (quebra a invariante 2), porta aberta
  sem autenticação (proibida pela invariante 9). Em aberto: protocolo de pareamento e guarda do
  segredo. Relacionados: RF-60 a RF-63, RN-13, RNF-12.
- [x] **Passo 2:** 0013. Já decidido: arquivos legíveis e editáveis, validados ao carregar com versão
  de esquema (RF-13, RF-16). Em aberto (D-04): o formato concreto. Tabela de opções: A arquivo do
  professor em Markdown com frontmatter YAML e caderno em JSON versionado; B tudo em YAML; C índice
  em SQLite. Recomendação do autor do ADR: A (legível, bom para diff e para o prompt do professor). Dizer
  que escolher é do dono. Relacionados: D-03, D-04, RF-03, RF-13, RF-16.
- [x] **Passo 3:** 0014. Proposta AGPL-3.0: a cláusula de rede cobre o uso do app servido ao celular
  (F3) e protege contra cópia comercial fechada. Alternativas: MIT e Apache-2.0 (permitem fork
  fechado), GPL-3.0 (sem cláusula de rede). Conteúdo vendido no futuro fica fora do repositório com
  licença própria (design de produto seção 8). Relacionados: D-01, DEC-02, RNF-02.
- [x] **Passo 4:** 0015. Proposta: catálogo `src/locales/<tag>.json` por idioma, chaves estáveis
  nomeadas pelo significado, formato de mensagem ICU para plural e variação, datas e números por
  `Intl`; idioma inicial do sistema operacional com inglês de reserva; o núcleo devolve código de erro
  e parâmetros, nunca frase; chave faltante cai para o inglês e um teste confere a paridade; tradução
  por IA entra marcada como rascunho. Alternativas: texto fixo (viola a invariante 6), chave igual ao
  texto em inglês (frágil), tradução automática em tempo de execução (custo e inconsistência).
  Biblioteca (i18next com react-i18next ou Lingui) fecha no scaffold. Relacionados: RF-65, RF-66,
  RNF-73, RNF-74, DEC-06, D-07.
- [x] **Passo 5:** verificar: `ls docs/adr/001[2-5]*.md` lista 4; V1 `[]`; V2 vazio.

### Tarefa 5: índice e protocolo de decisão dos ADRs

**Papel:** construtor

**Arquivos:** criar `docs/adr/README.md`.

**Interfaces:** consome os 15 arquivos. Produz o índice que V5 confere e o protocolo que o
`CLAUDE.md` aponta (Tarefa 14).

- [x] **Passo 1:** escrever o README com: uma frase de propósito; tabela de 15 linhas (`ADR | Decisão |
  Status`, cada ADR como link relativo `[0001](0001-modular-workspace.md)`, status do "Registro de
  ids"); seção "Status" (Proposed, Accepted, Superseded por NNNN; "escolha pendente não vira decisão
  aprovada"); seção "Modelo" com o formato da Tarefa 1 em bloco de código; seção "Protocolo de
  decisão" com as quatro regras: (1) decisão significativa de arquitetura vira ADR; pequena e
  reversível não vira, e o `design.md` da change diz por que não virou; (2) decisão de negócio ou de
  produto vira `DEC-nn` nos requisitos; (3) decisão ainda não tomada vira `D-nn` ou `PF-nn` em
  `docs/architecture/pending-decisions.md`, com impacto e "fica bloqueante em"; (4) ninguém, pessoa
  ou IA, decide pendência no código: pergunta ao dono.
- [x] **Passo 2:** verificar: V5 (nenhuma linha "fora do índice", nenhum arquivo listado, `15`); V3
  com `docs/adr` sai vazio; V1 `[]`; V2 vazio.

### Checkpoint do bloco 1

- [x] Revisão do Opus (agente `cerebro`, ou `general-purpose` com `model: opus`): ler os 15 ADRs e o
  README contra a spec e o `CLAUDE.md`. Pontos: status coerente com o registro; nenhum "fiscalizado"
  sem mecanismo (V7 vazio); alternativas reais e não de enfeite; invariantes citadas corretamente;
  consistência entre ADRs (0008 e 0011 sobre o processo longo e o `voice`). Aplicar os achados.
- [ ] Rodar V1, V2, V3 (`docs/adr`), V5, V7. Oferecer ao dono a mensagem de commit
  `docs(adr): add the 15 architecture decision records`. Não commitar.
- [ ] Encerrar a sessão; o bloco 2 começa em sessão nova.

---

## Bloco 2: requisitos e pendências

### Tarefa 6: esqueleto dos requisitos, regras de negócio e decisões

**Papel:** construtor

**Arquivos:** criar `docs/requirements/requirements.md`.

**Ler antes:** spec seções 5, 7 (itens 1 e 6) e 11; design de produto seções 1 a 4 e 8.

**Interfaces:** produz a estrutura que as Tarefas 7 a 9 preenchem, com os marcadores
`<!-- RF aqui -->` e `<!-- RNF aqui -->` nas seções 5 e 6 (removidos na Tarefa 9).

- [ ] **Passo 1:** escrever o cabeçalho (tabela Produto Dictare, Versão 0.1, Data 22/12/2026, Situação
  rascunho para revisão, Responsável Gabriel Trindade) e a tabela de histórico (0.1: primeira versão,
  a partir do design de 04/12 e do estudo de voz).
- [ ] **Passo 2:** seções 1 a 3: introdução (objetivo do documento, escopo e fases F1 a F4 em uma
  tabela, definições e siglas: RF, RNF, RN, DEC, D, PF, ADR, motor, caderno, professor, pilar, modo
  discreto); visão geral (perspectiva do produto, atores: aluno, dono, motor de IA como ator externo,
  celular na F3; restrições; premissas e dependências); convenções (formato de requisito, prioridades,
  origens e fases do "Registro de ids").
- [ ] **Passo 3:** seção 4 "Regras de negócio": um `### RN-nn: Título` por regra, 01 a 15, com a regra
  em uma ou duas frases e a fonte (invariante, seção do design ou ADR).
- [ ] **Passo 4:** seções 5 e 6 apenas com os títulos de grupo e os marcadores. Seção 7 "Decisões":
  7.1 "Decididas" como tabela `| ID | Decisão | Data | Registro |` com `| DEC-01 |` a `| DEC-07 |`;
  7.2 "Em aberto" como tabela `| ID | Decisão | Impacto | Fica bloqueante em |` com `| D-01 |` a
  `| D-07 |` e os "fica bloqueante em" da Tarefa 10.
- [ ] **Passo 5:** verificar. Antes: `ls docs/requirements` falha. Depois: V4 sai vazio;
  `grep -cE '^### RN-' docs/requirements/requirements.md` imprime 15; `grep -cE '^\| (DEC|D)-'
  docs/requirements/requirements.md` imprime 14; V1 `[]`.

### Tarefa 7: requisitos funcionais do núcleo da F1

**Papel:** construtor

**Arquivos:** modificar `docs/requirements/requirements.md` (seção 5).

**Ler antes:** design de produto seções 6.1 a 6.4 e 6.8; "Registro de ids" (RF 01 a 07, 10 a 17, 20 a
29, 40 a 43, 45 a 48).

- [ ] **Passo 1:** escrever os RF de professor, caderno, lição (só os de F1: 20 a 25, 27 a 29),
  repetição espaçada e motor (só os de F1: 45 a 48), cada um como `### RF-nn: Título` com tabela de
  atributos e critérios Dado / Quando / Então observáveis (estado visível, texto exibido, saída
  disponível; nunca "intuitivo"). Cada critério cita a RN que o motiva quando houver. Os critérios de
  RF-22, RF-47 e RF-13 descrevem o que o aluno vê quando a IA falha (motor ausente, sem login, cota
  estourada, saída inválida).
- [ ] **Passo 2:** agrupar por módulo sob títulos `### 5.1 Professor`, `5.2 Caderno`, `5.3 Lição`,
  `5.4 Repetição espaçada`, `5.5 Motor`. Deixar `5.6 Voz`, `5.7 Remoto` e `5.8 Aplicação e interface`
  com o marcador `<!-- RF aqui -->`.
- [ ] **Passo 3:** verificar: V4 sai vazio; `grep -cE '^### RF-' docs/requirements/requirements.md`
  imprime `32` (professor 7, caderno 8, lição 9 com RF-20 a 25 e 27 a 29, repetição 4, motor 4 com
  RF-45 a 48).

### Tarefa 8: requisitos funcionais das fases F1b a F3 e da interface

**Papel:** construtor

**Arquivos:** modificar `docs/requirements/requirements.md` (seção 5).

**Ler antes:** design de produto seções 6.2, 6.5, 6.6, 6.7, 9 e 12; spec seção 6.5.

- [ ] **Passo 1:** escrever RF-26, 30 a 33 (lição, F1b e F1c), RF-49 e 50 (motor), RF-55 a 58 (voz),
  RF-60 a 63 (remoto) e RF-65 a 69 (aplicação e interface), no mesmo formato. Os de F2 e F3 podem ter
  critérios mais curtos (dois cenários); os de F1b e F1c, critérios completos. Marcar RF-30 como
  "proposta" (veio do mock da rodada 4, ainda não aprovada).
- [ ] **Passo 2:** colocar cada RF sob o título de módulo certo (5.3 lição, 5.5 motor, 5.6 voz, 5.7
  remoto, 5.8 aplicação e interface) e remover os marcadores `<!-- RF aqui -->`.
- [ ] **Passo 3:** verificar: V4 sai vazio; `grep -cE '^### RF-' docs/requirements/requirements.md`
  imprime `52` (32 da Tarefa 7 mais 20 daqui: RF-26, 30 a 33, 49, 50, 55 a 58, 60 a 63, 65 a 69). Se
  não bater, conferir contra o "Registro de ids" e escrever o que faltou.

### Tarefa 9: requisitos não funcionais

**Papel:** construtor

**Arquivos:** modificar `docs/requirements/requirements.md` (seção 6).

**Ler antes:** design de produto seções 3, 4 e 12; `CLAUDE.md` invariantes 1 a 15; "Registro de ids"
(RNF).

- [ ] **Passo 1:** escrever os RNF das oito subseções (6.1 legal e de plataforma, 6.2 segurança e
  privacidade, 6.3 confiabilidade, 6.4 desempenho e custo de cota, 6.5 manutenibilidade, 6.6
  portabilidade, 6.7 observabilidade, 6.8 usabilidade, acessibilidade e internacionalização), com
  os ids e sementes do registro, cada um como `### RNF-nn: Título`, atributos e critério mensurável.
  Metas não medidas levam a palavra "proposta" (RNF-32, RNF-33); a medição do estudo de voz leva o
  aviso "uma execução". RNF-40 diz "a fiscalizar no scaffold".
- [ ] **Passo 2:** remover o marcador `<!-- RNF aqui -->`. Verificar: V4 vazio;
  `grep -cE '^### RNF-' docs/requirements/requirements.md` imprime `28` (legal 2, segurança 4,
  confiabilidade 4, desempenho 5, manutenibilidade 3, portabilidade 3, observabilidade 2,
  usabilidade 5). Requisito a mais é permitido se tiver id novo na faixa do grupo; nesse caso, somar
  o id ao "Registro de ids" deste plano antes de seguir.

### Tarefa 10: registro de pendências

**Papel:** construtor

**Arquivos:** criar `docs/architecture/pending-decisions.md`.

**Interfaces:** consome DEC e D do registro e os ADRs; produz os `PF-01` a `PF-04`.

- [ ] **Passo 1:** escrever o arquivo: frase "Nada aqui se decide no código. Quem decidir registra a
  decisão (ADR, quando for de arquitetura) e remove a linha."; tabela "Em aberto" (`ID | Decisão |
  Impacto | Fica bloqueante em`) com `| D-01 |` a `| D-07 |` e estes limites: D-01 antes da primeira
  publicação; D-02 na primeira tarefa do `srs`; D-03 no primeiro agregado persistido; D-04 na
  primeira escrita do caderno (ADR 0013); D-05 antes de qualquer extra pago (F4); D-06 antes da
  primeira publicação; D-07 antes de somar idioma além da F2 ou de tratar escrita da direita para a
  esquerda. Título "Achadas ao escrever" com `PF-01` os comandos do `CLAUDE.md` usam `--manifest-path
  src-tauri/Cargo.toml` e viram `--workspace` (bloqueante no scaffold); `PF-02` o repositório não tem
  commits, então a regra de branch `feat/<slug>` só vale depois do primeiro (bloqueante no primeiro
  commit, do dono); `PF-03` o dono confirmar o ADR 0008 (bloqueante antes de aceitar o 0008); `PF-04`
  política de nova tentativa para saída inválida do motor (bloqueante na change do motor). Tabela
  "Decididas" (`ID | Decisão | Registro`) com DEC-01 a DEC-07 e os ADRs Accepted, com link.
- [ ] **Passo 2:** verificar: `grep -cE '^\| D-' docs/architecture/pending-decisions.md` imprime 7;
  V3 em `docs/architecture` sai vazio; V1 `[]`; V2 vazio.

### Checkpoint do bloco 2

- [ ] Revisão do Opus: ler `requirements.md` e `pending-decisions.md` contra a spec e o design de
  produto. Pontos: cada RF veio do design (origem correta) ou está marcado como proposta; critérios
  observáveis; contagens batem; RNF não medido não vira promessa; D e DEC consistentes entre os dois
  arquivos. Aplicar os achados e corrigir os números esperados deste plano se a contagem real for
  diferente do que a revisão aprovar.
- [ ] Rodar V1, V2, V4, V6 (agora os ids dos ADRs existem), V7. Oferecer o commit
  `docs(requirements): add the requirements baseline and pending decisions`. Não commitar.
- [ ] Encerrar a sessão; o bloco 3 começa em sessão nova.

---

## Bloco 3: arquitetura, módulos, CLAUDE.md e renome

### Tarefa 11: visão geral e mapa de contextos

**Papel:** construtor

**Arquivos:** criar `docs/architecture/overview.md`, `docs/architecture/context-map.md`.

**Ler antes:** spec seção 6 inteira; ADRs 0001, 0004, 0009.

**Interfaces:** produz os nomes de módulo e de caso de uso que a Tarefa 12 e 13 referenciam.

- [ ] **Passo 1:** `overview.md`: workspace (a árvore da spec 6.1), tabela de módulos (6.2), as
  regras R1 a R8 com a coluna "estado" sempre "a fiscalizar no scaffold" (R7: "revisão"), a tabela "o
  que fica de fora de propósito" (6.4), a seção de internacionalização resumida com link para o ADR
  0015, e um diagrama Mermaid `flowchart LR` das dependências da tabela 6.2 (`src-tauri` apontando
  para todos; `lesson` para `notebook`, `teacher`, `engine`, `srs`, `voice`; `teacher` para `engine` e
  `notebook`; `notebook` para `srs`; todos para `shared`; `remote` para `lesson`, `teacher`,
  `notebook`).
- [ ] **Passo 2:** `context-map.md`: para cada relação de dependência, uma linha `quem | usa | para
  quê | contrato`; mais um `sequenceDiagram` de uma lição: aluno responde exercício fechado, `lesson`
  corrige local e salva; aluno responde aberto, `lesson` enfileira, segue; `engine` corrige em
  segundo plano; `lesson` salva a correção e, no fim, `notebook` mescla as sugestões e `srs`
  reagenda. Citar RN-05, RN-06 e RN-03 nas setas.
- [ ] **Passo 3:** verificar: V3 em `docs/architecture` vazio; V1 `[]`; V2 vazio; V7 vazio;
  `grep -c 'mermaid' docs/architecture/overview.md docs/architecture/context-map.md` imprime 1 e 1.

### Tarefa 12: documentos dos módulos base

**Papel:** construtor

**Arquivos:** criar `docs/architecture/modules/shared.md`, `srs.md`, `notebook.md`, `engine.md`.

**Ler antes:** `overview.md` e `context-map.md` (Tarefa 11); ADRs 0004 a 0007, 0010, 0013; os RF e RNF
dos módulos.

**Interfaces:** modelo de todo documento de módulo, com estas seções nesta ordem: Responsabilidade;
Dados e arquivos de que é dono; Superfície pública; Depende de e é usado por; Requisitos e regras que
carrega (ids de RF, RNF, RN); Erros e o que o aluno vê; Testes que o guardam; ADRs relacionados; Status
(existe, planejado, fase). Nomes de tipos e casos de uso são identificadores de código, em inglês, e
levam o aviso "nome planejado, pode mudar no scaffold".

- [ ] **Passo 1:** `shared`: porta `Clock` (`now`), conversão para o dia local do aluno, tipos de id
  (formato pendente, D-03), código de erro base, tipo de idioma. Sem dependências. Status: planejado, F1.
- [ ] **Passo 2:** `srs`: funções puras de agendamento (próxima revisão a partir do estado, da nota e
  de "hoje") e de seleção das palavras vencidas; algoritmo pendente (D-02); sem I/O (R4). RF-40, 41,
  42, 43; ADR 0007.
- [ ] **Passo 3:** `notebook`: casos de uso `LoadNotebook`, `MergeSuggestions`, `MarkUnknownWord`,
  `RecordLevel`, `ListDueWords`, `MigrateNotebook`; porta `NotebookStore` (adaptador de arquivo);
  erros `NotebookInvalid` e `NotebookVersionUnsupported` e o texto que o aluno vê; RF-10 a 17;
  ADR 0006 e 0013.
- [ ] **Passo 4:** `engine`: porta `Engine` com `run_once` e `open_session`, tipo `EngineError` com as
  cinco variantes, esquema de pedido e resposta, adaptadores `ClaudeCodeEngine` (F1) e `CodexEngine`
  (F2) construídos só no `src-tauri`; RF-45 a 50; ADR 0003, 0004, 0005, 0008; a regra R5.
- [ ] **Passo 5:** verificar: `ls docs/architecture/modules` lista 4; V6 vazio; V3 em
  `docs/architecture` vazio; V1 `[]`; V7 vazio; cada arquivo tem as 9 seções:
  `for f in docs/architecture/modules/*.md; do grep -c '^## ' $f; done` imprime 9 quatro vezes.

### Tarefa 13: documentos dos módulos de produto

**Papel:** construtor

**Arquivos:** criar `docs/architecture/modules/teacher.md`, `lesson.md`, `voice.md`, `remote.md`.

**Ler antes:** o mesmo modelo da Tarefa 12; ADRs 0008, 0009, 0011, 0012.

- [ ] **Passo 1:** `teacher`: casos de uso `RunBuilderInterview`, `SaveTeacher`, `LoadTeacher`,
  `ListTeachers`, `ImportTeacher` (F2); porta `TeacherStore`; ao fim da entrevista chama `RecordLevel`
  do `notebook` (chamada C6); RF-01 a 07.
- [ ] **Passo 2:** `lesson`: casos de uso `GenerateLesson`, `SubmitAnswer`, `ResumeLesson`,
  `FinishLesson`, `StartConversation`, `SendConversationTurn`, `EndConversation`; porta `LessonStore`;
  fila de correção em segundo plano; RF-20 a 33; ADR 0005, 0008, 0010; erros e texto do aluno para
  motor ausente, sem login, cota estourada e saída inválida.
- [ ] **Passo 3:** `voice` (F1b): portas `Speaker` e `Recognizer`; RF-55 a 58; ADR 0011; status
  "só documentado até a F1b"; nota sobre a exceção da R5.
- [ ] **Passo 4:** `remote` (F3): casos de uso `PairPhone`, `AuthorizeRequest`, `ServeInterface`;
  RF-60 a 63; ADR 0012 (Proposed); status "só documentado até a F3".
- [ ] **Passo 5:** verificar: `ls docs/architecture/modules` lista 8; V6 vazio; V3 vazio; V1 `[]`; V2
  vazio; V7 vazio; as 9 seções em cada arquivo.

### Tarefa 14: `CLAUDE.md` e configuração do OpenSpec

**Papel:** construtor

**Arquivos:** modificar `CLAUDE.md`, `openspec/config.yaml`.

**Ler antes:** o `CLAUDE.md` inteiro; spec seções 3, 5 (C8), 7 (itens 5 e 7), 9.

**Interfaces:** o `CLAUDE.md` continua em inglês (arquivo de configuração para a IA); as invariantes
mantêm a numeração (ADRs citam as de número 1, 2, 3, 4, 5, 7, 8, 9, 10, 15).

- [ ] **Passo 1:** na seção "Language and conventions", trocar o primeiro marcador por: "Code,
  identifiers, comments, commit messages, PR text and OpenSpec artifacts are in English.
  Documentation under `docs/` (requirements, ADRs, architecture, module docs) is in Brazilian
  Portuguese. File names and ids (`RF-01`, `ADR 0004`) stay in English. Conversation with the owner
  stays in Brazilian Portuguese." Remover a nota "Translation in progress" inteira.
- [ ] **Passo 2:** na invariante 6, trocar por: "UI strings go through the translation layer
  (`src/locales/<tag>.json`). The interface language comes from the operating system, with English as
  fallback; the core returns error codes, never sentences. No hardcoded text in components (ADR 0015)."
- [ ] **Passo 3:** na tabela da seção "Where the details are", somar as linhas: "understand a
  requirement or business rule | `docs/requirements/requirements.md`"; "understand or change an
  architecture decision | `docs/adr/README.md` (index and decision protocol)"; "work inside a module |
  `docs/architecture/modules/<module>.md` and `docs/architecture/overview.md`"; "see what is still
  undecided | `docs/architecture/pending-decisions.md`". Na tabela "Stack", trocar a linha "Core" por
  "Rust workspace, one crate per module (`docs/architecture/overview.md`): AI engine port, notebook,
  spaced repetition, closed-exercise grading". Somar a seção "Decisions" com o protocolo de quatro
  regras do README dos ADRs (Tarefa 5), em inglês e em cinco linhas. Não mexer na seção "Commands"
  (PF-01 cuida dela no scaffold).
- [ ] **Passo 4:** em `openspec/config.yaml`: na lista `design`, somar a linha "Decisão significativa
  de arquitetura vira ADR em docs/adr/ com status; decisão local pequena fica na tabela de decisões
  e diz por que não virou ADR."; na lista `specs`, somar "Cite os ids de requisito (RF, RNF, RN) de
  docs/requirements/requirements.md que a change implementa." Não alterar a regra de idioma do
  `proposal`.
- [ ] **Passo 5:** verificar. `grep -c 'Translation in progress' CLAUDE.md` imprime 0; `grep -c
  'docs/adr/README.md' CLAUDE.md` imprime ao menos 1; o número de invariantes não muda: rodar
  `sed -n '/^## Invariants/,/^## Where the details/p' CLAUDE.md | grep -c '^[0-9]*\. '` antes de editar
  e depois, e os dois números têm de ser iguais (15). Em `openspec/config.yaml`, abrir o arquivo e
  conferir que as duas linhas novas usam a mesma indentação das vizinhas (`    - ` com 4 espaços).

### Tarefa 15: renome para Dictare

**Papel:** construtor

**Arquivos:** modificar `CLAUDE.md`, `README.md`, `README.pt-BR.md`, `README.es.md`,
`README.zh-CN.md`, `openspec/config.yaml`, `docs/conventions/ux-heuristicas.md`,
`.claude/agents/architect-reviewer.md`, `code-quality-reviewer.md`, `security-auditor.md`,
`tdd-test-writer.md`, `ux-accessibility-reviewer.md`, `.claude/skills/esteira/SKILL.md`,
`docs/superpowers/specs/2026-12-04-professor-de-idiomas-design.md`.

**Ler antes:** spec seção 8.

- [ ] **Passo 1:** listar as ocorrências: `grep -rIn -E 'APP_NAME|Professor de Idiomas|professor-de-idiomas'
  --exclude-dir=.git --exclude-dir=.superpowers --exclude-dir=impeccable .`. Só nomes mudam; nenhum
  arquivo é traduzido.
- [ ] **Passo 2:** `CLAUDE.md`: título vira `# Dictare: guide for AI agents`; a nota inicial vira
  "`{{APP_LOGO}}` is a placeholder: the owner has not picked the logo yet. Never invent it; keep the
  placeholder until he does. The app is named Dictare." Substituir as demais ocorrências de
  `{{APP_NAME}}` por Dictare. Manter `{{APP_LOGO}}`.
- [ ] **Passo 3:** os quatro READMEs recebem a mesma troca na mesma passada (regra do repositório).
  Nos demais arquivos, trocar "Professor de Idiomas (nome provisório)" e variações por Dictare, mantendo o
  idioma de cada arquivo. No design de produto de 04/12: trocar só o título e somar, logo abaixo do
  cabeçalho, o aviso em português "Aviso (22/12/2026): o app se chama Dictare. A organização e os
  requisitos estão em `2026-12-22-dictare-architecture-and-requirements-design.md`." Não renomear
  arquivos nem pastas.
- [ ] **Passo 4:** verificar com o mesmo `grep` do Passo 1. Esperado: restam apenas (a) o nome do
  arquivo `2026-12-04-professor-de-idiomas-design.md` em links e no aviso, (b) o nome da pasta ou do
  repositório quando um README o cita como endereço de clone, (c) `{{APP_LOGO}}`. Qualquer outra
  ocorrência é falha. Conferir que as pastas proibidas não foram tocadas:
  `grep -rIl 'Dictare' .superpowers .claude/skills/impeccable ; true` sai vazio. V2 sai vazio.

### Checkpoint do bloco 3 e fechamento

- [ ] Revisão final do Opus sobre todo o conjunto, com esta lista de cobertura da spec: seção 1 e 2
  (objetivos) viram requisitos e módulos; seção 4 e 6.1 a 6.3 viram ADR 0001 e `overview.md`; 6.4
  vira a tabela "o que fica de fora"; 6.5 vira ADR 0015, RF-65, 66 e RNF-73, 74; seção 7 itens 1 a 8
  são as Tarefas 5 a 15; seção 8 é a Tarefa 15; seção 9 fica documentada em PF-01 e no ADR 0001;
  seção 11 é `pending-decisions.md`. Verificar também que nenhuma regra aparece como já fiscalizada.
- [ ] Rodar V1 a V7 e registrar a saída de cada um para o dono.
- [ ] Resumo para o dono (Modo Professor): o que ele ganhou, o que cada pasta guarda, as pendências que
  dependem dele (D-01, D-05, D-06, D-07, PF-03) e o ponto de retomada: o protótipo do Descobrir.
  Oferecer a mensagem de commit `docs: add architecture, ADRs, requirements and the Dictare rename`.
  Não commitar.
