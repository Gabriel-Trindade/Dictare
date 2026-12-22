# Plataformas: desktop × celular

O app tem **uma interface só**, servida em dois lugares. Nunca clone tela "desktop × celular": a
mesma tela se adapta pela largura.

| Eixo | Valores | Como decidir |
|---|---|---|
| **Ambiente** | dentro do Tauri (desktop) × navegador comum (celular na F3, ou `npm run dev` com dados de demonstração) | pela camada adaptadora (invariante 5): ela sabe se há núcleo nativo ou não. Nenhum componente testa `window.__TAURI__` sozinho |
| **Largura** | compacta (≤ 640 px, o celular) × larga | por media query, com as larguras de conferência 1366, 1920 e 390 px |

## O que muda por ambiente

- **Desktop (Tauri):** núcleo Rust de verdade, motor de IA, caderno em disco, voz local.
- **Navegador:** o mesmo fluxo, falando com o núcleo pela rede (F3, com pareamento) ou com o núcleo
  simulado (demonstração). Funções que só existem no desktop (ex.: escolher pasta) aparecem como
  indisponíveis com o motivo, nunca somem.

## Fases

- **F1 a F2:** só desktop. O navegador serve para desenvolvimento e para o spike de protótipo no
  celular (`expor-mock`, skill `prototipar`).
- **F3:** o celular vira controle remoto do computador (PWA), com pareamento e autenticação
  (invariante 9).
