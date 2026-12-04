# Kit Forja animado: ponto de partida para as próximas telas

**Pronta:** Starting ("A LIVE ESTÁ INICIANDO"), com tema Natal. Página única `index.html` (palco 1920x1080), peças em `assets/` (WebP).

**Padrão que as outras telas devem seguir**
- Mesma base: fundo `bg.webp`, forja, lava, partículas, vinheta e grão. Placas `placa-titulo`/`placa-timer`, moldura do chat, divisor, rebites, correntes.
- Fontes: Cinzel (títulos, números) + Montserrat (textos pequenos, chat).
- Paleta: carvão #0d0807, ferro #3a2a24, brasa #ff7a1a, âmbar #f2b45a, creme #f6e6c8.
- Entradas com movimento (`.in`, `--a`, `--t`, `--d`), nada estático.
- Temas por data com `&tema=` (natal/nenhum/auto), em `.tema` dentro de `#scene`.
- Parâmetros do Starting: `min`, `hora`, `titulo`, `seg`, `sub`, `fim`, `canal`, `demo`, `semchat`, `desf`, `tema`.

**Próximas telas sugeridas:** BRB/Já volto, Só conversando, Cena de jogo (moldura de webcam + chat).

**Repositório:** hjeancarlos/overlays-tiljhin (pasta `starting-forja/`). Pages: https://hjeancarlos.github.io/overlays-tiljhin/starting-forja/index.html
**Pasta local:** Marca TIL JHIN / OVERLAYS · Kit Forja animado / 3_animacao

## Encerrando (04/12/2026) · pronta
Pasta `encerrando-forja/` (local: `3_animacao/encerrando/`). Autossuficiente, com seus próprios `assets/`. Painel REDES no lugar do chat, placa de frases rotativas, placa grande "PRÓXIMA LIVE" (`prox=`), últimos seg/sub, forja que esfria. Ver o LEIA-ME dela.
Pages: https://hjeancarlos.github.io/overlays-tiljhin/encerrando-forja/index.html
**Faltam:** BRB/Já volto, Só conversando, Cena de jogo. Peças que ainda dependem do GPT: Paçoca novo (a Starting está sem ele).
