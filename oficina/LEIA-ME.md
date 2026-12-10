# Oficina da Forja · overlay único (todas as cenas)

Uma página só, sempre ligada. Cada cena do OBS é uma "câmera" olhando um canto da mesma oficina.
Ao trocar de cena (Stream Deck), a câmera anda; árvore, painéis, forja e Paçoca andam junto. Título, logo, timer e placas ficam fixos na tela.

URL: https://hjeancarlos.github.io/overlays-tiljhin/oficina/index.html
Simulador: .../oficina/ao-vivo.html

## Cenas
starting (forja) · encerrando (porta, painel REDES) · conversa (estante, moldura da webcam) · brb (bancada, webcam desfocada + placa JÁ VOLTO + chat) e jogo (estante). Jogo ainda sem interface própria.

## Configurar no OBS (uma vez)
1. OBS > Ferramentas > Configurações do servidor WebSocket: ativar, porta 4455, ativar autenticação e definir senha.
2. Criar UMA fonte Navegador na cena Starting com a URL:
   `https://hjeancarlos.github.io/overlays-tiljhin/oficina/index.html?tema=natal&obs=4455&senha=SUA_SENHA`
   Largura 1920, altura 1080, FPS 30. Desmarcar "Desligar fonte quando não estiver visível" e "Atualizar navegador quando a cena ficar ativa".
3. Nas outras cenas: Adicionar fonte > Adicionar existente > essa mesma fonte. (Nunca criar outra: é isso que mantém a página ligada.)
4. Nomes das cenas: devem conter Starting, Encerrando, BRB, Conversa ou Jogo. Outros nomes: `&mapa=Nome da cena:starting,Outra:jogo`.
5. Transição do OBS: Corte (0 ms) ou Desvanecer ~300 ms. Stream Deck: ação "Trocar de cena" normal.

A senha fica só na URL local do OBS; não compartilhe o link com ela.
Parâmetros: cena, tema=natal|nenhum, min, hora, seg, sub, prox, proxlbl, titulo (frases separadas por |), vista, obs, senha, mapa, paco=animado, guia, camx, camy, camnome, auto60, desf.
Testado só com OBS simulado; falta confirmar no OBS real.

## Cena Conversa (webcam)
A estante ganhou uma moldura de ferro e brasa com **buraco transparente** de 960×540 no centro e a placa BIGODINHOS embaixo. A webcam do OBS aparece por baixo desse buraco.
Na cena Conversa do OBS, a ordem das fontes (de baixo para cima) é: 1) sua webcam, 2) a fonte Navegador da Oficina (a mesma das outras cenas). Nada de máscara/crop na webcam.
Ajuste a webcam para 960×540 na posição X=480, Y=330 (ela só precisa cobrir o buraco; sobrar um pouco por baixo da moldura é normal).
Ao entrar na cena, a câmera anda até a estante, a moldura acende e o buraco abre do centro para fora. Ao sair, tudo volta ao normal.
Parâmetros: `&guia=1` mostra uma área de teste "SUA WEBCAM AQUI" (para alinhar; tirar depois), `&camx=` e `&camy=` deslocam a moldura em pixels, `&camnome=TEXTO` troca o texto da placa (padrão BIGODINHOS).
Teste no navegador: `.../oficina/index.html?cena=conversa&guia=1`.

## Último minuto da contagem (Starting → Conversa)
Quando faltam 60 s (ou o valor de `&desf=`), a Oficina troca SOZINHA a cena do OBS para a Conversa (pede ao OBS pelo WebSocket; precisa de `&obs=4455&senha=...`). A webcam fica nítida na moldura e a placa vira "FALTAM 00:42" (pisca nos últimos 10 s); ao zerar mostra "AO VIVO" por alguns segundos e volta para BIGODINHOS.
Sem conexão com o OBS, só a câmera da página anda (útil para testar no navegador). `&auto60=0` desliga: volta o modo antigo de desfoque com o relógio no centro, e a troca para a Conversa fica com você (Stream Deck).
### Mudar a hora sem mexer na URL
No OBS: botão direito na fonte Navegador > **Interagir** e mexa o mouse sobre a página (o painel aparece no canto superior esquerdo e some 5 s depois; sem Interagir o OBS não manda mouse, então nunca aparece no ar). Aparece um mini painel: "Começa às (HH:MM)" ou "Faltam (minutos)" > **Aplicar**. O contador reinicia na hora e o valor fica salvo no navegador da fonte (sobrevive a recarregar). **Padrão** apaga o valor salvo. Se a URL tiver `min=` ou `hora=`, ela manda e o painel salvo é ignorado.

O contador só aparece se a página foi aberta na cena Starting com a contagem rodando (`min=` ou `hora=`).

## Cena Jogo (transição Conversa → Jogo)
Na cena Jogo a Oficina fica **transparente** (só o jogo aparece) e a meia-lua continua sendo do widget META do StreamElements.
Ao ir da Conversa para o Jogo, a moldura da webcam encolhe e voa para a borda esquerda (onde fica a meia-lua), com brasas, enquanto o cenário se dissolve (~0,9 s). Na volta, o cenário reaparece, a moldura acende e o buraco abre.
No OBS: use a MESMA fonte Navegador da Oficina nas cenas Starting, Conversa e Jogo (Adicionar existente), na Jogo por baixo do META. Transição do OBS: Desvanecer (Fade) de 300 a 500 ms.

## Ambiente completo (opt-in: `&ambiente=1`)
Panorama novo (`assets/panorama-amb.webp`): o panorama base com duas cenas editadas pelo GPT em perspectiva correta (tapete vermelho no chão da Conversa; bancada comprida com caneca, pano e pilar de madeira no BRB), barris e tochas com luz que treme. Sem `&ambiente=1` tudo continua como antes.
Na cena Encerrando (só com `&ambiente=1`), a cada 6 a 14 s acontece uma coisa na porta: olhos (gelo, âmbar, brasa) que piscam, pegadas na neve ou uma cena da porta feita pelo GPT que aparece com fade (garras na madeira, Barão do Véu no vão, mão agarrando a porta). `&terror=0` desliga; `&terror=tudo` mostra todas juntas (para ajustar posição).
Como refazer: as imagens editadas pelo GPT (1672x941, a partir de BASE + GUIA da cena) são coladas por cima do panorama com borda suave; o script de montagem fica na máquina de trabalho, não no repositório.

## Cena BRB (ir ao banheiro / beber água)
Webcam menor (520x292) à esquerda, desfocada pelo OBS (mesmos filtros DESFOQUE A/B do último minuto, ligam sozinhos ao entrar na cena), placa **JÁ VOLTO**, legenda e contador "FORA HÁ mm:ss". À direita fica a placa do CHAT (a mesma da tela inicial, com correntes), que mostra o chat da Twitch pela própria página, então não precisa de fonte de chat no OBS (`&semchat` desliga).
Parâmetros: `&brbnome=` (texto da placa), `&brbtxt=` (legenda, ex. BEBENDO ÁGUA, mostrada num quadro destacado com o contador), `&brbtimer=0` (esconde o contador), `&brbx=` `&brby=` (deslocam a webcam, px). O logo some nesta cena.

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

## Desfoque da webcam no último minuto (Conversa)

O OBS não tem filtro de desfoque nativo. Instale o plugin gratuito **Composite Blur** (obs-composite-blur) e, na fonte `WEBCAM LOGITECH`, adicione o filtro de desfoque **desligado**, com o nome `DESFOQUE A`.
A página liga o filtro quando começa o "FALTAM" (últimos `desf` segundos) e desliga ao zerar ("AO VIVO"), pelo WebSocket. Reaplica a cada reconexão.

- Padrão: `&blur=Webcam Logitech Brio|Mídia:DESFOQUE A,DESFOQUE B` (várias fontes separadas por `|`; basta parte do nome) (fonte:filtro1,filtro2). Filtro que não existir é ignorado.
- `&blur=0` desliga o recurso.

## Token do StreamElements pelo hash

Além de `&se=JWT`, a página aceita `#se=JWT` no fim da URL. O que vem depois do `#` não é enviado ao servidor do GitHub Pages, só fica no OBS.

## Temas de data (`&tema=`)
- `natal` (padrão de 1 a 25/12), `aniversario` (26/12), `reveillon` (27/12 a 02/01), `nenhum`. Sem `&tema` ele escolhe pela data.
- Aniversário: bandeirolas, balões e confete; título padrão "FESTA NA FORJA". Réveillon: fogos de artifício dourados; título "VIRADA NA FORJA". `&titulo=` sobrescreve.
- `&cronogrande=0` desliga o cronômetro grande dentro da webcam (Conversa).
- Cenas reconhecidas pelo nome: LIVE ON (starting), CAM CHEIA (conversa), JOGO, LIVE OFF (encerrando), BANHEIRO (brb).
