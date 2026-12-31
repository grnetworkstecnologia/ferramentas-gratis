# rustyfiles: o gerenciador de arquivos do vídeo PASTA

<img src="capa.jpg" alt="Capa do vídeo: Seu Windows trava em pasta cheia?" width="300">

Um gerenciador de arquivos gratuito e de código aberto, que pode ser usado no lugar do Explorador de Arquivos do Windows.

### 👉 [Baixar na página oficial](https://github.com/gelenmedya/rustyfiles/releases/latest)

> **Criado por** Özer Güzel ([gelenmedya](https://github.com/gelenmedya)) e colaboradores. Licença MIT.
> Este guia é da GRNetworks. Não fizemos o programa e não temos vínculo com o autor.

## O que ele faz

| Tarefa | Explorador do Windows | rustyfiles |
|---|---|---|
| Copiar 10 mil arquivos pequenos | 17 s | 1 s |
| Abrir uma pasta com 100 mil arquivos | 1,15 s | 0,1 s, com o programa já rodando em segundo plano |

Esses tempos são do [teste do próprio projeto](https://github.com/gelenmedya/rustyfiles#readme), feito no computador do autor. No seu pode ser diferente.

- **Tecla espaço:** mostra o arquivo sem abrir o programa dele.
- **ZIP e outros compactados:** abrem como se fossem uma pasta.
- **Abas e painel duplo:** duas pastas lado a lado na mesma janela.
- **Sem conta e sem anúncio.**

## Como instalar no Windows

O recomendado é o Windows 11. No Windows 10 também roda, mas é menos testado.

1. Abra a [página oficial de downloads](https://github.com/gelenmedya/rustyfiles/releases/latest).
2. Em **Assets**, baixe o arquivo `rustyfiles-win-Setup.exe` (cerca de 50 MB).
3. Leia o aviso sobre antivírus logo abaixo.
4. Abra o arquivo. Se aparecer "O Windows protegeu o computador", o motivo informado pelo autor é que o instalador ainda não tem assinatura digital. Para continuar, clique em **Mais informações** e depois em **Executar assim mesmo**.
5. Pronto. Ele abre sozinho e fica no menu Iniciar. Não pede senha de administrador.

**No Mac ou no Linux:** as duas versões são beta. Veja a [instalação na página oficial](https://github.com/gelenmedya/rustyfiles/blob/main/docs/readme/README.pt-BR.md#instalação).

## ⚠️ O antivírus pode reclamar

O Microsoft Defender e outros antivírus podem marcar o instalador como cavalo de Troia. **O autor diz que é alarme falso**, que enviou os arquivos à Microsoft e que está esperando o certificado para assinar o programa. A explicação completa está [neste tópico](https://github.com/gelenmedya/rustyfiles/issues/1200).

Nós não fizemos uma auditoria do programa. Antes de decidir:

- Confira se você está mesmo em `github.com/gelenmedya/rustyfiles`.
- Veja os relatórios do VirusTotal, que ficam no fim das notas de cada versão.
- **Não desligue o seu antivírus.** Se ficar em dúvida, não instale.
- Em computador do trabalho, fale antes com quem cuida da informática.

## 🚫 Cuidado com site falso

O autor avisa que **rustyfiles.org não é dele** e que esse site distribuía uma cópia com um [minerador de criptomoeda escondido](https://github.com/gelenmedya/rustyfiles/issues/1204). Ele também avisa que ninguém do projeto pede para você colar comando no PowerShell para instalar ou consertar o programa por mensagem ou comentário.

## Como deixar em português

O programa segue o idioma do Windows. Se abrir em outro idioma, escolha **Português (Brasil)** em **Configurações › Sistema** (ou **Settings › System**, em inglês). Boa parte da tradução é feita por máquina, então alguma frase pode soar estranha.

## Por onde começar

1. Abra uma pasta bem cheia, como a de Downloads.
2. Clique em uma foto ou PDF e aperte **espaço**.
3. Abra um arquivo ZIP e veja o conteúdo sem extrair.

## Como desinstalar

Vá em **Configurações do Windows › Aplicativos** e desinstale como qualquer outro programa. Segundo o projeto, tudo o que ele mudou volta para o Explorador de Arquivos.

---

Conferido em 30/12/2026, na versão 1.3.5. A [página oficial](https://github.com/gelenmedya/rustyfiles/blob/main/docs/readme/README.pt-BR.md) sempre tem a informação mais nova.

[Ver todos os guias](../README.md) · [@grnet.works no Instagram](https://www.instagram.com/grnet.works/)
