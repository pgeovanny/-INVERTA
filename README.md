# INVERTA — teste

Ambiente de teste da ideia INVERTA — O Mundo Invertido: RPG de fantasia biotecnológica dentro de criaturas colossais adormecidas, equipamento vivo que evolui em linhagens, monetização só cosmética.

> Nome INVERTA aprovado por Paulo em 2026-12-26. Teste solo, sem servidor/conta. Não toca Encantara/ELDRA.

## Jogar o teste

Abra `inverta/index.html` no navegador (arquivo único).

- WASD mover · clique bater (combo de 3 golpes longos) · Shift/Espaço dash fantasma
- Q pulso em anéis · E onda da lâmina · R ult Núcleo Desperto
- Celular: joystick + botões
- Arma viva evolui I→II→III matando

## Estrutura

- `inverta/index.html` — protótipo jogável atual (arena no interior do colosso, efeitos premium, criaturas, arma viva)
- `inverta/pranchas/` — pranchas de herói em `.jpg.b64` (decodificar: `base64 -d arquivo.jpg.b64 > arquivo.jpg`)
  - `diretor-arte-personagem` — definição diretor de arte pixel HD
  - `heroi1-xara` — SELA, Tecelã de Marés
  - `heroi2-pixelstudio` — KAIRO, Lanceiro do Núcleo (herói atual de trabalho)
  - `prova-acao` — print real do jogo na ult
- `inverta/docs/skills-kairo.md` — skills originais do Kairo

## Direção de arte

Premium HD Pixel Art, 2D isométrico: silhueta em 3 sinais, paleta travada petróleo/âmbar/marfim/violeta, corpo ~110px no jogo, pernas visíveis, costas sem rosto, arma identidade na mão sem atravessar o corpo, nada que trave a animação (sem capa/cabelo gigante/concha/montaria).

Skills de produção: nb3-pixel-character-craft + pixel-art + layer-pixel-art + Pixel Studio (QC grade/paleta).
