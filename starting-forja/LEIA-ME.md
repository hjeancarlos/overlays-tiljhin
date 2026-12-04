# Starting · Forja (animada)

Tela "A live está iniciando" do kit Forja. Arquivo único `index.html` + pasta `assets/`.

## Usar no OBS (PC streamer)
1. Fonte > Navegador > marcar "Arquivo local" e escolher este `index.html`
2. Largura 1920, altura 1080, FPS 30
3. Marcar "Atualizar navegador quando a cena ficar ativa" (assim o timer recomeça toda vez que a cena abre)
4. Não marcar "Desligar fonte quando não estiver visível" se quiser que a animação de entrada toque ao entrar na cena

## Parâmetros (no fim do caminho/URL, depois de ?)
- `min=5` minutos de contagem (padrão 5)
- `hora=14:00` conta até um horário do dia (vale mais que `min`)
- `seg=Nome` e `sub=Nome` últimos seguidor e sub (manual)
- `titulo=...` texto da placa; `fim=...` texto quando chega a zero

Exemplo: `index.html?hora=14:00&seg=gustavo12_29&sub=chzem`

## Dentro do StreamElements
O código já escuta `onWidgetLoad` e `onSessionUpdate` (follower-latest / subscriber-latest) e os campos `minutos`, `hora`, `titulo`, `textoFim`. Para virar widget do SE as imagens da pasta `assets/` precisam estar numa URL pública.

## Peso
Cerca de 2,2 MB de imagens. Brasas e faíscas em canvas a 30 fps, sem vídeo.

## v2 (04/12/2026)
- Sem animação de entrada: a overlay já aparece completa (só há movimento "idle": brasas, brilho, respiração, marteladas, contagem).
- Logo TJ bordada no tecido da bigorna (assets/bigorna.webp).
- Paçoca deitado no chão (assets/pacoca.webp, respira) + correntes balançando (corrente-a/b/c.webp) + névoa no rodapé.

## v3 (04/12/2026)
- Início imediato (sem fade/tela branca; fonte carrega sem bloquear). Paçoca removido (aguardando peça nova).
- Chat maior (440x786), coluna central deslocada. Plaquinhas realinhadas ao círculo, ícones brasa (coracao-brasa/estrela-brasa).
- Cronômetro com barra de tempo que esvazia (estilo Desafio do Halloween), fica vermelho nos últimos 10 s.
- Logo faz giro 3D a cada 15 s.

## Modo "último minuto" (desfoque)
Aos 60 s (padrão) a cena da forja some e fica só o relógio grande no centro, com uma sombra suave por cima da imagem de baixo.
Quando chega a 0 aparece "ENTRANDO AO VIVO" e tudo some, revelando a imagem real.
- `&desf=60` → segundos antes do fim em que o modo começa (padrão 60). `&desf=0` desliga.
- Para o desfoque de verdade da webcam, o OBS precisa de um filtro de blur na webcam (plugin Composite Blur ou StreamFX) por baixo desta fonte de navegador.
- A fonte de navegador precisa ter fundo transparente (não colocar CSS de fundo) e a webcam/jogo ficar atrás dela na mesma cena.

## Tema Natal (`&tema=natal`, automático de 1 a 25/12)
Guirlanda com luzes piscando, meia balançando, neve, gorro no Paçoca e árvore desfocada atrás do chat. `&tema=nenhum` desliga.
