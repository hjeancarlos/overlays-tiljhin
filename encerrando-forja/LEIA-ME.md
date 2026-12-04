# Encerrando · Forja (animada)

Tela de despedida do kit Forja. `index.html` + pasta `assets/` (WebP). Palco 1920x1080, mesma base da Starting.

## OBS
Fonte > Navegador > Arquivo local > este `index.html`, 1920x1080, 30 FPS, "Atualizar navegador quando a cena ficar ativa" marcado.

## Parâmetros (depois do ?)
- `titulo=Frase 1|Frase 2|Frase 3` frases que alternam na placa a cada 6,5 s (padrão: OBRIGADO, BIGODINHOS! | A FORJA DESCANSA POR HOJE | ATÉ A PRÓXIMA!)
- `prox=AMANHÃ · 14:00` texto da placa grande; `proxlbl=PRÓXIMA LIVE` rótulo acima dela (padrão prox: EM BREVE)
- `seg=` e `sub=` últimos seguidor e sub (no StreamElements vêm sozinhos)
- `tema=natal|nenhum|auto` (auto = Natal de 1 a 25/12)

Exemplo: `index.html?prox=AMANHÃ · 14:00&seg=fulano&sub=ciclano`

## Detalhes
- Painel REDES no lugar do chat (Twitch, YouTube, Kick, TikTok, Instagram, X), com brilho passando linha a linha.
- A forja esfria devagar: em 3 min brasas e luz caem para 55%.
- StreamElements: campos `titulo`, `prox`, `proxlbl`.
