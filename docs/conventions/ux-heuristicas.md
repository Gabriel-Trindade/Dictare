# Roteiro de UX: as 10 heurísticas (Nielsen) no Professor de Idiomas

> **Contrato operacional de UX.** Toda mudança de front passa por este roteiro: no desenho
> (`/opsx:propose`) e na revisão (`/esteira`, modo depois). Complementa
> [`multiambiente.md`](./multiambiente.md) (plataformas). Este documento cobre a camada de
> **experiência**: a tela resolve o problema certo, do jeito certo, para quem está estudando.

## 0. Regra de ouro

> **Heurística não é gosto.** Todo apontamento cita (a) qual heurística, (b) o que o aluno
> observa na tela, (c) a consequência para ele. Sem os três, é opinião, e opinião de UI não
> bloqueia mudança neste repositório.

Quem decide **o que** o aluno vê é o dono do produto. Este roteiro decide **como** o que foi
decidido chega até ele.

## 1. Os dois momentos de uso

| Momento | Comando | Pergunta | Saída |
|---|---|---|---|
| **Desenho** | `/opsx:propose` → `design.md` | *Quais heurísticas esta mudança tensiona?* | Seção `Impacto de UX (heurísticas)` no proposal + tarefas em `tasks.md` |
| **Revisão** | `/esteira` → `ux-accessibility-reviewer` | *A implementação honra as que foram tensionadas?* | Tabela H1 a H10 com veredito e `file:line` |

Não se revisa as 10 em toda mudança. Na proposta você **declara** as tensionadas (normalmente 2 a 4);
na revisão elas viram gate. As demais entram só se o revisor achar violação evidente.

## 2. As 10 heurísticas aplicadas ao app

### H1. Visibilidade do status do sistema
| No app | Checagem |
|---|---|
| Chamada ao motor leva segundos: a geração da lição mostra progresso, não tela parada | Operação longa tem progresso, não só spinner? |
| Correção em segundo plano mostra "corrigindo…" no exercício e entrega o resultado quando chega | O aluno sabe que a correção está a caminho? |
| Revisões de vocabulário do dia visíveis na entrada | Ele sabe que tem revisão pendente? |
| Vazio diz *por que* está vazio (sem professor × caderno novo × nada para revisar hoje) | O vazio informa ou só some? |

**Severidade:** superfície que espera o motor sem nenhum indicador = **Blocker**.

### H2. Correspondência com o mundo real
| No app | Checagem |
|---|---|
| Strings em pt-BR pela estrutura de tradução (invariante 6) | Algum texto fora da tradução? |
| Nada de termo interno na tela: esquema, JSON, CLI, `stderr`, código de saída, token | A tela vaza implementação? |
| Termo de gramática no nível do aluno (iniciante não recebe "pretérito mais-que-perfeito" sem explicação) | O aluno entende a correção? |

**Severidade:** jargão interno exposto = **Major**.

### H3. Controle e liberdade do usuário
| No app | Checagem |
|---|---|
| Sair da lição no meio guarda o progresso e permite continuar (invariante 8) | Sair perde trabalho? |
| Exercício de fala ou escuta tem "não posso falar/ouvir agora" (invariante 10) | Dá para pular? |
| Apagar professor ou zerar caderno confirma antes | Dá para cancelar? |
| Marcar palavra como "não conhecia" tem desfazer | Errou o toque, tem volta? |

**Severidade:** ação que apaga caderno sem confirmação nem desfazer = **Blocker**.

### H4. Consistência e padrões
| No app | Checagem |
|---|---|
| Tokens do `DESIGN.md`; nada de cor ou espaçamento inventado | Reusa token ou inventou valor? |
| O mesmo tipo de exercício se comporta igual em toda lição | Responder múltipla escolha muda de jeito entre telas? |
| Rótulos de ação estáveis ("Continuar", "Pular", "Conferir") | O mesmo verbo significa a mesma coisa? |

**Severidade:** divergência visual sem justificativa = Major.

### H5. Prevenção de erros
| No app | Checagem |
|---|---|
| Botão de enviar resposta desabilitado enquanto corrige | Duplo clique manda duas respostas? |
| Correção local tolera acento, maiúscula e variante aceita do gabarito | "Cafe" para "Café" é erro? |
| Botão desabilitado diz por quê | Sabe-se o que falta para habilitar? |
| Antes da primeira lição, o app confere se o Claude Code está instalado e com login | O aluno descobre o problema só no meio da lição? |

**Severidade:** caminho que perde progresso ou corrompe o caderno = **Blocker**.

### H6. Reconhecer em vez de lembrar
| No app | Checagem |
|---|---|
| Professor, idioma e modo (discreto/completo) visíveis durante a lição | O aluno sabe com quem e em que modo está? |
| Correção mostra a resposta dele ao lado da certa | Precisa lembrar o que escreveu? |

**Severidade:** contexto da lição invisível = **Major**.

### H7. Flexibilidade e eficiência de uso
| No app | Checagem |
|---|---|
| Teclado responde exercício (Enter confere, números escolhem alternativa) | Precisa do mouse para tudo? |
| "Continuar de onde parei" na entrada | O caminho comum já vem pronto? |

**Severidade:** ausência de atalho é **Sugestão**, salvo em ação repetida a cada exercício (Minor).

### H8. Estética e design minimalista
| No app | Checagem |
|---|---|
| Hierarquia por posição, tamanho, fundo e cor, **não** por peso de fonte | Usou negrito sem necessidade? |
| Verde **só** acerto e vermelho **só** erro | A cor informa ou decora? |
| Na lição, o exercício é o herói; o resto é secundário | Tudo grita ao mesmo tempo? |

**Severidade:** cor semântica usada como enfeite = Major (o aluno lê acerto onde não há).

### H9. Reconhecer, diagnosticar e recuperar de erros
| No app | Checagem |
|---|---|
| Os quatro erros do motor (não instalado, sem login, cota estourada, saída inválida) têm texto pt-BR e próxima ação | O texto é acionável? |
| Falha da IA numa correção não derruba a lição | Um exercício quebrado apaga a lição? |
| Nada sensível na mensagem (caminho de credencial, token) | Vazou segredo? |

**Severidade:** erro cru exposto ou beco sem saída = **Blocker**.

### H10. Ajuda e documentação
| No app | Checagem |
|---|---|
| Primeiro uso explica o requisito (Claude Pro ou Max com Claude Code) e como conferir | O aluno entende o que precisa antes de travar? |
| O construtor de professores ensina por que cada pergunta importa | A entrevista parece formulário sem sentido? |
| Caderno vazio ensina o primeiro passo | O vazio é tutorial ou vácuo? |

**Severidade:** primeiro uso sem explicar o requisito = **Major**.

## 3. Roteiro de revisão (a passada prática)

1. **Abra a tela** no app de desktop e, se a change toca a interface do celular, no navegador estreito (390 px).
2. **Passe uma vez sem clicar:** o que a tela comunica em 5 segundos? (H8, H6)
3. **Faça a tarefa real** (ex.: "termine uma lição de italiano"). Cronometre. (H1, H7)
4. **Quebre de propósito:** motor ausente, sem login, cota estourada, resposta vazia, duplo clique. (H5, H9)
5. **Tente voltar atrás** em cada ação. (H3)
6. **Compare com a tela vizinha.** (H4)
7. **Leia todo texto em voz alta** como aluno iniciante. (H2, H10)
8. **Tab do começo ao fim:** foco visível, ordem lógica.

Registre cada achado como `H<n> · <severidade> · file:line: o que o aluno vê → consequência`.

## 4. Classificação de severidade

| Severidade | Critério | Efeito na esteira |
|---|---|---|
| **Blocker** | Perde progresso ou caderno, trava a lição, ou viola invariante do `CLAUDE.md` | Veta: volta para o apply |
| **Major** | Viola convenção documentada ou degrada seriamente a tarefa | 3+ vetam |
| **Minor** | Atrito real mas contornável | Não veta |
| **Sugestão** | Polimento, preferência, oportunidade | Não veta |

**Anti-abuso:** heurística não autoriza redesenho. Achado que só se resolve reescrevendo a tela vira
proposta separada para o dono do produto decidir.

## 5. Como isso entra no `/opsx`

| Ponto | O que foi ligado |
|---|---|
| `openspec/config.yaml` › `context` | Aponta para este roteiro em todo artefato gerado |
| `openspec/config.yaml` › `rules.proposal` | Exige a seção `Impacto de UX (heurísticas)` |
| `openspec/config.yaml` › `rules.design` | Exige ligar cada heurística tensionada a uma decisão de UI |
| `.claude/agents/ux-accessibility-reviewer.md` | Revisa H1 a H10 e devolve a tabela |
| `.claude/skills/esteira/SKILL.md` | Preflight (A4) e postflight (D2) usam este roteiro |

> Só `proposal`, `design`, `specs` e `tasks` são chaves válidas em `rules:`. Outro bloco é
> descartado pelo CLI com aviso.
