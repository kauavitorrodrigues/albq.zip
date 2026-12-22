# Toquinho: Escape do Zip (spec v2)

Status: rascunho para discutir. Implementar só depois que a PR do som (`feat/sound-and-fun-icons`) for mergeada.
Documento irmão: `docs/toquinho-assets.md` (briefing para quem for criar os assets).

## 1. Ideia em uma frase

O Toquinho é um arquivo preso dentro de um zip. Ele precisa voar pelos zíperes de cada pasta para escapar antes de ser compactado de vez. Um toque faz ele bater as asas, o tamanho dele muda a cada moeda, e cada partida dura de 30 a 60 segundos.

Tom: goofy, cartunesco, piadas de altura e sons de desenho animado, igual ao resto do site.

## 2. Princípios de design

1. **Mais uma tentativa.** Morrer e recomeçar em menos de 1 segundo, sem menus no meio. O Crossy Road foi inspirado justamente no "one more go" do Flappy Bird.
2. **Um toque, celular primeiro.** Tudo jogável com um dedo, em tela vertical. Desktop é bônus (Espaço e clique).
3. **Progresso sempre.** Toda partida rende algo (moedas, progresso de missão), mesmo quando o recorde não melhora.
4. **Monetização justa ou nenhuma.** Só cosméticos e atalhos com preço claro. Nada de caixa surpresa paga (ver seção 11).
5. **Conteúdo em dados, não em código.** Personagens, power-ups, missões e mundos moram em arquivos JSON, para outro agente ou pessoa adicionar conteúdo sem mexer na lógica.
6. **Determinístico.** Mesma seed e mesmos toques geram a mesma partida. Isso habilita desafio diário, fantasma e ranking confiável.

## 3. Os dois ciclos do jogo

**Ciclo de partida (30 a 60 s):** tocar, voar, passar zíperes, pegar moedas, bater, ver resultado, tocar de novo.

**Ciclo de meta (dias):** moedas compram personagens e cosméticos, missões dão moedas e objetivos, o desafio diário traz o jogador de volta, o ranking e o fantasma dão motivo para competir com os amigos.

## 4. Mecânicas da partida

Canvas 2D com resolução lógica 360x640, escalada com letterbox e respeitando o `devicePixelRatio` (limitado a 2 para poupar bateria).

### 4.1 Controle e física

| Parâmetro | Valor inicial |
|---|---|
| Passo da simulação | 1/120 s (fixo) |
| Gravidade | 1500 px/s² |
| Impulso do pulo | -420 px/s |
| Velocidade máxima de queda | 700 px/s |
| Velocidade de rolagem | 140 px/s (sobe aos poucos, até 190) |
| Abertura do zíper | 170 px |
| Distância entre zíperes | 220 px |
| Diâmetro base do Toquinho | 44 px |

Todos os valores ficam em `data/fisica.json` para ajustar sem mexer em código. Colisão: círculo do Toquinho (80% do raio visual, para ser tolerante) contra retângulos.

### 4.2 Obstáculos: zíperes

Um par de zíperes gigantes, um do teto e outro do chão, com a abertura no meio. Cada zíper é uma coluna de dentes com um puxador na ponta. A posição da abertura é sorteada dentro de uma faixa segura. A rolagem é medida em distância, não em tempo, para a geração do cenário ser idêntica em qualquer tela.

### 4.3 Tamanho

Cinco estágios (0.6x, 0.8x, 1.0x, 1.25x, 1.5x). O estágio muda hitbox, gravidade (maior cai mais rápido) e o multiplicador de pontos (x1 a x5).

- Moeda dourada: sobe um estágio.
- Moeda zip: desce um estágio.
- O sorteio é viesado para o lado oposto do estágio atual, para o jogo não travar nos extremos.
- Estágio máximo com 5 zíperes seguidos dá o bônus "Gigante".

### 4.4 Power-ups

Aparecem como fichas flutuantes entre zíperes. Referência: o Jetpack Joyride tem quatro (moedas, impulso invencível, escudo e câmera lenta).

| Power-up | Efeito | Duração |
|---|---|---|
| Achatar | Vira uma faixa fina e passa por qualquer fresta | 3 s |
| Mola | Pulo bem mais forte, para sair de enrascada | 1 uso |
| Terno blindado | Absorve uma batida | até bater |
| Câmera lenta | Tudo a 60% da velocidade | 4 s |
| Ímã | Atrai moedas próximas | 6 s |

Cada power-up tem nível (1 a 3) que aumenta a duração, comprado com moedas.

### 4.5 Perigos extras (a partir do mundo 2)

- **Pop-up de atualização:** janelinha "atualização forçada 37%" que tapa um pedaço da tela por 2 s. Não colide, só atrapalha a visão.
- **Chuva de disquetes:** objetos pequenos caindo em diagonal.
- **Pressão do zip:** de tempos em tempos o teto e o chão se aproximam por alguns segundos (a abertura diminui), é a "compactação" de verdade.

### 4.6 Mundos

| Mundo | Zíperes | Visual | Novidade |
|---|---|---|---|
| 1. Downloads | 0 a 24 | pasta bagunçada | tutorial implícito |
| 2. Desktop | 25 a 49 | ícones e papel de parede | pop-ups |
| 3. Documentos | 50 a 74 | papéis voando | chuva de disquetes |
| 4. Lixeira | 75 a 99 | latas e sacos | pressão do zip |
| Infinito | 100 em diante | mistura de tudo | dificuldade sobe devagar |

Chefão (versão futura): o Compactador Supremo, um segmento de 15 s com uma parede de dentes fechando pela esquerda.

## 5. Meta-jogo

### 5.1 Moedas e loja

Moedas vêm de jogar (moedas pegas na partida, bônus de missão, bônus do diário). Loja: personagens, power-ups por nível, cosméticos (rastro, borda, chapéu). Tudo com preço fixo e visível. O Crossy Road vende só cosméticos, sem vantagem no jogo, e os mesmos itens saem com moedas ganhas jogando.

### 5.2 Personagens

Cada personagem muda aparência e tem uma "mania" leve (nunca vantagem enorme):

| Personagem | Mania |
|---|---|
| Toquinho (terno) | padrão, sem bônus |
| Pasta com zíper | começa com 1 escudo a cada 20 zíperes |
| Disquete | moedas valem +1 |
| Meia | pulo um pouco mais baixo, passa mais "flutuando" |
| Caixa | maior, mas ganha pontos em dobro no estágio máximo |
| Sanduíche | power-ups duram 20% mais |

Os desenhos ainda precisam ser criados (ver `docs/toquinho-assets.md`). Personagens com foto de pessoa só com autorização da pessoa (ver seção 11).

### 5.3 Missões

Três ativas por vez, trocadas ao completar. Boa parte é acumulativa ("passe 100 zíperes no total"), assim sempre dá para avançar jogando de novo. Exemplos: passar 10 zíperes sendo pequeno; pegar 5 moedas zip em uma partida; bater no teto de propósito 3 vezes; terminar uma partida sem pegar moeda nenhuma.

### 5.4 Desafio diário

Uma seed por dia (derivada da data em UTC-3, igual para todos), mesmo mundo, mesmos zíperes. Quem quiser joga quantas vezes quiser, vale o melhor resultado do dia. Resultado compartilhável em texto, sem servidor, no estilo do Wordle:

```
Toquinho Escape do Zip 21/12
37 zíperes | tamanho final 1.5x
[barra de progresso em texto]
albq.zip
```

### 5.5 Fantasma

Corre contra a gravação de outra partida. A gravação é só a seed mais a lista dos quadros em que houve toque (menos de 1 KB). Como a simulação é determinística, ela reproduz idêntica em qualquer aparelho.

### 5.6 Cartão final

Ao morrer, uma tela com um "arquivo" `toquinho_37pts.zip` com tamanho fingido em KB, frase boba e botão de compartilhar (imagem gerada no canvas). O botão de compartilhar aparece em destaque quando bate um novo recorde, que é quando a pessoa está feliz.

## 6. Telas e fluxo

```
Tela zip (index) -> botão jogar -> [Início] -> [Jogando] -> [Cartão final]
                                      |            ^              |
                                      v            |              v
                                   [Loja] [Missões]          jogar de novo (toque)
```

- **Início:** Toquinho flutuando, recorde, moedas, botões Loja, Missões, Diário.
- **Jogando:** placar no topo, medidor de tamanho, ficha de power-up ativo.
- **Cartão final:** pontos, recorde, moedas ganhas, missão em progresso, compartilhar.
- Botão "voltar" sempre acessível para fechar o jogo e voltar à tela do zip.
- O botão "jogar" usa `stopPropagation`, porque hoje qualquer clique na tela da foto avança o nível.

## 7. Arquitetura técnica

HTML, CSS e JavaScript puros, sem build, scripts clássicos (módulos ES não carregam abrindo o arquivo do disco). Um único objeto global `Toquinho` como namespace.

```
index.html                 tela do zip (já existe)
src/
  som.js                   sintetizador Web Audio (extraído do index)
  jogo/
    main.js                entrada, telas, ciclo de vida
    loop.js                passo fixo + interpolação de desenho
    rng.js                 gerador com seed (mulberry32), um fluxo por assunto
    fisica.js              integração, gravidade, tamanho
    colisao.js             círculo x retângulo
    mundo.js               geração de zíperes, moedas e perigos
    entidades.js           Toquinho, zíper, moeda, power-up
    render.js              desenho no canvas e atlas de sprites
    ui.js                  telas HTML por cima do canvas
    save.js                persistência com versão de esquema
    missoes.js             regras e progresso
    loja.js                preços e compras
    replay.js              gravar e reproduzir partidas
data/
  fisica.json  personagens.json  powerups.json  missoes.json  mundos.json
  textos.pt-BR.json        todas as frases do jogo
assets/                    ver docs/toquinho-assets.md
tests/                     Playwright e testes de lógica pura
```

### 7.1 Determinismo

- Passo fixo de 1/120 s. O desenho interpola, a lógica não.
- Geração por distância, não por tempo.
- Fluxos de RNG separados: um para o layout dos zíperes, outro para moedas e power-ups, outro para efeitos visuais. Assim, pegar um power-up não muda o desenho dos zíperes seguintes.
- Replay = `{versao, seed, quadrosDeToque[]}`. A versão do jogo entra para invalidar gravações de regras antigas.

### 7.2 Dados em JSON (exemplo)

```json
{
  "id": "disquete",
  "nome": "Disquete",
  "sprite": "char_disquete",
  "preco": 300,
  "mania": { "tipo": "moedaExtra", "valor": 1 },
  "frase": "guardou 1,44 MB de rancor"
}
```

```json
{
  "id": "m_zip_pequeno",
  "texto": "Passe {n} zíperes sendo pequeno",
  "metrica": "zipersNoEstagioMenorOuIgual1",
  "meta": 10,
  "acumulativa": false,
  "recompensa": 40
}
```

### 7.3 Persistência

`localStorage`, chave `albq-save`, com `try/catch` e campo `versao` para migração:

```json
{ "versao": 1, "moedas": 0, "recorde": 0, "personagemAtivo": "toquinho",
  "desbloqueados": ["toquinho"], "missoes": {}, "estatisticas": {}, "ultimoDiario": null }
```

A chave `albq-mudo` já existe e vale para o jogo.

### 7.4 Desempenho (orçamento)

- 60 fps em celular intermediário, sem alocação de objetos dentro do loop.
- Código do jogo abaixo de 150 KB; assets do primeiro carregamento abaixo de 1,5 MB.
- Pausa automática quando a aba fica oculta; respeita `prefers-reduced-motion` (sem tremida de tela e sem confete).
- Instalável como PWA e jogável offline (manifest + service worker), a partir da v0.8.

### 7.5 Backend (a partir da v0.7)

Cloudflare Workers + D1, sem contas de usuário (apelido de até 12 caracteres e um id aleatório do aparelho).

| Rota | Função |
|---|---|
| `GET /api/diario` | seed e data do dia |
| `POST /api/score` | recebe `{apelido, seed, quadros[], versao}`, valida e grava |
| `GET /api/ranking?dia=` | top 50 do dia e do geral |
| `GET /api/fantasma?dia=&pos=` | gravação de outra partida |

Validação: o servidor reexecuta a simulação com a seed e os toques e só aceita o placar se bater. Como a lógica é pura e determinística, o mesmo código roda no navegador e no Worker. Ponto a medir: o plano grátis dos Workers limita o tempo de CPU por requisição a 10 ms, então precisa testar se reexecutar uma partida de 60 s cabe; se não couber, validar só placares acima de um limiar ou por amostragem.

Limites do plano grátis (conferidos em dez/2026): Workers com 100 mil requisições por dia e D1 com 500 MB por banco; desde 1º de setembro de 2026 o D1 grátis recusa consultas ao passar do limite diário de leituras ou escritas.

## 8. Testes

- **Lógica pura** (física, colisão, RNG, missões, loja) com testes sem navegador.
- **Replay de regressão:** gravações guardadas que precisam dar sempre o mesmo placar.
- **Playwright (Chrome headless):** fluxo completo (abrir, jogar, bater, recorde, compartilhar), loop com passo manual para capturas de tela de cada estado.
- **Celular real:** toque, orientação, som, bateria, instalação como PWA.
- **Acessibilidade:** `prefers-reduced-motion`, contraste dos textos, botão de mudo.

## 9. Roadmap por versão (uma PR por item)

| Versão | Entrega | Critério de pronto |
|---|---|---|
| 0.1 | Extrair `som.js`; botão jogar; overlay; Toquinho cai e pula (placeholders) | 60 fps, toque funciona, voltar fecha |
| 0.2 | Zíperes, colisão, fim de jogo, recorde, recomeço rápido | recomeço em menos de 1 s |
| 0.3 | Tamanho e moedas, pontos, sons do jogo | 5 estágios jogáveis e balanceados |
| 0.4 | Missões, loja, personagens, persistência | comprar e equipar funciona após recarregar |
| 0.5 | Power-ups e mundos 1 e 2, pop-ups | dificuldade progressiva sem picos |
| 0.6 | Desafio diário, cartão final e compartilhar | mesma seed em dois aparelhos dá o mesmo jogo |
| 0.7 | Backend: ranking e fantasma | placar inválido é recusado |
| 0.8 | PWA, mundos 3 e 4, polimento | instala e funciona offline |
| 1.0 | Revisão de equilíbrio, assets finais | lista de verificação da seção 8 |

## 10. Monetização: avaliação honesta

Vender dentro do jogo tem pouca chance de render muito, porque o público inicial é um grupo de amigos. O valor realista de um projeto de fim de semana é aprendizado e algo bom de mostrar. Por isso, nada de monetização no caminho crítico. Hipóteses baratas para testar depois da v0.6, com critério de parada:

1. **Link personalizado:** a pessoa sobe uma foto e recebe um link do jogo com ela como personagem; versão grátis com marca d'água, paga (Pix, valor a testar) sem marca e com ranking do grupo.
2. **Pacotes de personagens cosméticos** por Pix.
3. **Mini-game de marca** para pequenos negócios, com logo do cliente e captura de contato (ligado à Kaoro).

Critério de parada sugerido: se, com cerca de 20 pessoas convidadas, menos de 3 jogarem 3 vezes ou mais, ou ninguém pagar numa pré-venda manual no grupo, a monetização sai do roadmap e o projeto fica como diversão.

## 11. Cuidados legais e de produto

- **Loot boxes:** o ECA Digital (Lei 15.211/2025, em vigor desde 17/03/2026) veda caixas de recompensa em jogos direcionados a menores ou acessíveis por eles. Regra do projeto: itens com preço e efeito claros, sem sorteio pago. Sem chat entre jogadores.
- **Fotos de pessoas:** direito de imagem exige autorização individualizada; foto publicada pela própria pessoa não autoriza uso comercial por terceiros. No jogo, personagens com foto só com autorização escrita da pessoa, e qualquer recurso de upload precisa de aviso, checkbox de autorização e forma de remover o link.
- **Piadas de altura:** manter no tom de brincadeira entre amigos e fora do alcance de busca e do material de divulgação.
- **Marcas:** nada de logos, canos verdes do Flappy Bird original ou ícones de programas de compactação existentes; arte própria.
- Este texto não substitui orientação jurídica.

## 12. Decisões em aberto

1. O botão "jogar" fica sempre visível ou só aparece no nível 10 da foto?
2. Existe versão maior da foto de terno? O `apple-touch-icon.png` tem 180 px, pouco para o estágio 1.5x.
3. Nome final do jogo na tela (sugestão: "Toquinho: Escape do Zip").
4. Estilo de arte: recorte de foto colado em cenário desenhado (proposta do briefing de assets) ou tudo desenhado?
5. Quem cria os assets e em que formato entrega (ver `docs/toquinho-assets.md`).
6. Quando e se entra a monetização (seção 10).

## 13. Referências

- Crossy Road (monetização justa, cosméticos): https://toucharcade.com/?p=163371 e https://www.pocketgamer.biz/crossy-road-3-million-unity-ads/
- Crossy Road, inspiração no "one more go" do Flappy Bird: https://gamedeveloper.com/business/how-i-crossy-road-i-made-1-million-from-video-ads
- Crossy Road, botões de compartilhar só em novo recorde: https://medium.com/kennethlng/10-million-in-3-months-the-crossy-road-phenomenon-db475e2dbf74
- Jetpack Joyride, power-ups: https://halfbrick.helpshift.com/hc/en/4-jetpack-joyride/faq/706-how-do-i-upgrade-power-ups-1692683521/
- Jetpack Joyride, missões acumulativas: https://gamedeveloper.com/design/enjoyride
- Desafio diário com seed compartilhada: https://gamedeveloper.com/design/the-24-hour-ticket-examining-daily-runs-
- Resultado compartilhável em texto (Wordle): https://dev.to/nikhil_657d136fec04f0e0b2/building-a-daily-puzzle-site-what-the-tech-stack-actually-looks-like-1hfj
- ECA Digital e loot boxes: https://www.congressoemfoco.com.br/noticia/117235/eca-digital-entra-em-vigor-o-que-muda-com-a-nova-lei e https://www.mattosfilho.com.br/unico/eca-digital-na-pratica/
- Limites do Cloudflare Workers e D1: https://developers.cloudflare.com/workers/platform/limits e https://developers.cloudflare.com/d1/platform/limits/
- Direito de imagem e autorização individualizada: https://www.galiciaeducacao.com.br/blog/responsabilidade-civil-pela-divulgacao-indevida-de-imagens/
