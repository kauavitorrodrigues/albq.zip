# Escopo: jogo do Toquinho

Status: rascunho para implementar depois que a PR do som (`feat/sound-and-fun-icons`) for mergeada.

## 1. Ideia

Um Flappy Bird jogável dentro do site, em que o personagem é o Toquinho (a foto de terno do favicon). O jogador toca para fazer o Toquinho bater as asas (pular), desvia de obstáculos e pega moedinhas que mudam o tamanho dele. O tamanho é a mecânica central: crescer rende mais pontos e deixa o jogo mais difícil, encolher deixa o jogo mais fácil e rende menos.

O tom é o mesmo do resto do site: goofy, cartunesco, piadas de altura e sons de desenho animado.

## 2. Entrada no jogo

- Um botão pequeno "jogar" na tela principal, perto do botão "zipar".
- O clique no botão não pode contar como clique na tela (hoje o `body` avança o nível da foto), então ele precisa de `stopPropagation`.
- O jogo abre por cima da tela principal (overlay em tela cheia, mesmo padrão do easter egg) e tem um botão "voltar" para fechar.
- Ideia opcional: o botão só aparece depois que a foto chegar ao nível 10, como recompensa. Decisão em aberto, ver seção 10.

## 3. Personagem

- Nome: Toquinho.
- Sprite: `apple-touch-icon.png` (180x180), recortado em círculo, com borda dourada igual à do easter egg.
- Desenhado em um canvas com `drawImage`, com rotação conforme a velocidade vertical (sobe inclinado para cima, cai inclinado para baixo).
- Squash e stretch: estica na vertical ao pular e achata ao cair rápido. Reaproveita a ideia do efeito da foto.
- Observação: 180 px é pouco se o Toquinho ficar grande no estágio máximo. Se ficar borrado, pedir uma versão maior da foto original (ver seção 10).

## 4. Mecânica

Tudo em um canvas 2D com resolução lógica fixa de 360x640, escalada para caber na tela com barras nas laterais (letterbox) e respeitando o `devicePixelRatio`.

Controles: toque ou clique em qualquer lugar, tecla Espaço ou seta para cima.

Valores iniciais, todos para ajustar jogando:

| Parâmetro | Valor inicial |
|---|---|
| Gravidade | 1500 px/s² |
| Impulso do pulo | -420 px/s |
| Velocidade máxima de queda | 700 px/s |
| Velocidade dos obstáculos | 140 px/s |
| Abertura entre os obstáculos | 170 px |
| Distância horizontal entre obstáculos | 220 px |
| Diâmetro base do Toquinho | 44 px |

Loop com `requestAnimationFrame` e passo de tempo fixo (por exemplo 1/120 s) para a física ser igual em telas de 60 Hz e 120 Hz. O jogo pausa sozinho quando a aba fica oculta.

Colisão: círculo do Toquinho contra retângulos dos obstáculos, com a hitbox em 80% do raio visual para ser tolerante. Bater no teto, no chão ou em obstáculo termina a partida.

## 5. Obstáculos

Em vez dos canos verdes do jogo original (que são identidade visual de outro jogo), os obstáculos são desenhos próprios que combinam com o tema do site: dois zíperes gigantes, um descendo do teto e outro subindo do chão, com a abertura no meio. Cada zíper é uma coluna de dentes e um puxador na ponta.

A abertura sobe e desce aleatoriamente dentro de uma faixa segura da tela.

## 6. Dinâmica de tamanho

O Toquinho tem 5 estágios de tamanho:

| Estágio | Escala | Multiplicador de pontos |
|---|---|---|
| 0 | 0.6x | x1 |
| 1 | 0.8x | x2 |
| 2 | 1.0x (início) | x3 |
| 3 | 1.25x | x4 |
| 4 | 1.5x | x5 |

O tamanho muda a hitbox e a massa: maior, pula um pouco menos e cai mais rápido (gravidade levemente maior). Menor, flutua mais.

Moedinhas aparecem na abertura entre obstáculos, a cada 2 obstáculos:

- Moeda dourada: sobe um estágio (cresce). Mais pontos, mais difícil.
- Moeda zip (com um zíper desenhado): desce um estágio (encolhe). Menos pontos, mais fácil.
- O sorteio é viesado para o lado oposto ao estágio atual, para o jogo não travar nos extremos.

Pontuação: cada obstáculo passado vale o multiplicador do estágio atual. Pegar moeda dá um bônus fixo pequeno.

Ideias para depois, fora do escopo inicial: moeda que faz o Toquinho virar uma faixa achatada por 3 segundos (mesmo efeito da foto no nível 10) e passa por qualquer abertura, e um estágio secreto 0.3x.

## 7. Telas e fluxo

1. Início: Toquinho parado, flutuando de leve, texto "toque para voar".
2. Jogando: placar no topo, estágio de tamanho indicado por um pequeno medidor.
3. Fim de jogo: pontos, recorde, frase boba aleatória, botões "jogar de novo" e "voltar".

Recorde salvo em `localStorage` (com `try/catch`, como o resto do site), chave `albq-recorde`.

Frases de fim de jogo (exemplos): "tropeçou em si mesmo", "o chão te achou", "toquinho caiu, toquinho chorou".

## 8. Som

Reaproveitar o sintetizador Web Audio que já existe no site, sem arquivos de áudio. Mapa inicial:

| Evento | Som |
|---|---|
| Pular | apito curto ou boing curto, com tom variando |
| Passar obstáculo | plim agudo |
| Moeda dourada | apito deslizante subindo |
| Moeda zip | zíper curto |
| Bater | bonk seguido do trombone triste |
| Novo recorde | fanfarra |

O botão de mudo já existente (`albq-mudo`) vale para o jogo.

## 9. Organização do código

Manter HTML, CSS e JavaScript puros, sem build, como hoje.

- Extrair o sintetizador de som do `index.html` para um arquivo `som.js` compartilhado entre a tela principal e o jogo.
- Colocar o jogo em `jogo.js` (e `jogo.css` se ficar grande).
- Usar scripts clássicos (`<script src>`) e não módulos ES. Módulos não carregam abrindo o `index.html` direto do disco (`file://`), e hoje dá para testar assim.
- Lógica do jogo separada do desenho: funções puras para física e colisão, que podem ser testadas sem canvas.
- Gerador de números aleatórios injetável, para os testes serem repetíveis.

## 10. Decisões em aberto

1. Onde fica o botão "jogar": sempre visível ou liberado ao chegar no nível 10?
2. Existe uma versão maior da foto de terno? Com 180 px o estágio 1.5x pode ficar borrado.
3. Nome do jogo na tela (sugestão: "Toquinho Voador").
4. Obstáculos de zíper estão ok, ou prefere outro tema (pastas, caixas, disquetes)?
5. Moeda zip e moeda dourada com esses efeitos, ou outra regra de tamanho?

## 11. Testes

- Chrome headless (Playwright), como já fazemos: abrir o jogo, pular, bater, conferir pontuação, recorde e telas.
- Testes de física e colisão com o gerador aleatório fixo.
- Passo manual do loop para tirar capturas de tela de cada estado sem depender do relógio.
- Conferir que o clique no botão "jogar" não avança a foto e que o jogo respeita `prefers-reduced-motion` (sem tremores e sem confete).
- Testar no celular real: toque, tela cheia, orientação, som.

## 12. Entregas sugeridas (uma PR cada)

1. PR do som (em andamento).
2. Extrair `som.js`, adicionar o botão "jogar" e o overlay vazio com "voltar".
3. Física, Toquinho, obstáculos de zíper, colisão e fim de jogo.
4. Moedas, estágios de tamanho e pontuação.
5. Sons do jogo, recorde, frases e polimento visual.
