# KAIRO, Lanceiro do Núcleo — kit refeito (só dano, HP e cura)

> Regra do Paulo (2026-12-26): nada de skill conceitual — carapaça emprestada,
> fio que costura, gravidade, eco que troca de lugar. No pixel art isso não lê.
> Skill boa aqui é: **bate, tira HP, cura HP, e o efeito é grande na tela.**
> O kit anterior foi descartado por isso. Este substitui inteiro.

Identidade mantida: circlet de osso com gema âmbar, núcleo âmbar no peito,
lança de cristal verde-água. A originalidade fica na **apresentação** (cor,
forma do arco, arma viva evoluindo), não em mecânica invisível. As formas são
as provadas do gênero — cone, linha, círculo, onda — porque são as que leem.

## Base de números (teste, até Paulo jogar)

- **Ataque (Atk) = 100** de referência. Todo dano é % do Atk.
- **HP do Kairo = 1.000** de referência. Cura é % do HP máximo.
- Bicho comum de teste: ~900 HP (morre em ~3s de rotação). Elite: ~3.000.
- Rotação perfeita ≈ 300%/s de dano. Nenhum botão sozinho sustenta a luta:
  básico é ~2/3 do dano, skills são o resto — apertar tudo no cooldown é o
  certo, e errar a mira custa de verdade.

## As 6 skills

| # | Skill | Tecla | Dano / cura | Cooldown | Forma que lê na tela |
|---|-------|-------|-------------|----------|----------------------|
| 1 | Lança em Arco | Clique | 80% + 90% + 130% | — | Cone de 120°, arco verde-água gigante |
| 2 | Avanço Cortante | Shift | 180% | 4s | Linha reta, rastro fantasma |
| 3 | Pulso do Núcleo | Q | 220% em área | 8s | Círculo âmbar raio 3m, empurra |
| 4 | Onda da Lança | E | 260% | 10s | Crescente largo viajando 8m |
| 5 | Respiro do Núcleo | F | Cura 18% do HP | 18s | Círculo verde-água, +HP subindo |
| 6 | Explosão do Núcleo | R (ult) | 600% em área + cura 25% | Barra cheia (~60s lutando) | Círculo raio 5m, flash, tela treme |

**Passiva — Fome do Núcleo:** cada bicho morto cura **3% do HP** e enche um
pedaço da barra de ult. Lê no número verde subindo e na barra enchendo.
Sem regra escondida: matou, curou.

### 1. Lança em Arco (básico, clique)
Combo de 3 golpes, 0,45s cada. Cada golpe é um arco luminoso verde-água
maior que o corpo, na frente dele (cone 120°, alcance 2,2m). O 3º golpe é
âmbar, maior, empurra o bicho e tem freeze de impacto. Mira segue o mouse.
Animação: corpo gira com o golpe, lança desenha o arco — o arco **é** o
hitbox, o que o jogador vê é o que acerta.

### 2. Avanço Cortante (Shift)
Dash em linha reta atravessando o bicho: 180% em tudo que cruzar, rastro
fantasma verde-água atrás, invulnerável durante o avanço (0,25s). Serve pra
entrar, sair e atravessar telegraph de chefe. Cooldown curto (4s) porque
mobilidade é o que mantém ele vivo — HP dele é médio, não é tanque.

### 3. Pulso do Núcleo (Q)
Anel âmbar expande do peito até 3m: 220% em tudo dentro, empurra pra fora.
É o botão de "sai de cima de mim" quando a manada fecha. O anel desenhado no
chão tem a borda exatamente no raio do dano — dentro apanha, fora não.

### 4. Onda da Lança (E)
Ele gira a lança e solta um crescente verde-água largo que viaja 8m
atravessando a fileira inteira: 260% em cada bicho no caminho. É o golpe
longo que o Paulo pediu — efeito grande, atravessa a tela, número em todo
mundo que pegou.

### 5. Respiro do Núcleo (F)
Finca a lança no chão, círculo verde-água abre em volta (raio 2,5m) e cura
**18% do HP máximo** dele e de aliado dentro, com número verde subindo.
Cooldown 18s: cura de emergência, não substitui poção nem curandeiro.
Cor diferente de tudo que machuca — verde-água claro só pra cura, sempre.

### 6. Explosão do Núcleo (R, ult)
Barra enche batendo e matando. Ao soltar: o núcleo carrega 0,6s (círculo no
chão enchendo até a borda, todo mundo vê onde vai pegar), depois explode —
**600% em raio de 5m, cura 25% do HP dele**, flash branco curto, freeze
longo, shake forte, bicho voando pra fora. É o momento da luta, não um
botão a mais.

## Como cada golpe lê (animação e efeito)

Regras vindas das skills instaladas, aplicadas em todo o kit:

- **Antecipação → contato → recuperação** (pixelfx): corpo recua 120–200ms,
  golpe sai em 30–60ms com um frame de borrão (smear) cobrindo o caminho da
  lança, dano e número nascem **no frame do contato**, nunca antes.
- **Freeze proporcional** (game-feel): golpe normal congela 40–60ms, 3º golpe
  e Q/E um pouco mais, ult 100–150ms. Shake idem: leve no básico, forte só
  na ult. Se tudo treme, nada treme.
- **Forma no chão = hitbox** (referência de telegraph isométrico): borda do
  círculo/cone é exatamente onde o dano pega; preenchimento crescendo mostra
  **quando** pega (ult e golpes de chefe). Aviso quieto, impacto barulhento.
- **Uma cor por significado:** verde-água = golpe dele, âmbar = golpe forte/
  ult, verde claro = cura, vermelho = perigo do inimigo. Nunca mistura.
- **Direções desenhadas, não giradas:** arco e onda nascem na direção da mira
  sem rodar pixel (rotação borra e quebra o pixel firme).
- **Número sempre:** dano branco, crítico âmbar maior, cura verde. Se não
  subiu número, não acertou — o jogador nunca adivinha.
- Pernas visíveis, pés plantados, lança ao lado do corpo fora do golpe,
  costas sem rosto — o que já sofremos não volta.

## Evolução visual (arma viva)

- **Estágio I:** lança de cristal lisa, arco verde-água fino.
- **Estágio II:** veias âmbar na lança, arco mais largo, +10% de dano no básico.
- **Estágio III:** ponta abre em três lâminas, arco âmbar no 3º golpe vira
  arco duplo, onda do E sai com rastro de partículas.

Evoluir aparece no corpo, no arco e no número — nunca só na ficha.

## Referências pesquisadas (lição abstrata, nada copiado)

- Telegraph isométrico: anel no chão com borda = hitbox, preenchimento
  mostra o tempo, cor única pra perigo, aviso quieto e impacto alto.
  (particlefx.studio/guides/aoe-telegraph-ground-markers)
- Leitura em action-roguelite (Hades/Dead Cells): janela de aviso ≥0,5s nos
  golpes pesados, contraste alto do projétil contra o fundo, freeze curto no
  contato sincronizando flash, partícula e número.
- Pacotes de VFX pixel pra ARPG isométrico confirmam o vocabulário que lê:
  cleave, whirlwind, ground slam, charge, nova, onda, heal — formas grandes
  com direção desenhada. É esse vocabulário, com a nossa cor e a nossa lança.

## Skills instaladas que cobrem isso

Não existe skill instalada de "design de skill" — e não precisa. O que cobre:

- **game-feel** — freeze, shake, knockback, número, tiers de impacto.
- **pixelfx** — efeito pixel com antecipação/contato/recuperação e timing.
- **vibedgames-animation** — orçamento de frames, smear, teste de silhueta.
- **game-balancing** — dano%/cooldown, tempo pra matar, paridade entre heróis.
- **pixel-studio** — só QC de grade/paleta, não desenha skill.

## Regras de produção

- Números são de teste até Paulo jogar e aprovar.
- Skill nova só entra se der pra explicar em uma frase de dano/HP/cura e
  desenhar a forma dela no chão. Se precisa de parágrafo, não entra.
