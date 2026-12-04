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

## Oficina (04/12/2026) · pasta `oficina/` (local: `3_animacao/oficina/`)
Todas as telas numa página só, com câmera: panorama da oficina (porta | estante | bancada | forja) e `?cena=starting|encerrando|brb|conversa|jogo`. Starting e Encerrando prontas dentro dela; brb/conversa/jogo têm o cenário, falta a UI. Ver o LEIA-ME da pasta.
As páginas antigas `starting-forja/` e `encerrando-forja/` continuam até a oficina ser confirmada no OBS; depois podem ser apagadas.
Panorama costurado de 3 imagens do GPT (bancada, estante, porta) + fundo da Starting; versão 1 em `panorama/`.
**Faltam:** UI do BRB, Só conversando e Cena de jogo; tirar a hera verde da estante (fora da paleta); conferir a costura em movimento no OBS.
