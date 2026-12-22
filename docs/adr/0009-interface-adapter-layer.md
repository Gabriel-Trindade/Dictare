# 0009: A interface chega ao núcleo só por uma camada adaptadora

- **Status:** Accepted
- **Data:** 2026-12-22
- **Requisitos e decisões relacionados:** RNF-42, RNF-52, RF-60

## Contexto

A regra de negócio mora no núcleo Rust (invariante 5 do `CLAUDE.md`). Na F3 a mesma interface passa a
rodar num celular, servida pelo computador. Se os componentes chamarem o Tauri diretamente, essa
interface não roda fora do app de desktop nem pode ser demonstrada num navegador comum.

## Decisão

A interface React só conversa com o núcleo por uma camada adaptadora, com três implementações:

1. **IPC do Tauri** na F1;
2. **simulada**, para `npm run dev`, com dados de demonstração (é como um protótipo abre no celular);
3. **HTTP e WebSocket** na F3, com pareamento e autenticação (ADR 0012).

Os adaptadores de entrada (comandos do Tauri, futuras rotas HTTP) apenas traduzem e delegam; não
guardam regra de negócio (regra R7, só por revisão de código).

## Alternativas consideradas

- **Servidor HTTP local desde a F1.** Uniria as implementações, mas abre superfície de rede cedo demais,
  antes de existir pareamento.
- **Componentes chamando o Tauri direto.** Mais curto agora, e bloqueia o celular e a demonstração no
  navegador.

## Consequências

- Toda capacidade nova do núcleo exige o tipo no contrato da camada e as três implementações, ou a
  marcação explícita de que uma delas não a suporta ainda.
- O núcleo devolve códigos de erro e parâmetros, nunca frases; a interface traduz (ADR 0015).
- A implementação simulada é código de produto mantido, não só de teste.
