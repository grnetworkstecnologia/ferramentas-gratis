# Download mais rápido: o passo a passo

<img src="capa.jpg" width="240" alt="Capa do vídeo">

São dois caminhos. Comece pelo primeiro: ele não instala nada.

## 1. O truque do Chrome

1. No computador, copie o endereço abaixo e cole na barra do Chrome.
2. Ele abre direto em **Parallel downloading**. Troque **Default** por **Enabled**.
3. Clique em **Relaunch** para reabrir o Chrome. Salve antes o que estiver fazendo.

```text
chrome://flags/#enable-parallel-downloading
```

O Chrome passa a baixar arquivos grandes em alguns pedaços ao mesmo tempo. É uma função experimental: o Google pode mudar ou tirar. Para desfazer, volte para **Default**.

## 2. O aplicativo Prism

É gratuito, de código aberto e sem anúncio. Funciona em Windows, macOS e Linux, e tem interface em português do Brasil.

1. Abra a [página oficial de downloads](https://github.com/FortoGraphy/prism-download-manager/releases/latest).
2. Windows: baixe o arquivo que termina em **x64-setup.exe**.
3. Mac com chip Apple: **aarch64.dmg**. Mac com Intel: **x64.dmg**.
4. Abra o Prism e cole o link do arquivo. Se quiser, instale também a extensão do navegador que o próprio Prism indica.

## Leia antes de instalar

- O instalador não tem assinatura digital. O Windows e o Mac mostram um aviso ao abrir.
- O antivírus Avira já acusou o programa. O autor diz que é [alarme falso](https://github.com/FortoGraphy/prism-download-manager/issues/106). Nós não fizemos uma auditoria de segurança.
- Baixe só pela página oficial. Se o aviso te incomodar, ou se o computador for da empresa, fique só com o truque do Chrome.

## De onde vêm os 4 minutos e os 17 segundos

Do teste publicado pelo próprio Prism: um arquivo de 1 GB, em um servidor de teste que limita cada conexão a 4 MB por segundo. Com uma conexão foram 256 segundos. Com 16 conexões, 16,8 segundos.

No seu caso o ganho depende do site:

- **O site limita cada conexão:** o ganho pode ser grande.
- **Sua internet já está no máximo:** não muda quase nada. Nenhum programa aumenta a velocidade do seu plano.
- **O site não aceita download em pedaços:** também não muda.

## Não está mais rápido?

- Teste com um arquivo grande, acima de 500 MB.
- No Prism, diminua as conexões se o site começar a dar erro.
- Só baixe o que você tem direito de baixar.

Projeto original: [Prism Download Manager](https://github.com/FortoGraphy/prism-download-manager), licença MIT. Não temos vínculo com o autor nem com o Google.
[@grnet.works no Instagram](https://www.instagram.com/grnet.works/)

[Voltar para todos os guias](../README.md)
