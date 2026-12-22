# 0015: Internacionalização da interface, com catálogos, chaves estáveis e códigos vindos do núcleo

- **Status:** Proposed
- **Data:** 2026-12-22
- **Requisitos e decisões relacionados:** RF-65, RF-66, RNF-73, RNF-74, DEC-06, D-07

Não é decisão aprovada: o conjunto final de idiomas é a pendência D-07, em
`docs/architecture/pending-decisions.md`. A biblioteca de i18n é escolha do scaffold e não tem
pendência registrada.

## Contexto

Há duas coisas diferentes, e só uma custa trabalho por idioma. O **idioma da interface** (botões,
mensagens, ajuda) vem de catálogos de texto e é o que se amplia. O **idioma que o aluno estuda** e o
**idioma em que o professor explica** vêm da IA e do arquivo do professor; somar um idioma de interface
não muda nada neles. A invariante 6 do `CLAUDE.md` já proíbe texto fixo nos componentes.

## Proposta

- Um arquivo por idioma em `src/locales/<tag>.json` (por exemplo `pt-BR.json`), com chaves estáveis
  nomeadas pelo significado, nunca pelo texto em inglês.
- Plurais e variações no formato de mensagem ICU; datas e números pela API `Intl` do navegador.
- Idioma inicial vindo do sistema operacional, com inglês de reserva; o aluno troca nas configurações
  (RN-10).
- O núcleo Rust nunca devolve frase pronta: devolve código de erro e parâmetros, e a interface traduz.
  Assim o mesmo núcleo atende o celular na F3.
- Chave que falta num idioma cai para o inglês; um teste confere a paridade de chaves entre os
  catálogos e avisa (RNF-73).
- Tradução feita com IA entra marcada como rascunho até um falante nativo revisar, o que também abre
  espaço para contribuição da comunidade.

Idiomas (DEC-06): inglês e português do Brasil na F1; espanhol, francês e alemão na F2; chinês
simplificado é candidato. Idiomas escritos da direita para a esquerda exigem layout espelhado e ficam
fora até haver decisão própria (D-07).

## Alternativas consideradas

- **Texto fixo nos componentes.** Viola a invariante 6 e torna cada idioma novo uma varredura no código.
- **Chave igual ao texto em inglês.** Frágil: corrigir um erro de digitação em inglês quebra a chave em
  todos os idiomas.
- **Tradução automática em tempo de execução.** Custa cota ou rede, e o texto muda entre execuções.

## Consequências

- Biblioteca a escolher no scaffold entre i18next com react-i18next e Lingui.
- Todo erro do núcleo precisa de um código estável e de uma entrada em cada catálogo.
- O teste de paridade de chaves entra na suíte desde o primeiro catálogo.
