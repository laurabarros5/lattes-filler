# Como usar o Lattes Filler

Guia para quem nunca usou o Claude Code. Você não precisa saber programar nem usar o terminal: toda a conversa com o
Claude é em português comum.

As instruções deste projeto são para o Claude, não para você. Ele lê o arquivo `CLAUDE.md` sozinho quando você abre a
pasta. Não é preciso copiar, colar nem editar nada.

## Do que você precisa

- Um computador com Windows ou macOS
- Uma conta no Claude com **plano pago** (Pro, Max, Ultra, Team ou Enterprise). Veja os [preços](https://claude.com/pricing).
- O navegador [Google Chrome](https://www.google.com/chrome/)
- Seu acesso ao Currículo Lattes

## Parte 1: preparar o computador (só na primeira vez)

### 1. Instale o aplicativo do Claude

1. Baixe o instalador para [Windows](https://claude.ai/claude-code/desktop-download?platform=win) ou
   [macOS](https://claude.ai/claude-code/desktop-download?platform=mac).
2. Abra o arquivo baixado e siga a instalação.
3. Abra o Claude e entre na sua conta.

O Claude Code já vem dentro do aplicativo, na aba **Code**.

### 2. Instale a extensão do Chrome

1. Abra a página da [extensão Claude in Chrome](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn).
2. Clique em **Usar no Chrome** e confirme.
3. Abra a extensão e entre com a **mesma conta** do aplicativo.

É por ela que o Claude preenche o Lattes.

### 3. Baixe este projeto

1. Na página do projeto no GitHub, clique no botão verde **Code** e depois em **Download ZIP**.
2. Extraia o arquivo. No Windows, clique nele com o botão direito e escolha **Extrair tudo**.
3. Coloque a pasta em um lugar fácil de achar, como **Documentos**.

Confira se, ao abrir a pasta, você vê o arquivo `CLAUDE.md`. Se aparecer só outra pasta, entre nela: é essa que você vai
usar.

## Parte 2: usar

### 4. Coloque seus materiais na pasta `materiais`

Jogue ali o que você tiver:

- publicações, certificados e declarações, em PDF ou Word;
- fotos e prints de certificados, cartazes e convites;
- listas em texto ou Excel;
- para a experiência profissional, um currículo antigo ou documentos com datas.

Não precisa renomear nem separar por tipo. Links e DOIs podem ser colados direto na conversa com o Claude.

### 5. Abra a pasta no Claude

1. No aplicativo, clique na aba **Code**.
2. Abaixo da caixa de mensagem, no primeiro controle, escolha a primeira opção do grupo **Local**.
3. No controle ao lado, clique em **Open folder…** e escolha a pasta do projeto, a que contém o `CLAUDE.md`.

Os nomes dos botões podem mudar conforme a versão e o idioma do aplicativo.

### 6. Peça para o Claude ler os materiais

Escreva na caixa de mensagem e envie:

> Processe os materiais novos.

O Claude pode pedir permissão para ler arquivos, executar comandos ou instalar uma ferramenta auxiliar para abrir PDFs.
Leia cada pedido antes de autorizar.

### 7. Revise a lista

O Claude mostra uma tabela com cada item e a categoria sugerida. Itens com `FALTA:` precisam de uma informação sua.
Responda normalmente, por exemplo:

> Aprovo todos menos o 4. No 7, o ano é 2023.

A mesma lista fica em `revisao/entradas.csv`, que abre no Excel.

### 8. Preencha o Lattes

1. No Chrome, abra o [Lattes](https://lattes.cnpq.br/), clique em **Atualizar currículo** e faça seu login.
2. Volte ao Claude e escreva:

> Já entrei no Lattes. Pode inserir os itens aprovados.

3. Autorize o acesso ao site do CNPq quando o Claude pedir.
4. Deixe o Chrome aberto e não feche as abas que o Claude abriu.

O Claude não digita sua senha nem resolve CAPTCHA.

### 9. Confira e envie

O que o Claude insere fica salvo no Lattes, mas só vai para a versão pública depois do envio. Confira o currículo e
clique em **Enviar** você mesma(o).

## Se algo der errado

| Problema | O que fazer |
|---|---|
| A aba **Code** pede para assinar um plano | O Claude Code precisa de um plano pago |
| O Claude não conhece o projeto | Confira se você abriu a pasta que contém o `CLAUDE.md` |
| O Claude diz que o Chrome não está conectado | Abra o Chrome e entre na extensão com a mesma conta do aplicativo |
| O Lattes parou de responder | Veja se há um aviso aberto na aba do Lattes, feche e avise o Claude |
| O Lattes saiu da sua conta | Entre de novo e peça para o Claude continuar |
| Você parou no meio | Abra a mesma pasta e peça: "Continue de onde paramos". A planilha guarda a situação de cada item |

## Seus dados

Os materiais ficam no seu computador, mas o conteúdo que o Claude lê é enviado à Anthropic para ser processado. Não
coloque na pasta documentos que você não queira compartilhar com o Claude. Se publicar uma cópia deste projeto, não
inclua seus materiais nem a sua planilha.

---

Criado por [Laura Barros](https://github.com/laurabarros5)
