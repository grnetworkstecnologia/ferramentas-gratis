# Claude no seu LinkedIn: os 11 comandos

<img src="capa.jpg" width="240" alt="Capa do vídeo">

O projeto é gratuito, de código aberto, criado por Jake Schincariol. Ele escreve e organiza. Quem confere e publica é você.

## Do que você precisa

Do [Claude Code](https://claude.com/claude-code) instalado no computador. Os comandos são gratuitos, mas o Claude Code pede um plano pago ou créditos da Anthropic.

## 1. Instale

Abra o Claude Code e cole:

```text
https://github.com/Jakeschincariol/linkedin-agent-skill

Instale essas skills na minha pasta ~/.claude/skills e confirme que o /li-post funciona.
```

Se preferir pelo terminal, no Mac ou Linux:

```text
git clone https://github.com/Jakeschincariol/linkedin-agent-skill.git
mkdir -p ~/.claude/skills
cp -r linkedin-agent-skill/skills/li-* ~/.claude/skills/
```

## 2. Coloque em português

O projeto original limpa palavras em inglês. Fizemos uma [lista em português](slop.json), com 140 palavras e frases batidas. Cole no Claude Code:

```text
Baixe https://grnetworkstecnologia.cloud/linkedin/slop.json e coloque no lugar do arquivo ~/.claude/skills/li-human/slop.json, guardando uma cópia do original. Confira antes que o arquivo só tem uma lista de palavras. Daqui para a frente, use todos os comandos /li em português do Brasil.
```

Se uma dessas palavras é sua de verdade, apague da lista.

## 3. Ensine o seu jeito de escrever

Sem isso, o texto sai parecido com o de todo mundo. Cole três posts seus junto com este pedido:

```text
Escreva o meu arquivo ~/.claude/linkedin/voice.md a partir destes três posts meus, em português do Brasil. Não invente nada sobre mim. O que faltar, me pergunte.
```

## 4. Faça o primeiro post

```text
/li-post Quero contar sobre [escreva aqui o que aconteceu, com um detalhe ou número real]. Em português do Brasil.
```

## Os 11 comandos

1. **/li-post**
Escreve o post. Mostra três opções de gancho, tiradas de 21 modelos, e um rascunho completo.
2. **/li-comment**
Sugere comentários para posts de outras pessoas.
3. **/li-reply**
Organiza e responde quem comentou no seu post.
4. **/li-profile**
Dá nota de 0 a 100 para o seu perfil e reescreve o que perdeu ponto.
5. **/li-plan**
Monta a semana: o que postar, quando e com quais 10 pessoas conversar.
6. **/li-human**
Limpa o texto: travessão, palavra batida e caractere invisível.
7. **/li-carousel**
Escreve o carrossel, tela por tela, e prepara o PDF.
8. **/li-repurpose**
Transforma um vídeo, e-mail ou transcrição em uma semana de posts.
9. **/li-dm**
Escreve o convite, a primeira mensagem e dois retornos.
10. **/li-inbox**
Separa a caixa de entrada: cliente, recrutador, colega, pedido e spam.
11. **/li-audit**
Analisa o que você já publicou e mostra o que funcionou.

## Bom saber

- Ele não publica sozinho. Você copia, cola e publica. Automatizar o LinkedIn com robôs é contra as regras da rede e pode restringir a conta.
- A limpeza não garante passar em detector de IA. Ela só tira sinais comuns.
- A nota de “texto humano” do projeto foi feita para o inglês. Em português, ignore a nota e use só a limpeza.
- O perfil e os comentários precisam ser colados por você na conversa.
- Confira nomes, datas e números antes de publicar.

## Não usa o Claude Code?

Abra a [pasta dos comandos](https://github.com/Jakeschincariol/linkedin-agent-skill/tree/main/skills), copie o texto de um arquivo SKILL.md e cole no começo de uma conversa no Claude. Funciona como instrução, mas sem a limpeza automática.

Projeto original: [linkedin-agent-skill](https://github.com/Jakeschincariol/linkedin-agent-skill), licença MIT, © 2026 Jake Schincariol. [Licença](LICENSE.txt). Lista em português feita pela GRNetworks. Não temos vínculo com o autor, a Anthropic nem o LinkedIn.
[@grnet.works no Instagram](https://www.instagram.com/grnet.works/)

[Voltar para todos os guias](../README.md)
