# Como fiz o vídeo da cafeteira em código

<img src="capa.jpg" width="240" alt="Capa do vídeo">

Nada foi filmado. A cafeteira, o fogo, a água e o café são desenhados por um programa, e quem escreveu esse programa foi o Claude, a partir de pedidos em português.

Comece pelo teste rápido. Depois, se quiser um vídeo inteiro, siga as etapas.

## Teste rápido: sua primeira cena 3D

1. Abra o [Claude](https://claude.ai). O computador é melhor que o celular para isso.
2. Copie o pedido abaixo e cole na conversa.
3. Veja a cena na própria conversa ou baixe o arquivo e abra no navegador, com internet.
4. Peça ajustes, um de cada vez.

```text
Crie um arquivo HTML único, com three.js, que mostre uma cafeteira italiana em 3D cortada ao meio, na vertical (1080x1920).

Peças: base com água, funil com pó de café, cano central, parte de cima e tampa. Coloque um fogão com fogo embaixo.

Animação de 12 segundos, em repetição:
1. O fogo acende e o ar preso na base cresce.
2. A pressão empurra a água pelo cano do funil.
3. A água molha o pó, que escurece.
4. O café sai em cima e enche a parte superior.

Estilo: cores vivas, luz quente de cozinha, sombras suaves, câmera se aproximando devagar. Coloque uma legenda curta em cada etapa.

Faça a animação depender só do tempo, com uma função seek(segundos), para eu poder gravar quadro a quadro depois.
```

A primeira versão quase nunca sai perfeita. Bons ajustes para pedir: "a água precisa aparecer mais", "aproxime a câmera do cano", "o café está claro demais".

## As etapas do vídeo completo

### 1. Roteiro antes da imagem

Escolhi uma pergunta só: por que a cafeteira ronca? Dividi a resposta em 11 falas curtas, e cada fala virou uma cena. Os fatos foram conferidos antes de entrar no texto.

### 2. Voz

A narração é a minha voz, clonada com a minha autorização por um programa gratuito, o VoxCPM2, rodando no meu computador. Você também pode gravar no celular. Clone só a sua voz ou a de quem autorizou.

### 3. Cenas em 3D

O Claude escreveu as peças, as luzes e os movimentos em JavaScript, com a biblioteca gratuita [three.js](https://threejs.org). O tempo de cada palavra da narração define quando cada coisa acontece na tela.

### 4. Conferir em fotos

Antes de gerar o vídeo todo, tire fotos de vários momentos e corrija o que estiver estranho. É muito mais rápido do que refazer o vídeo inteiro.

### 5. Trilha e efeitos

A música, as bolhas e o chiado também saíram de código, em Python.

### 6. Montagem

Um navegador sem janela ([Puppeteer](https://pptr.dev)) fotografa a cena 30 vezes por segundo. O [FFmpeg](https://ffmpeg.org) junta as fotos com o som. Foram 1.274 imagens para 42 segundos.

**Para o vídeo completo**, use uma ferramenta que mexa nos arquivos do seu computador, como o [Claude Code](https://claude.com/product/claude-code). Ele é pago. As outras ferramentas citadas aqui são gratuitas. Não é um botão: conte com várias rodadas de ajuste.

## E a cafeteira de verdade?

- O ronco no fim é vapor subindo junto com a água. Roncou, tire do fogo.
- A válvula do lado solta a pressão se o café entope. O calcário da água pode travar essa peça, então confira a sua.
- No vídeo as cores e o corte são ilustrativos. Para usar e limpar, siga o manual da sua marca.

Fontes: [manual da Bialetti Moka Express, em inglês](https://cdn.shopify.com/s/files/1/1656/1527/files/Bialetti_Moka_Express_User_Guide.pdf), [Wikipédia, em inglês](https://en.wikipedia.org/wiki/Moka_pot), e o estudo de Navarini e outros (2009), que chama o final do preparo de fase "stromboliana", nome de um tipo de erupção de vulcão.

Guia da GRNetworks. Não temos vínculo com a Anthropic, que faz o Claude, nem com a Bialetti.
[@grnet.works no Instagram](https://www.instagram.com/grnet.works/)

[Voltar para todos os guias](../README.md)
