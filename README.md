# Letreiro Pixel

Letreiro digital para celular com frases, emojis e efeito de LEDs pixelados.

## Abrir o aplicativo

https://letreiro-pixel-marcio.marciomarques.chatgpt.site

## Recursos

- Frases com até 160 caracteres e emojis.
- Cores das letras e do fundo personalizáveis.
- Controle de velocidade, tamanho e direção.
- Tela cheia, pausa e retomada.
- Preferências salvas no navegador.
- Manifesto e service worker para suporte à instalação e cache, conforme o navegador.

## Executar

Aplicação estática em HTML, CSS e JavaScript, sem etapa de compilação. Sirva esta pasta por HTTP, por exemplo com `python3 -m http.server 8000`, e abra `http://localhost:8000`.

Também pode ser hospedada no GitHub Pages: em Settings > Pages, selecione Deploy from a branch, a branch main e a pasta / (root).

Tela cheia e bloqueio de suspensão dependem do suporte do navegador. As fontes externas utilizam Google Fonts, com fontes locais de reserva. Emojis podem variar conforme o sistema.

Criado para Márcio Marx com auxílio do ChatGPT.
