# Toquinho: briefing de assets

Documento para quem for criar a arte e os sons (pessoa ou outro agente). O jogo está descrito em `docs/toquinho-game.md`. Aqui só o que importa para produzir e entregar assets.

## 1. Direção de arte

- **Tom:** goofy, cartunesco, olhos esbugalhados, expressões exageradas. Mesmo humor do resto do site.
- **Estilo:** vetor chapado com contorno grosso escuro (3 a 4 px em 360x640), sem degradê, sem sombra suave. Sombra só como forma chapada.
- **Paleta base:** fundo da pasta em tons de papel (#F4EBD0), contorno #2B2118, dourado #F2B705 (moeda grande), prata azulada #9FB8C8 (moeda zip), vermelho #D64545 (perigo). Ajustável, mas sempre poucas cores por sprite (máximo 6).
- **Personagem principal:** o Toquinho é a foto de terno do `apple-touch-icon.png`, recortada em círculo, com borda dourada. Precisa de uma versão maior da foto (ver pendência abaixo).
- **Proibido:** logos de terceiros, ícones de programas de compactação existentes, canos verdes do Flappy Bird original, qualquer personagem protegido. Arte própria.
- **Fotos de pessoas:** só com autorização por escrito da pessoa. Sem isso, usar personagens desenhados.

## 2. Formatos e regras técnicas

| Tipo | Formato | Regra |
|---|---|---|
| Sprites | PNG com transparência, ou SVG | PNG exportado em 2x do tamanho lógico |
| Atlas | 1 PNG por categoria + 1 JSON de posições | máximo 2048x2048 por atlas |
| Fundos | PNG ou WebP, repetíveis na horizontal | altura 640 lógicos (1280 px em 2x) |
| Sons | OGG (principal) e MP3 (reserva) | mono, 44,1 kHz, abaixo de 40 KB cada |
| Textos | JSON `data/textos.pt-BR.json` | sem travessões, tom de brincadeira |

Peso total do primeiro carregamento: abaixo de 1,5 MB. Nada de fonte externa; se precisar de fonte, uma só, embutida e com licença livre.

## 3. Lista de assets

Tamanhos são lógicos (multiplicar por 2 ao exportar).

### 3.1 Toquinho e personagens (um conjunto por personagem)

Cada personagem precisa de: `normal`, `pulo` (subindo), `queda`, `batida` (olhos em espiral) e `feliz` (tela final). 5 quadros, todos com o mesmo ponto central.

| Id | Descrição | Tamanho base |
|---|---|---|
| `toquinho` | foto de terno em círculo dourado | 44x44 |
| `pasta` | pasta com zíper e olhos | 44x44 |
| `disquete` | disquete com cara | 44x44 |
| `meia` | meia com olhos | 44x44 |
| `caixa` | caixa de papelão com cara | 44x44 |
| `sanduiche` | sanduíche com cara | 44x44 |

O jogo escala o sprite pelo estágio de tamanho (0.6x a 1.5x), então o desenho precisa continuar legível aos 26 px.

### 3.2 Obstáculos

| Id | Descrição | Tamanho |
|---|---|---|
| `ziper_dente` | segmento repetível de dentes de zíper | 56x24 |
| `ziper_puxador` | puxador na ponta do zíper | 56x72 |
| `popup` | janelinha "atualização forçada 37%" | 200x120 |
| `disquete_chuva` | disquete pequeno caindo | 24x24 |
| `compactador` | chefão, parede de dentes (versão futura) | 120x640 |

### 3.3 Moedas e power-ups

| Id | Descrição | Tamanho |
|---|---|---|
| `moeda_ouro` | cresce o Toquinho | 28x28, 6 quadros de giro |
| `moeda_zip` | encolhe o Toquinho | 28x28, 6 quadros de giro |
| `pu_achatar` | rolo compressor fofo | 36x36 |
| `pu_mola` | mola com cara | 36x36 |
| `pu_terno` | terno em cabide | 36x36 |
| `pu_camera_lenta` | caracol de óculos | 36x36 |
| `pu_ima` | ímã com bigode | 36x36 |

### 3.4 Cenários (um por mundo)

Cada mundo: fundo distante (rola devagar), plano médio (rola mais rápido) e 3 a 5 enfeites soltos de 40 a 80 px.

| Mundo | Tema | Enfeites |
|---|---|---|
| Downloads | pasta bagunçada | `setup_final_v2.exe`, PDF amassado, barra de progresso |
| Desktop | papel de parede e ícones | ícones tortos, cursor gigante |
| Documentos | folhas voando | clipes, grampeador, carimbo |
| Lixeira | latas e sacos | casca de banana, lata, saco furado |

### 3.5 Interface

Botões (jogar, loja, missões, diário, compartilhar, voltar, mudo), moldura da moeda, medidor de tamanho com 5 marcas, fichas de power-up ativo, moldura do cartão final com cara de arquivo `.zip`. Todos como SVG ou 9-slice.

### 3.6 Sons

O site já sintetiza sons pelo Web Audio (assobio deslizante, apito, boing, bonk, buzina, trombone triste). O jogo reaproveita esses. Sons novos podem ser gravados ou sintetizados, desde que entregues nos formatos acima.

| Id | Quando toca | Referência |
|---|---|---|
| `pulo` | cada toque | assobio curto subindo |
| `moeda_ouro` | pegar moeda grande | "ding" com boing |
| `moeda_zip` | pegar moeda zip | zipper rápido descendo |
| `ziper_passou` | passar por zíper | "tic" seco |
| `batida` | bater | bonk + trombone curto |
| `power_up` | pegar power-up | fanfarra de 3 notas |
| `recorde` | novo recorde | fanfarra longa e boba |
| `popup` | pop-up aparece | "plim" de erro de sistema |

## 4. Convenções de entrega

```
assets/
  personagens/
    toquinho.png  toquinho.json     atlas + posições dos 5 quadros
    pasta.png     pasta.json
  obstaculos/   moedas/   powerups/
  mundos/
    downloads/  fundo.png  meio.png  enfeites.png  enfeites.json
  ui/
  audio/
    pulo.ogg  pulo.mp3  ...
  LICENCAS.md                      origem e licença de cada item
```

- Nomes em minúsculas, sem acento, com `_` entre palavras.
- `LICENCAS.md` lista autor e licença de cada arquivo. Item sem licença clara não entra.
- O JSON do atlas segue o formato `{ "quadros": { "normal": {"x":0,"y":0,"w":88,"h":88} } }` em pixels do PNG (2x).
- Primeiro entregar um personagem completo e um mundo completo para validar o estilo, antes de produzir o resto.

## 5. Ordem de produção sugerida

1. Toquinho (5 quadros) e zíper (dente e puxador): o suficiente para a v0.2.
2. Moedas e mundo 1: v0.3 e v0.5.
3. Demais personagens e loja: v0.4.
4. Power-ups, pop-up, mundo 2: v0.5.
5. Mundos 3 e 4, chefão, cartão final: v0.8 em diante.

## 6. Pendências antes de começar

1. Foto de terno em tamanho maior (pelo menos 512x512), para o estágio 1.5x não ficar borrado.
2. Decidir o estilo: foto recortada sobre cenário desenhado, ou tudo desenhado.
3. Quem produz: pessoa, ilustrador ou outro agente. Se for agente de geração de imagem, validar primeiro um personagem e um zíper.
4. Confirmar que nenhum asset de terceiros será usado sem licença registrada.
