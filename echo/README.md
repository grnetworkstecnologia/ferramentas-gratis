# Como colocar o Claude numa Echo antiga

<img src="capa.jpg" width="240" alt="Capa do vídeo">

A caixinha continua ouvindo e falando. Quem recebe o que você diz passa a ser o Home Assistant, um programa grátis de casa inteligente, e ele pode usar o Claude para responder.

**Leia antes de mexer.** A instalação desbloqueia o aparelho e pode inutilizá-lo de vez. O próprio autor avisa que o código foi escrito com IA, não passou por auditoria e foi testado em uma unidade de cada modelo, sem garantia nem suporte. Use só uma Echo sua, que você aceita perder.

## 1. Veja se o seu modelo serve

Procure o código do modelo na etiqueta do aparelho. O nome sozinho não basta.

### Entram pelo cabo micro-USB, sem solda

- Echo Dot 2ª geração (RS03QR)
- Echo Show 5 1ª geração (H23K37) e 2ª geração (C76N8S)
- Echo Show 8 1ª geração (C7H6N3) e 2ª geração (A8H3N2)
- Echo Input (C1125P), que não tem alto-falante próprio

### Precisam ser abertas

- Echo Dot 3ª geração de 2018 (D9N29T): fios encostados na placa
- Echo Dot 4ª geração (B7W64E): com solda
- Echo 2ª geração (XC56PY) e 4ª geração (L4S3RE): com solda

### Não servem ou ainda estão em teste

- Echo Dot 3 de 2019 e 2020 (C78MP8) e com relógio (36EBT3): não funcionam
- Echo Dot 5ª geração: a instalação guiada ainda não foi testada num aparelho real

A lista muda. Confira a [tabela atual do projeto](https://github.com/Gamer92000/echo-dot-assist#supported-echos) antes de começar.

## 2. Separe o que vai precisar

- A Echo compatível, **sem atualizar**. Não configure pelo aplicativo da Alexa e deixe fora do Wi-Fi: atualizações podem fechar a porta do desbloqueio.
- Um computador com Linux de verdade. Mac e máquina virtual não servem para desbloquear. Um pen drive com Linux funciona. Windows só serve se a Echo já estiver desbloqueada.
- [Home Assistant](https://www.home-assistant.io/installation/) 2026.8 ou mais novo, ligado o tempo todo.
- Uma chave de API da Anthropic, para usar o Claude. O uso é cobrado à parte.

## 3. Deixe o Claude funcionando primeiro

Faça esta parte antes de tocar na Echo. Se não der certo, você não arriscou nada.

1. Instale o Home Assistant e cadastre suas luzes, TV e cortinas.
2. Crie a chave no [painel da Anthropic](https://platform.claude.com) e coloque um limite de gasto.
3. No Home Assistant, abra Configurações, Dispositivos e serviços, e adicione a integração [Anthropic](https://www.home-assistant.io/integrations/anthropic/).
4. Em Configurações, Assistentes de voz, escolha o Claude como agente de conversa, e defina quem transcreve e quem fala em português.
5. Teste pelo aplicativo: peça para acender uma luz.

## 4. Instale na Echo

1. Abra a página do seu modelo no projeto e leia inteira. Cada modelo pede uma versão exata do sistema.
2. Baixe o [echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist) no computador com Linux.
3. Na pasta do projeto, rode **scripts/setup.sh**. Ele confere o que falta e guia as etapas. Tudo que está na Echo é apagado.
4. Na hora do desbloqueio, siga o tutorial que o instalador indicar. Essa parte é manual.
5. No fim, a Echo aparece no Home Assistant. Escolha o assistente que você criou.

## Ficou em dúvida? Peça ajuda ao Claude

Copie, preencha o modelo e cole no Claude.

```text
Quero instalar o projeto https://github.com/Gamer92000/echo-dot-assist numa Echo antiga. Sou iniciante.

Modelo na etiqueta: [ESCREVA AQUI]
Meu computador: [ESCREVA AQUI]

Antes de qualquer comando:
1. Leia a página do projeto e a página do meu modelo.
2. Diga se o meu aparelho é compatível e mostre onde isso está escrito.
3. Liste o que preciso ter e os riscos do meu modelo.

Se for compatível, me guie uma etapa por vez, em português, e espere eu confirmar antes da próxima. Se não tiver certeza de algo, avise em vez de supor.
```

## Cuidado com portas e alarmes

No vídeo eu pergunto se você deixaria o Claude abrir a porta. Minha sugestão: comece por luz e TV. No Home Assistant você escolhe quais aparelhos a voz pode controlar, então deixe fechaduras e alarmes de fora.

Guia da GRNetworks. O projeto é de Gamer92000, com licença MIT, e o desbloqueio vem do trabalho de [R0rt1z2](https://github.com/R0rt1z2). Não temos vínculo com eles, com a Amazon, a Anthropic ou o Home Assistant. Dados conferidos em 01/01/2027.
[@grnet.works no Instagram](https://www.instagram.com/grnet.works/)

[Voltar para todos os guias](../README.md)
