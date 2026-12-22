# Design: Professor de Idiomas (nome provisório)

- **Data:** 04/12/2026
- **Autor do produto:** Gabriel Trindade
- **Status:** rascunho para aprovação
- **Onde mora:** repositório `professor-de-idiomas` (nome provisório). Foi escrito antes da esteira existir; as próximas mudanças passam pela esteira do `CLAUDE.md` (OpenSpec).

---

## 1. Intenção e porquê

Um app de desktop open source que transforma a assinatura de IA que a pessoa **já paga** (Claude Pro/Max via Claude Code; Codex/ChatGPT depois) num **professor particular de idiomas**. O coração do produto é um **construtor de professores**: uma entrevista, no estilo do agente "Dr. Eggbot" do OpenBot, que monta um professor sob medida para cada pessoa.

Por quê:

- **Uso pessoal primeiro.** Gabriel é fluente em inglês, mas o pouco uso deixa o idioma enferrujado. Ele quer que as palavras voltem a soar naturais e parar de esquecer vocabulário. Também quer aprender do zero **italiano** e **russo**.
- **Modelo de negócio diferente do Praktika.** O Praktika paga a IA e cobra assinatura. Aqui o usuário traz a IA dele, então o custo de inferência para o autor é zero. Isso permite um plano gratuito generoso (freemium/open source) e cobrar, se o projeto pegar, só pelo que tem custo ou exige esforço (ver §8).
- **O celular é o objetivo principal**, como controle remoto do computador. Na bolha dev esse uso já é comum: o computador fica ligado e a pessoa usa pelo celular.

## 2. Público

1. **Primeiro:** o próprio Gabriel (manutenção de inglês, nível fluente).
2. **Depois:** devs e pessoas de tecnologia que já assinam Claude Pro/Max ou ChatGPT e já usam o celular como controle remoto do computador.
3. **Todos os níveis**, do iniciante ao fluente. O professor adaptativo parte do nível medido e ajusta a partir daí.

## 3. Objetivos, não-objetivos e anti-objetivos

**Objetivos**
- Criar professores personalizados por meio de entrevista (idioma, objetivo, temas, personalidade, nível medido).
- Praticar os quatro pilares: leitura, escrita, conversação e escuta.
- Adaptar cada lição aos erros e ao histórico do aluno.
- Combater o esquecimento de vocabulário com repetição espaçada.
- Arquitetura pronta para o celular entrar como controle remoto sem reescrever o app.

**Não-objetivos (por enquanto)**
- O celular funcionar com o computador desligado.
- Usar uma chave de API do autor, ou o autor pagar pela IA de qualquer usuário.
- Trilhas/currículos fixos no estilo Duolingo (o professor é adaptativo).
- Contas de usuário, servidor na nuvem e sincronização (pode virar extra pago no futuro).

**Anti-objetivos (é fracasso mesmo que "funcione")**
- **Ler, copiar ou reaproveitar as credenciais/tokens da conta do usuário.** O app só executa o programa oficial (Claude Code), no qual o próprio usuário fez login. Foi exatamente o reaproveitamento de tokens que a Anthropic proibiu em 2026.
- **Experiência arrastada:** o aluno esperar a IA a cada exercício.
- **Dados do aluno saindo do computador dele** para qualquer servidor do autor.
- Virar um "Duolingo genérico" sem a personalização que justifica o produto.

## 4. Restrições

- **Motor de IA:** o programa oficial de linha de comando (Claude Code, `claude`) instalado na máquina do usuário, executado em modo não interativo. Requer plano Claude **Pro ou Max**, porque o plano gratuito não inclui o Claude Code.
- **Zona cinzenta dos termos da Anthropic:** controlar o Claude Code oficial a partir de outro app não é explicitamente liberado. O OpenBot faz isso hoje. Por isso o motor é **trocável**, para reduzir a dependência de uma única empresa.
- **Latência:** cada chamada ao Claude Code leva alguns segundos. O design de sessão (§6.2) precisa contornar isso.
- **Custo zero para o autor:** IA do usuário, voz local, dados locais.
- **Tecnologia escolhida pelo Gabriel:** **Tauri 2**, com núcleo em **Rust** e interface em **TypeScript** (ver §5). Gabriel aceita aprender Rust no caminho.
- **Open source desde o primeiro dia**, num repositório próprio.
- Plataforma de desenvolvimento e primeiro teste: **Windows** (máquina do Gabriel). O Tauri é multiplataforma; macOS e Linux vêm depois.

## 5. Abordagens consideradas

| Abordagem | Prós | Contras |
|---|---|---|
| **A) Electron + TypeScript**, app como servidor local | Uma linguagem só, muito material de estudo, executar o `claude` é trivial | App pesado (~100 MB); o reconhecimento de fala do Chromium não funciona no Electron |
| **B) Tauri 2 + Rust (núcleo) + TypeScript (interface)** ✅ **escolhida** | App leve (~10 MB); o Tauri também gera apps iOS/Android; Rust é um bom aprendizado | Aprender Rust junto com o produto atrasa a primeira versão |
| **C) Laravel + NativePHP** | Aproveitaria familiaridade com Laravel | Ecossistema menor; condições da versão mobile não verificadas |

**Escolha:** B, decisão explícita do Gabriel ("B com certeza"). A recomendação inicial era A, pelo caminho mais curto até o uso diário. O custo de B, o tempo de aprender Rust, foi aceito conscientemente.

## 6. Como funciona (decisões tomadas)

### 6.1 Construtor de professores

Uma **entrevista conversacional** conduzida pela IA que produz um professor. Ela coleta:

- **idioma-alvo**;
- **objetivo e contexto**: tema específico, profissão, ou algo como "programador em busca da primeira vaga internacional";
- **temas de interesse**: os exercícios usam esses assuntos (programação, futebol, culinária...);
- **personalidade**: alguns modelos prontos (paciente, exigente, bem-humorado) e um campo livre ("fale comigo como um colega sênior");
- **nível medido por pilar**: um diagnóstico curto **dentro** da entrevista (ler um trecho, escrever algumas frases), não só autodeclarado.

O resultado é um **arquivo de professor**, em texto legível, que pode ser **editado** depois e **compartilhado** (base para "professores da comunidade" no futuro). Uma pessoa pode ter **vários professores**, cada um com o próprio caderno (§6.3).

O app já vem com um **professor de exemplo:** "inglês para devs em busca de vaga internacional".

### 6.2 Sessão e lição

- **Os quatro pilares:** leitura, escrita, conversação e escuta.
- **Botão de modo no início da sessão:** "Modo discreto" (só leitura e escrita, para usar no trabalho) ou "Modo completo" (os quatro pilares). O pulo individual de um exercício de fala ou de escuta continua disponível, como no "não posso falar agora" do Duolingo.
- **A lição é gerada em lote no início** (ordem de grandeza: ~10 exercícios), para não esperar a IA a cada passo.
- **Exercícios fechados** (múltipla escolha, completar lacunas, ordenar palavras) são corrigidos **na hora, pelo próprio app**.
- **Respostas abertas** (frase escrita, frase falada) e a **conversa livre** são corrigidas pela IA. A correção aponta erros e também o que soa "não nativo" (colocações, expressões).
- Para níveis avançados (o caso do Gabriel), a lição privilegia textos reais sobre os temas de interesse, escrita de situações reais (e-mail, comentário de code review, resposta de entrevista), colocações e expressões. Para iniciantes (o italiano do Gabriel), o professor usa mais estrutura: vocabulário básico, frases curtas, progressão mais lenta.
- **Idiomas com outra escrita (o russo, em cirílico):** exercícios de alfabeto (reconhecer a letra, associá-la ao som), digitação por **transliteração** (o aluno digita "privet" e o app mostra "привет") ou por teclado cirílico na tela, para não exigir trocar o layout do teclado do sistema. Fontes comuns já cobrem o cirílico, e não é preciso um método de entrada complexo como no japonês.

### 6.3 Adaptação: o caderno do aluno

Cada professor tem um **caderno do aluno**, salvo **localmente em arquivos legíveis**, com:

- **erros recorrentes** (ex.: "confunde ser/estar", "esquece o artigo");
- **vocabulário** visto, com o histórico de revisão;
- **nível estimado por pilar**.

Ciclo: antes de gerar uma lição, o professor **lê o caderno**; depois da lição, o caderno é **atualizado** com os erros e acertos.

**Repetição espaçada:** o agendamento das revisões de vocabulário é **calculado pelo app**, não pela IA. Assim é instantâneo e não consome a cota do usuário. As palavras entram no caderno pelos erros e pelos textos das lições.

### 6.4 Motor de IA

- Uma **interface única de motor**, com o Claude Code como primeira implementação. O Codex entra numa fase seguinte (§9).
- O app executa o binário oficial em modo não interativo, pede **saída estruturada** e **valida** essa saída antes de usar. Uma saída inválida não pode corromper o caderno.
- Erros tratados com mensagem clara ao usuário: CLI não instalado, usuário sem login, limite de uso do plano atingido, demora excessiva, saída inválida.
- **Nunca** ler, copiar ou armazenar credenciais (ver anti-objetivos).

### 6.5 Voz

- **Escuta:** síntese de voz local, sem custo (vozes do sistema ou equivalente local).
- **Conversação:** reconhecimento de fala local, sem custo (proposta: Whisper rodando localmente).
- A voz é sempre **pulável** e nunca obrigatória.

### 6.6 Preparação para o celular (não faz parte da primeira versão, mas não pode ser bloqueada por ela)

- Fase celular: a **mesma interface**, responsiva, servida pelo computador do usuário e acessada pelo celular como **PWA via Tailscale** (rede privada gratuita). Não há servidor intermediário do autor.
- Exigência para a primeira versão: a lógica de negócio fica no núcleo (Rust), e a interface conversa com ele por uma **camada que também possa funcionar a partir de um navegador comum**. Isso permite reaproveitar a mesma interface no celular depois.
- Quando a interface for exposta além do próprio computador, será obrigatório **parear e autenticar** o celular. Nunca expor o núcleo sem autenticação.
- Um app nativo (Tauri mobile) fica como possibilidade futura, não como plano.

### 6.7 Landing page

Site estático simples, hospedado de graça. Conteúdo: o que é o app, requisitos (Claude Pro/Max hoje; ChatGPT depois), download e link para o GitHub.

### 6.8 Decisões de construção tomadas pelo Claude (para o Gabriel revisar)

Estas respostas saíram da revisão do design. Nenhuma muda o que o produto é, mas todas mudam como ele é construído:

1. **Chamadas sem sessão.** Cada chamada ao Claude Code é independente. O app monta o contexto a cada vez: arquivo do professor, resumo do caderno e as últimas falas da conversa. Isso é mais simples, funciona igual com o Codex e mantém o app como dono do estado. Durante a espera, a interface mostra progresso (e o texto chegando aos poucos, se o motor permitir).
2. **Exercícios fechados existem em todos os níveis.** Para fluentes, eles são revisão de vocabulário e escolha de colocações ("make/do a decision"). A lição gerada em lote traz o gabarito, as variantes aceitas e as alternativas erradas, para o app corrigir sozinho.
3. **Respostas abertas são corrigidas em segundo plano.** O aluno envia e já segue para o próximo exercício. A correção aparece quando fica pronta, e o resumo completo vem no fim da lição. Não se espera a IA nem a cada resposta nem só no final.
4. **A lição é salva a cada resposta.** Se o limite do plano estourar, ou o app fechar, no meio da lição, ela continua depois de onde parou. Cada lição tem uma meta de poucas chamadas: gerar o lote, as correções abertas e a atualização do caderno.
5. **O app é o dono do caderno.** A IA devolve *sugestões estruturadas* (erros observados, palavras novas), e o app as valida e as incorpora. A IA nunca reescreve o arquivo inteiro. O aluno também pode marcar, durante a leitura, palavras que não conhecia, e elas entram na repetição espaçada. Edição manual: o arquivo do professor é livre; o caderno pode ser editado, mas o app valida ao carregar.
6. **Na F1 não há servidor local.** A interface fala com o núcleo por uma camada adaptadora: hoje usa a comunicação nativa do Tauri, e na F3 ganha uma implementação por HTTP/WebSocket. O servidor, com porta e autenticação, só nasce na F3.
7. **Idioma da interface:** português do Brasil primeiro, já estruturado para tradução; inglês entra na F2. A entrevista acontece no idioma nativo do aluno, e o professor passa a usar o idioma-alvo conforme o nível (um fluente pode ter tudo em inglês).

## 7. Como saber que deu certo

- **Para o Gabriel:** em uns 3 meses, ele está usando o app regularmente para manter o inglês e sente que parou de enferrujar. As estatísticas da repetição espaçada (palavras retidas, revisões em dia) ajudam a ver isso.
- **Para o produto:** só depois do uso pessoal diário. Sinal de interesse: outras pessoas usando toda semana.

## 8. Modelo de negócio (contexto, fora do escopo da primeira versão)

Open source e freemium. Se houver uso recorrente, a receita viria de:

1. apoio (GitHub Sponsors, Apoia.se);
2. **pacotes de tema** (entrevista de emprego, viagem, inglês para reuniões técnicas) que o professor adaptativo usa como matéria-prima;
3. sincronização na nuvem por assinatura;
4. vozes premium.

O conteúdo vendido fica fora do repositório, com licença própria.

## 9. Fases

1. **F1. Desktop para o Gabriel (texto):** construtor de professores, professor de exemplo, lições de leitura e escrita, correção local e pela IA, caderno do aluno, repetição espaçada, motor Claude Code. Idiomas com o alfabeto latino em qualquer nível: manutenção do inglês (fluente) e italiano (iniciante).
2. **F1b. Voz:** escuta e conversação locais, modo discreto/completo funcionando de ponta a ponta.
3. **F1c. Outras escritas (russo):** exercícios de alfabeto cirílico, transliteração e teclado na tela. Vem depois da voz porque aprender um alfabeto depende de ouvir o som de cada letra.
4. **F2. Para outras pessoas:** motor Codex, instalação simples, primeiras telas de orientação (onboarding), landing page.
5. **F3. Celular:** PWA via Tailscale com pareamento.
6. **F4. Monetização:** conforme §8, só com uso comprovado.

## 10. Deixado para quem for construir

- Formato exato dos arquivos de professor e do caderno (desde que sejam legíveis e editáveis).
- Algoritmo de repetição espaçada (SM-2, FSRS ou outro).
- Conjunto exato de tipos de exercício da F1, dentro do que está em §6.2.
- Como estruturar o pedido ao Claude Code e o esquema da saída estruturada.
- Biblioteca de voz e de reconhecimento de fala, por sistema operacional.
- Como a interface conversa com o núcleo, desde que atenda à exigência de §6.6.
- Tecnologia da landing page e onde hospedá-la.

## 11. Em aberto (decisão do Gabriel, não bloqueia a F1)

- **Nome do produto e do repositório.**
- **Licença do código:** proposta **AGPL-3.0** (quem modificar e distribuir precisa abrir o código, o que protege contra cópia comercial fechada) em vez de MIT. Precisa ser confirmada antes da primeira publicação.
- **F4 e §8 (monetização):** em 2026-12-22 o Gabriel disse que o app será "totalmente free". Falta confirmar se pacotes de tema, sincronização e voz premium saem de vez ou ficam como extras opcionais no futuro.

## 12. Decisions after the voice study (2026-12-22)

Written in English per the repository rule; the rest of this file is still Portuguese and will be translated when the owner asks.

- **Voice promise (F1b):** conversation practice only. The app checks what the student said (words, grammar, vocabulary), not how it sounds. No pronunciation score. Reason: speech-to-text models tend to normalize mispronounced words, so the transcript cannot grade accent honestly.
- **Conversation mode keeps one engine process alive.** Lessons keep stateless calls (section 6.8 item 1); a spoken conversation uses a long-lived `claude -p --input-format stream-json` process, so each turn skips the process start. Measured on the owner's machine (Haiku, tools off, 3 turns, one run): first word in 0.5 to 1.2 s, versus 2.1 to 2.6 s for one call per turn with stdin closed. The app must close stdin on one-shot calls: an open pipe made the CLI wait about 3 s.
- **Pin the model.** The owner's default model is Opus; each call must pass `--model` explicitly (Haiku is the starting point, quality to be judged in the voice module). `--bare` is not usable: it accepts an API key only, never the subscription login.
- **Personal settings leak into the teacher.** The default run quoted the owner's personal instructions. `--setting-sources project` halves the tokens (about 15k to 8k per call) but does not isolate everything. Isolation is a task of the voice module.
- **Corrections are batched.** A conversation turn streams plain spoken text; the corrections and new words are extracted in one separate call after the conversation, so the voice never waits for schema validation (invariant 4 still holds for that call).
- **No cloud speech recognition.** The browser's built-in recognition may send audio to a server, which breaks invariant 2. Speech-to-text is local.
- **The voice technical study happens inside the F1b module,** as its first tasks, not as a separate spike: quota burn of a 10-minute conversation, local speech recognition on the owner's Italian and Russian, config isolation, and a listening test of the local voices.
- **Quiet mode gets written conversation:** the same conversation screen, typed instead of spoken (proposal, shown in the round 4 mock).
