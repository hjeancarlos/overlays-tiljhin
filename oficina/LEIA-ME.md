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
Padrão: parado no canto da forja (canvas com respiração e piscada), como na tela original.

### Versão animada (opcional, 05/12/2026): `&paco=animado`
Ficou guardada e funcionando, mas por enquanto não é a padrão (a versão a usar será decidida depois).
Vídeos com transparência (VP9 alpha, 1920x480, 24 fps) gerados no Google Flow e recortados do magenta: `assets/paco-entrada.webm` (entra andando pela direita, senta e deita), `paco-respira.webm` (deitado respirando, em loop) e `paco-saida.webm` (levanta e sai correndo pela esquerda).
Fica na camada fixa da tela, na frente das plaquinhas, só na cena Starting. Ao abrir a página (ou voltar para Starting) ele entra; quando o OBS troca de cena (Stream Deck normal), ele espera o ponto certo do respirar, levanta e sai correndo, e só depois a câmera anda para a próxima cena.
Se apertar a troca antes de ele terminar de entrar, a entrada acelera e ele sai logo em seguida.
Sem `&paco=animado` nada dos vídeos é baixado. Se os vídeos não carregarem, cai no Paçoca parado sozinho.
A caminhada, sentar, deitar e sair vieram de clipes de IA (04/12/2026); a ideia anterior de poses/Kling foi descartada.

## Último seguidor / sub automático (fora do StreamElements)
`&se=SEU_JWT` — a página consulta a API do StreamElements a cada 20 s (follower-latest / subscriber-latest, Twitch e YouTube). O JWT fica só na URL da fonte no OBS; não compartilhe nem mostre na tela. Sem `se=`, mostra "—" (ou `seg=`/`sub=` digitados).
