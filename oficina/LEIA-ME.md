# Oficina da Forja (todas as telas numa página só)

Uma oficina única (`assets/panorama.webp`, 8340x1080). Cada tela é uma câmera olhando para um canto dela. Ao trocar de cena no OBS, a câmera anda da vista anterior até a nova.

## Cenas (`?cena=`)
| cena | vista | estado |
|---|---|---|
| starting | forja (direita) | pronta |
| encerrando | porta (esquerda) | pronta |
| brb | bancada | só o cenário (UI pendente) |
| conversa, jogo | estante | só o cenário (UI pendente) |

Ordem da esquerda para a direita: porta, estante, bancada, forja.

## OBS
Uma Fonte Navegador por cena, todas apontando para este `index.html`, 1920x1080, 30 FPS, com "Atualizar navegador quando a cena ficar ativa" marcado. Exemplo: `index.html?cena=encerrando&prox=AMANHÃ · 14:00`.
A câmera lembra a última vista (localStorage). Se não lembrar, force com `&de=forja` (ou porta, estante, bancada). `&vista=` força o destino.

## Parâmetros
- Starting: os mesmos de antes (`min`, `hora`, `titulo`, `seg`, `sub`, `fim`, `canal`, `demo`, `semchat`, `desf`, `tema`).
- Encerrando: `titulo=Frase 1|Frase 2` (alternam a cada 6,5 s), `prox=`, `proxlbl=`, `seg`, `sub`, `tema`.

## Observações
- Painel REDES da Encerrando fica à direita (a porta ocupa a esquerda).
- A forja (fogo, brasas, bigorna) e os enfeites de Natal da forja ficam dentro do mundo e andam junto com a câmera.
- O fundo respira devagar (zoom suave), como a Starting antiga, mas agora a forja respira junto.
