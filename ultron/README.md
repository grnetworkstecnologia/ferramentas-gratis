# OpenUltron no seu Windows

<img src="capa.jpg" width="240" alt="Capa do vídeo">

Um assistente de voz de código aberto que atende pelo nome, abre programas e usa o mouse. Este é o caminho mais curto, com uma chave gratuita da NVIDIA.

Abra este guia no computador onde você vai instalar. Precisa de Windows 10 ou 11 e microfone.

## 1. Instale o que ele usa

- [Git](https://git-scm.com/downloads/win), que baixa o projeto.
- [uv](https://docs.astral.sh/uv/getting-started/installation/), que prepara o Python. O projeto pede Python de 3.11 a 3.13.
- [Node.js](https://nodejs.org) 22.22 ou mais novo.

## 2. Baixe o OpenUltron

Abra o Prompt de Comando (tecla Windows, digite **cmd**, Enter) e cole uma linha por vez, esperando cada uma terminar.

```text
git clone https://github.com/codeWithNitish01/OpenUltron.git
cd OpenUltron
uv sync --extra desktop --extra voice --extra ultron-desktop --extra browser
cd frontend
npx -y npm@11.19.0 install
cd ..
```

## 3. Pegue a chave gratuita

1. Entre em [build.nvidia.com](https://build.nvidia.com) e crie a conta gratuita.
2. Procure por **Nemotron** e abra um modelo.
3. Clique em **Get API Key** e copie. Ela começa com **nvapi-**.

A chave é como uma senha: não mostre em vídeo nem mande para ninguém. O uso gratuito tem limite, e a NVIDIA pode mudar as regras.

## 4. Ligue a chave e o português

No mesmo Prompt, cole estas duas linhas. Elas criam a pasta e abrem o arquivo no Bloco de Notas. Se ele perguntar se quer criar o arquivo, clique em Sim.

```text
mkdir "%USERPROFILE%\.openjarvis"
notepad "%USERPROFILE%\.openjarvis\cloud-keys.env"
```

No Bloco de Notas, cole o texto abaixo, troque a segunda linha pela sua chave e salve.

```text
ULTRON_PROVIDER=nvidia
NVIDIA_API_KEY=cole-a-sua-chave-aqui
ULTRON_STT_LANGUAGE=pt
ULTRON_REPLY_LANGUAGE=Brazilian Portuguese
ULTRON_VOICE=pt-BR-AntonioNeural
ULTRON_DESKTOP_STT=small
```

## 5. Ligue o Ultron

1. Abra a pasta OpenUltron e dê dois cliques em **Start Ultron.cmd**.
2. Na primeira vez ele pede três frases curtas para aprender a sua voz.
3. Na tela dele, abra **Settings**, depois **Language you speak**, e escolha **Português (Brasil)**.
4. Diga **Ultron** e faça um pedido simples, como abrir a calculadora.

## Para usar sem internet

Instale o [Ollama](https://ollama.com/download) e baixe um modelo pequeno, de cerca de 2 GB. Ele responde mais devagar e depende da força do seu computador.

```text
ollama pull qwen3.5:2b
```

## Antes de deixar solto

- Ele clica em botões de verdade. Acompanhe as primeiras vezes.
- Para parar na hora, aperte **Esc duas vezes** ou mexa no mouse.
- Ele pede o seu sim antes de enviar, comprar ou apagar. Leia antes de confirmar.
- No Gmail ele lê e prepara rascunhos. A ligação é opcional e usa uma senha de app do Google, nunca a sua senha normal.
- O texto do pedido vai para o modelo de IA que você escolheu. O reconhecimento da sua voz fica no computador.

## E no celular?

Existe uma [versão de teste para Android](https://github.com/codeWithNitish01/OpenUltron/releases/tag/android-v1.0.12-test). Não há versão para iPhone.

## Se algo mudar

O projeto é atualizado com frequência. Vale sempre a [página oficial no GitHub](https://github.com/codeWithNitish01/OpenUltron). Ele foi construído sobre o [OpenJarvis](https://github.com/open-jarvis/OpenJarvis), que nasceu em Stanford.

Guia da GRNetworks. Não temos vínculo com o OpenUltron, o OpenJarvis, Stanford nem a NVIDIA. Este guia segue a documentação oficial de 01/01/2027.
[@grnet.works no Instagram](https://www.instagram.com/grnet.works/)

[Voltar para todos os guias](../README.md)
