# Design: base de arquitetura e requisitos do Dictare

- **Data:** 22/12/2026
- **Dono do produto:** Gabriel Trindade
- **Status:** rascunho para aprovação
- **Relacionado:** design do produto `2026-12-04-professor-de-idiomas-design.md` (o que o produto é).
  Este documento trata de como o Dictare é organizado, especificado e decidido antes da primeira
  linha de código.

---

## 1. Intenção e porquê

O dono batizou o app de **Dictare** (latim, "ditar, dizer com frequência") e quer lançá-lo como um
projeto open source profissional: módulos com fronteiras claras, requisitos versionados, decisões de
arquitetura escritas com suas alternativas e decisões de negócio explícitas, em vez de espalhadas
numa narrativa de design.

A arquitetura é própria do Dictare: um monólito modular com módulos hexagonais, requisitos como
fonte única de verdade (RF, RNF, RN), ADRs para as decisões de arquitetura e um registro de decisões
em aberto com a coluna "fica bloqueante em". Tudo pensado para um app de desktop local, com núcleo
em Rust.

Por que agora: o repositório não tem código nem commits. Decisão tomada antes do scaffold é barata;
a mesma decisão depois que o formato do caderno saiu é uma migração.

## 2. Objetivos, não-objetivos e anti-objetivos

**Objetivos**
- Um documento de requisitos que um desconhecido consiga testar, com fases (F1 a F4) e prioridades.
- Um ADR por decisão significativa de arquitetura, com status, alternativas e consequências.
- Um documento por módulo, para achar o dono, os dados, a superfície pública e as regras de cada um.
- Decisões de negócio e de produto numeradas (`DEC-nn`) e as abertas registradas (`D-nn`).
- Uma arquitetura cujas fronteiras o build consegue fiscalizar (a fiscalização nasce com o scaffold).
- Internacionalização da interface desde o início, com um mecanismo simples para somar idiomas.
- O nome Dictare aplicado onde hoje aparece o nome provisório ou `{{APP_NAME}}`.

**Não-objetivos (nesta rodada)**
- Nada de Rust, de workspace Cargo ou de scaffold. As regras de arquitetura executáveis são as
  primeiras tarefas da change de scaffold (seção 9).
- Nenhum comportamento novo de produto. Os requisitos descrevem o que o design de 04/12 e o estudo de
  voz já decidiram; o que for novo aparece marcado como proposta.
- Nenhum desenho de tela. O protótipo do Descobrir volta depois deste trabalho.
- Nenhum renome da pasta, do repositório no GitHub nem do logotipo.
- Nenhuma tradução em massa de arquivos existentes (ver chamada C8).

**Anti-objetivos (fracasso mesmo que os documentos existam)**
- Documento que afirma uma regra fiscalizada quando nada a fiscaliza. Cada regra diz se já é
  fiscalizada.
- Cerimônia que o Dictare não precisa (multiusuário, login, sessões, banco de dados em servidor).
- Decisão registrada como aprovada quando só foi proposta.

## 3. Restrições

- **Idioma:** código, identificadores, comentários, mensagens de commit, texto de PR e artefatos do
  OpenSpec ficam em inglês. A documentação de arquitetura (visão geral, módulos, ADRs, mapa de
  contextos, pendências), os requisitos e os specs deste fluxo ficam em português do Brasil. Nomes de
  arquivo e IDs (`RF-01`, `ADR 0004`) ficam em inglês e não mudam de idioma. Os quatro READMEs
  continuam como estão (en, pt-BR, es, zh-CN).
- As invariantes do `CLAUDE.md` estão em vigor e todo ADR precisa concordar com elas.
- Um autor só, aprendendo Rust: a estrutura tem que caber na cabeça de uma pessoa.
- Open source desde o primeiro dia; nenhum servidor do autor (invariante 2).

## 4. Abordagens consideradas

| | A. Um crate | B. Workspace, um crate por módulo | C. Workspace, um crate por módulo e camada |
|---|---|---|---|
| Forma | `src-tauri` com pastas por módulo | `crates/<módulo>`, camadas como módulos Rust dentro | `<módulo>-domain`, `-app`, `-adapters`, uns 20 crates |
| Dependência errada é barrada por | um teste que lê os `use` | o Cargo entre módulos; um teste dentro do módulo | o Cargo em tudo |
| Custo | o menor, regra só no teste | moderado | cerimônia alta para quem programa e aprende sozinho |

**Escolhida: B** (decisão do dono, 22/12/2026). Os itens públicos de um crate são o contrato do
módulo: ele só é usado por eles, e o Cargo recusa dependência não declarada e qualquer ciclo. A pureza das camadas dentro de um crate (domínio sem I/O) é conferida por testes com fixture
de prova. Padrões nomeados para estudo: Hexagonal / Ports and Adapters (Cockburn, 2005), Bounded
Context (Evans, 2003) e Architecture Decision Records (Nygard, 2011).

## 5. Decisões

**Decisões do dono (nesta conversa)**
1. O nome é Dictare.
2. Esta rodada entrega só documentos; as regras executáveis chegam com o scaffold.
3. Estrutura B.
4. Documentação formal desde o início: requisitos, ADRs, documento por módulo e registro de
   pendências.
5. Documentação de arquitetura e ADRs em português; tudo que é código em inglês.
6. A interface terá vários idiomas (português, inglês, espanhol, francês, alemão e outros), com
   mecanismo fácil de ampliar.
7. O renome troca só nomes; não traduz arquivos existentes.

**Chamadas minhas, marcadas para revisão**
- C1. Os requisitos, o mapa de contextos, os documentos de módulo e as pendências também ficam em
  português, para o conjunto ser coerente e as referências cruzadas não misturarem idiomas.
  Nomes de arquivo ficam em inglês.
- C2. ADRs que nascem das invariantes do `CLAUDE.md` entram como *Accepted*. O ADR que depende do
  item 6.8 do design de produto ("decisões tomadas pelo Claude, para o Gabriel revisar") só entra
  como *Accepted* se o dono confirmar na revisão deste documento; senão fica *Proposed*.
- C3. O design de produto mantém o nome do arquivo e ganha um aviso curto no topo apontando para
  este trabalho e para o novo nome; não é reescrito.
- C4. A prioridade dos requisitos tem três níveis (Essencial, Importante, Desejável) mais uma
  etiqueta de fase (F1, F1b, F1c, F2, F3, F4).
- C5. "Hoje" nas datas de revisão da repetição espaçada segue o dia local do aluno, com instantes
  gravados em UTC, por um relógio injetado (testável, sem depender do relógio do sistema).
- C6. O `teacher` depende do `notebook` (grava o nível medido). O `lesson` é dono de todo tipo de
  lição, inclusive a sessão de conversa, então a lista continua com oito módulos. O processo longo
  da conversa mora num adaptador do `engine`, acessado pelo modo de sessão da porta.
- C7. A regra R5 permite criar processo nos adaptadores do `engine` e do `voice`, porque o
  reconhecimento local pode rodar fora do processo; o estudo da F1b decide, e a regra aperta de novo
  se não for preciso.
- C8. O renome só troca nomes. A regra do `CLAUDE.md` "traduza o arquivo para inglês quando mexer
  nele" passa a valer só para arquivos de código e configuração; a documentação em `docs/` pode ficar
  em português, conforme a decisão 5. O `CLAUDE.md` é ajustado nesse ponto (seção 7).
- C9. Os ADRs 0009 e 0010 seguem as invariantes 5 e 8 do `CLAUDE.md`, então são *Accepted*; só o
  0008 espera a confirmação do dono (C2).
- C10. Idioma inicial da interface: o do sistema operacional, com inglês como reserva. Isso
  resolve o conflito entre a invariante 6 (inglês por padrão) e o design de 04/12 (português
  primeiro): quem usa o sistema em português já abre em português.

## 6. Arquitetura-alvo

### 6.1 Workspace

```text
Cargo.toml                raiz do workspace
src-tauri/                app: raiz de composição, comandos do Tauri (adaptador de entrada), única dependência do Tauri
crates/
  shared/                 ids, porta do relógio, erros, tipos de idioma; puro, não depende de módulo
  srs/                    repetição espaçada, funções puras (algoritmo pendente, D-02)
  notebook/               caderno do aluno: erros, vocabulário, nível por pilar
  teacher/                construtor de professores e arquivo do professor
  lesson/                 lotes de lição, exercícios, correção local, fila de correção de respostas abertas, conversa
  engine/                 porta do motor de IA, validação do esquema de saída, adaptador do Claude Code
  voice/                  F1b: portas de síntese e reconhecimento de fala (só documentado até a F1b)
  remote/                 F3: pareamento, autenticação, HTTP e WebSocket (só documentado até a F3)
src/                      interface React; chega ao núcleo só pela camada adaptadora
  locales/                catálogos de texto, um arquivo por idioma
```

Dentro de cada crate de módulo: `domain/`, `application/` (casos de uso e `ports/`) e `adapters/`
(armazenamento em arquivo, processo, rede). O `lib.rs` reexporta só a superfície pública.

### 6.2 Módulos e quem fala com quem

| Módulo | É dono de | Usa |
|---|---|---|
| `shared` | ids, relógio, erros base | nada |
| `srs` | agendamento das revisões | `shared` |
| `notebook` | arquivos do caderno, mescla das sugestões da IA, validação ao carregar | `srs`, `shared` |
| `engine` | a porta do motor com dois modos de chamada (avulsa e sessão longa para a conversa falada), esquemas de pedido e resposta, taxonomia de erro (CLI ausente, sem login, cota, demora, saída inválida) | `shared` |
| `teacher` | entrevista do construtor, arquivo do professor; ao fim da entrevista grava o nível medido no caderno pela superfície pública do `notebook` | `engine`, `notebook`, `shared` |
| `lesson` | lição em lote, tipos de exercício, correção de exercício fechado, salvamento a cada resposta, correção em segundo plano, palavras que o aluno marca na leitura e a sessão de conversa (escrita ou falada) com a correção em lote depois | `notebook`, `teacher`, `engine`, `srs`, `voice`, `shared` |
| `voice` | portas de fala | `shared` |
| `remote` | pareamento e exposição na rede | `lesson`, `teacher`, `notebook`, `shared` |
| `src-tauri` | composição e comandos do Tauri | todos os módulos |

A superfície pública do `engine` é a porta e seus tipos. Os adaptadores concretos (Claude Code agora,
Codex depois) só são construídos no `src-tauri`; os outros módulos nunca os importam.

### 6.3 Regras que o scaffold precisa fiscalizar

Cada regra ganha uma fixture de violação proposital que faz a checagem falhar, provando que a regra
realmente pega o erro. Regra sem prova quebra o build.

| # | Regra | Mecanismo |
|---|---|---|
| R1 | Um módulo depende só da superfície pública de outro; sem ciclo | Cargo, mais uma varredura de `use` para vazamento de `pub(crate)` |
| R2 | `domain` e `application` não usam Tauri, HTTP, processo nem I/O de arquivo | teste sobre os caminhos de `use` |
| R3 | `domain` não usa `application` nem `adapters`; `application` não usa `adapters` | teste sobre os caminhos de `use` |
| R4 | `shared` e `srs` não dependem de módulo nem de crate de I/O | lista permitida a partir do `cargo metadata` |
| R5 | Só o `src-tauri` depende do `tauri`; só adaptadores do `engine` e do `voice` criam processos (o `voice` só se o reconhecimento local rodar fora do processo, decidido no estudo da F1b); só o `remote` abre sockets | lista permitida a partir do `cargo metadata` (invariantes 1 e 9) |
| R6 | Nenhum código lê os arquivos de credencial ou token do CLI de IA | teste de caminho proibido (invariante 1) |
| R7 | Adaptadores de entrada (comandos do Tauri, futuras rotas HTTP) não guardam regra de negócio | checklist de revisão, não automatizável |
| R8 | Regra nova entra na lista e ganha fixture de violação na mesma change | teste de prova |

A R7 é a exceção honesta: é regra de revisão, e os documentos dizem isso.

### 6.4 O que fica de fora de propósito

| Não existe | Por quê | O que cobre a necessidade |
|---|---|---|
| Banco de dados em servidor, migrations SQL | Dados são do aluno e ficam em arquivos legíveis na máquina dele | Salvamento a cada resposta e escrita atômica de arquivo (ADR 0010); formato em aberto (D-04) |
| Multiusuário, login, sessão | O app é de uma pessoa só, no computador dela | Só na F3: pareamento e autenticação do celular (ADR 0012) |
| Ids globais de banco | Nada é compartilhado entre máquinas | Esquema de ids local, pendente (D-03) |
| Calendário de negócio | O único "hoje" que importa é o do aluno | Relógio injetado e dia local do aluno (C5) |
| Fila e worker separado | Uma lição cabe num processo só | Correção em segundo plano dentro do `lesson` |

### 6.5 Internacionalização da interface

Há duas coisas diferentes, e só uma custa trabalho por idioma:

- **Idioma da interface** (botões, mensagens, ajuda): vem de catálogos de texto. É o que se amplia.
- **Idioma que o aluno estuda e idioma em que o professor explica:** vêm da IA e do arquivo do
  professor. Somar um idioma de interface não muda nada aqui.

Mecanismo proposto, decidido no ADR 0015 (*Proposed*, a biblioteca fecha no scaffold):

- um arquivo por idioma em `src/locales/<tag>.json` (por exemplo `pt-BR.json`), com chaves estáveis
  e nomeadas pelo significado, nunca pelo texto em inglês;
- plurais e variações por formato de mensagem ICU; datas e números pela API `Intl` do navegador;
- o idioma inicial vem do sistema operacional, com inglês de reserva (C10), e o aluno troca nas
  configurações;
- o núcleo Rust nunca devolve frase pronta: devolve código de erro e parâmetros, e a interface
  traduz (assim o mesmo núcleo atende a F3 no celular);
- chave que falta num idioma cai para o inglês; um teste confere a paridade de chaves entre os
  catálogos e avisa;
- tradução feita com IA entra marcada como rascunho até um falante nativo revisar, o que também
  abre espaço para contribuição da comunidade.

Idiomas, como decisão de negócio (`DEC-06`): inglês e português do Brasil na F1; espanhol, francês e
alemão na F2; chinês simplificado (já presente nos READMEs) é candidato. Idiomas escritos da direita
para a esquerda (árabe, hebraico) exigem layout espelhado e ficam fora até haver decisão própria.

## 7. Entregáveis

Tudo em `docs/`, em português do Brasil (decisão 5), com uma linha de ponteiro no `CLAUDE.md`.

1. `requirements/requirements.md`, versionado, com tabela de histórico.
   - Seções: introdução, visão geral e atores (aluno, dono, motor de IA como ator externo, celular
     na F3), convenções, regras de negócio `RN-nn`, requisitos funcionais `RF-nn` agrupados por
     módulo, requisitos não funcionais `RNF-nn` agrupados (termos legais e de plataforma,
     segurança e privacidade, confiabilidade, desempenho e custo de cota, manutenibilidade,
     portabilidade, observabilidade, usabilidade, acessibilidade e internacionalização) e decisões.
   - Cada requisito: id, ator, fase, prioridade, origem (Design, Estudo de voz, Novo) e critérios de
     aceitação em Dado / Quando / Então.
   - A seção "Decisões tomadas" lista as `DEC-nn` (negócio e produto); "Decisões em aberto" lista as
     `D-nn`.
2. `adr/`: `README.md` (índice, significado dos status, modelo, regra de que escolha pequena e
   reversível não ganha ADR) e estes ADRs:

   | ADR | Decisão | Status |
   |---|---|---|
   | 0001 | Workspace modular, módulos hexagonais, fronteiras fiscalizadas pelo build | Accepted |
   | 0002 | Local primeiro: dados e processamento do aluno ficam na máquina dele | Accepted |
   | 0003 | Conduzir o CLI oficial de IA; nunca ler, copiar nem guardar as credenciais dele | Accepted |
   | 0004 | O motor de IA fica atrás de uma porta; Claude Code primeiro, Codex depois | Accepted |
   | 0005 | Toda saída do motor é validada contra um esquema antes do uso | Accepted |
   | 0006 | O app é dono do caderno; a IA propõe sugestões estruturadas | Accepted |
   | 0007 | A repetição espaçada é calculada pelo app (o algoritmo fica em D-02) | Accepted |
   | 0008 | Chamadas sem sessão nas lições; um processo longo só na conversa falada | Accepted se o dono confirmar (C2), senão Proposed |
   | 0009 | A interface chega ao núcleo só por uma camada adaptadora (IPC do Tauri agora, HTTP depois) | Accepted (invariante 5) |
   | 0010 | A lição é salva a cada resposta (invariante 8); escrita atômica de arquivo é consequência proposta | Accepted (a consequência vem marcada como Proposed dentro do ADR) |
   | 0011 | Voz local e sempre pulável; sem reconhecimento de fala na nuvem | Accepted |
   | 0012 | Exposição na rede só com pareamento e autenticação (F3) | Proposed |
   | 0013 | Formato de armazenamento do arquivo do professor e do caderno | Proposed |
   | 0014 | Licença do projeto | Proposed (AGPL-3.0) |
   | 0015 | Internacionalização da interface: catálogos, chaves estáveis, o núcleo devolve códigos | Proposed |

3. `architecture/`: `overview.md` (a seção 6 expandida, com um diagrama de contexto), `context-map.md`
   (quem chama quem e por quê), `modules/<módulo>.md` para os oito módulos e
   `pending-decisions.md`.
4. Modelo do documento de módulo: responsabilidade; dados e arquivos de que é dono; superfície
   pública (casos de uso); depende de e é usado por; regras e requisitos que carrega (ids de RF, RNF
   e RN); erros e o que o aluno vê; testes que o guardam; ADRs relacionados; status (o que existe, o
   que está planejado, fase).
5. Protocolo de decisão, escrito uma vez em `docs/adr/README.md` e apontado do `CLAUDE.md` e da
   regra `design` do `openspec/config.yaml`: decisão significativa vira ADR; decisão de negócio ou
   de produto vira `DEC`; a que ainda não foi tomada vira `D` ou `PF`, com impacto e "fica
   bloqueante em"; ninguém, pessoa ou IA, decide pendência no código.
6. Semente das decisões de negócio (o builder confere e completa a partir do design de 04/12):
   - `DEC-01` o nome é Dictare;
   - `DEC-02` open source e gratuito (dono, 22/12/2026); monetização futura segue em D-05;
   - `DEC-03` o aluno traz a própria assinatura de IA; custo de inferência do autor é zero;
   - `DEC-04` motor: Claude Code primeiro (plano Pro ou Max), Codex depois;
   - `DEC-05` promessa de voz: prática de conversa, sem nota de pronúncia;
   - `DEC-06` idiomas da interface por fase (seção 6.5);
   - `DEC-07` o primeiro usuário é o próprio dono; público seguinte são devs que já pagam IA.
7. Ajuste do `CLAUDE.md`: a seção "Language and conventions" passa a dizer que a documentação em
   `docs/` fica em português do Brasil, o código e os artefatos do OpenSpec em inglês, e que a nota
   "translation in progress" sai (decisão 5 e chamada C8).
8. Passada de renome (seção 8).

### Formatos

Quem constrói trabalha por estes formatos.

- **Arquivo de ADR** `NNNN-titulo.md`: `# NNNN: Título`, depois `Status` (Proposed, Accepted,
  Superseded por NNNN), `Data` (ISO 8601), `Requisitos e decisões relacionados` (ids de RF, RNF,
  DEC, D) e as seções Contexto, Decisão, Alternativas consideradas e Consequências.
- **Ids:** `RF-nn`, `RNF-nn`, `RN-nn`, `DEC-nn`, `D-nn`, `PF-nn` (achado ao escrever), numerados por
  tipo e nunca reutilizados.
- **Bloco de requisito:** linha de tabela ou título com id, título, ator, fase, prioridade, origem
  e descrição, seguido dos critérios de aceitação em Dado / Quando / Então.
- **`pending-decisions.md`:** uma tabela com as colunas ID, Decisão, Impacto, Fica bloqueante em (o
  último momento responsável); uma segunda tabela "Decididas" com ID, Decisão e Registro (link para
  o ADR ou DEC). Os ids `D` e `PF` dividem o mesmo arquivo; as linhas `PF` ficam sob o título
  "Achadas ao escrever".
- **Tabela de histórico dos requisitos:** versão, data, o que mudou e onde foi decidido.

## 8. Escopo do renome

Trocar `{{APP_NAME}}` e o nome provisório "Professor de Idiomas" por Dictare em: `CLAUDE.md`, nos
quatro READMEs, em `openspec/config.yaml`, em `docs/conventions/ux-heuristicas.md`, nos arquivos de
`.claude/agents/` e na skill `esteira`, além do título e do aviso do design de produto. Manter
`{{APP_LOGO}}` como placeholder. Não mexer em `.superpowers/` (mockups ignorados pelo Git). O renome
da pasta e do repositório no GitHub é do dono, quando ele decidir. Os quatro READMEs mudam juntos
(regra do repositório). Só nomes mudam: nenhum arquivo é traduzido (decisão 7).

## 9. Passagem de bastão para o scaffold

A change de scaffold abre com estas tarefas, testes primeiro:
- criar o workspace e os crates (`voice` e `remote` só como crates vazios se o build exigir; senão
  ficam documentados e ausentes);
- implementar R1 a R6 e R8 com suas fixtures de violação;
- montar a base de internacionalização do ADR 0015 (catálogos `en` e `pt-BR`, teste de paridade);
- atualizar os comandos do `CLAUDE.md`: com workspace, usar `cargo test --workspace` e
  `cargo clippy --workspace` no lugar de `--manifest-path src-tauri/Cargo.toml`.

## 10. Deixado para quem for construir

- O texto exato e a numeração de cada RF, RNF e RN, dentro da estrutura da seção 7.
- Se o `overview.md` leva um diagrama renderizado (Mermaid basta).
- Quais requisitos ficam em Essencial e quais em Importante dentro da F1, propondo e marcando.
- O detalhe de cada documento de módulo, dentro do modelo.
- A lista completa de `DEC-nn` a partir da semente da seção 7.

## 11. Em aberto, para o dono (registrados como pendências; nenhuma bloqueia este trabalho)

- **D-01:** licença. A AGPL-3.0 é a proposta; confirmar antes da primeira publicação.
- **D-02:** algoritmo de repetição espaçada (SM-2, FSRS ou outro). Bloqueante na primeira tarefa do
  `srs`.
- **D-03:** esquema de ids de exercícios, entradas do caderno e professores. Bloqueante no primeiro
  agregado persistido.
- **D-04:** formato de armazenamento (legível e editável está decidido; o formato concreto e a
  existência de um índice não). Bloqueante na primeira escrita do caderno. Carregado pelo ADR 0013.
- **D-05:** monetização. O dono disse "totalmente free" em 22/12/2026; falta confirmar se pacotes de
  tema, sincronização e vozes premium saem de vez ou ficam como extras opcionais no futuro. A seção
  8 do design de produto fica como contexto até ele decidir.
- **D-06:** checagem de colisão do nome Dictare (produtos e marcas existentes, nomes de crate e de
  pacote) antes da primeira publicação.
- **D-07:** conjunto final de idiomas da interface depois da F2 e política para idiomas
  escritos da direita para a esquerda (seção 6.5).
