# Oficina da Forja · overlay único (todas as cenas)

Uma página só, sempre ligada. Cada cena do OBS é uma "câmera" olhando um canto da mesma oficina.
Ao trocar de cena (Stream Deck), a câmera anda; árvore, painéis, forja e Paçoca andam junto. Título, logo, timer e placas ficam fixos na tela.

URL: https://hjeancarlos.github.io/overlays-tiljhin/oficina/index.html
Simulador: .../oficina/ao-vivo.html

## Cenas
starting (forja) · encerrando (porta, painel REDES) · brb (bancada) · conversa e jogo (estante). BRB, conversa e jogo ainda sem interface própria.

## Configurar no OBS (uma vez)
1. OBS > Ferramentas > Configurações do servidor WebSocket: ativar, porta 4455, ativar autenticação e definir senha.
2. Criar UMA fonte Navegador na cena Starting com a URL:
   `https://hjeancarlos.github.io/overlays-tiljhin/oficina/index.html?tema=natal&obs=4455&senha=SUA_SENHA`
   Largura 1920, altura 1080, FPS 30. Desmarcar "Desligar fonte quando não estiver visível" e "Atualizar navegador quando a cena ficar ativa".
3. Nas outras cenas: Adicionar fonte > Adicionar existente > essa mesma fonte. (Nunca criar outra: é isso que mantém a página ligada.)
4. Nomes das cenas: devem conter Starting, Encerrando, BRB, Conversa ou Jogo. Outros nomes: `&mapa=Nome da cena:starting,Outra:jogo`.
5. Transição do OBS: Corte (0 ms) ou Desvanecer ~300 ms. Stream Deck: ação "Trocar de cena" normal.

A senha fica só na URL local do OBS; não compartilhe o link com ela.
Parâmetros: cena, tema=natal|nenhum, min, seg, sub, prox, proxlbl, titulo (frases separadas por |), vista, obs, senha, mapa.
Testado só com OBS simulado; falta confirmar no OBS real.

## Paçoca
Fica parado no canto da forja (Starting), como na tela original. Ideia de Paçoca andando/vídeo foi testada (poses e vídeo Kling) e descartada em 04/12/2026.

## Último seguidor / sub automático (fora do StreamElements)
`&se=SEU_JWT` — a página consulta a API do StreamElements a cada 20 s (follower-latest / subscriber-latest, Twitch e YouTube). O JWT fica só na URL da fonte no OBS; não compartilhe nem mostre na tela. Sem `se=`, mostra "—" (ou `seg=`/`sub=` digitados).
