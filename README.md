# Lattes Filler

Uma aplicação que funciona através do Claude, a IA da Anthropic, para atualizar o Currículo Lattes a partir dos seus
próprios materiais: certificados, publicações, links, vídeos, exposições e experiência profissional.

## O que faz

- Lê PDFs, imagens, links, DOIs e listas, e extrai os dados de cada item.
- Indica em qual categoria do Lattes cada item entra.
- Monta uma planilha para você revisar, com os dados que faltam sinalizados.
- Preenche os formulários do Lattes com os itens que você aprovou.

## Como é feito

O Lattes não tem API pública de escrita. Por isso, o projeto não é um programa tradicional: é um conjunto de instruções
e um guia de categorias que o [Claude Code](https://claude.com/claude-code) segue. O preenchimento acontece no seu
Chrome, pela extensão Claude in Chrome, na sessão em que você já entrou.

## Principais benefícios

- **Menos digitação:** você reúne os materiais, e o Claude preenche os formulários.
- **Ajuda com as categorias:** o guia mostra onde entra cada tipo de produção, inclusive as menos óbvias, como
  newsletters, canais de vídeo e exposições.
- **Menos duplicatas:** antes de inserir, o Claude confere o que já está no currículo.
- **Você no controle:** nada é inserido sem a sua aprovação, e o envio ao CNPq é sempre seu.
- **Histórico organizado:** a planilha registra a origem e a situação de cada item.

## Como começar

Não é preciso saber programar. Em resumo:

1. Instale o aplicativo do Claude e a extensão Claude in Chrome.
2. Baixe este projeto: botão verde **Code** > **Download ZIP**. Depois, extraia a pasta.
3. Coloque seus materiais na pasta `materiais`.
4. No Claude, abra a aba **Code**, escolha a pasta do projeto e escreva: *"Processe os materiais novos."*
5. Revise a lista e aprove os itens.
6. Entre no Lattes pelo Chrome e peça para o Claude inserir os itens aprovados.
7. Confira o currículo e envie ao CNPq.

**[Veja o passo a passo completo para iniciantes](COMO-USAR.md)**, com links de instalação e solução de problemas.

## Requisitos

- Windows ou macOS
- Conta no Claude com plano pago
- Google Chrome com a extensão Claude in Chrome
- Uma conta no Currículo Lattes

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `CLAUDE.md` | Regras que o Claude segue |
| `guia-categorias-lattes.md` | Onde cada tipo de material entra e quais campos o formulário pede |
| `COMO-USAR.md` | Passo a passo para quem usa |
| `materiais/` | Seus arquivos (fora do git) |
| `revisao/` | Planilha de revisão (fora do git) |

## Privacidade e limites

- O `.gitignore` deixa seus materiais e sua planilha fora do repositório. O conteúdo deles é processado pelo Claude.
- O login, o CAPTCHA e o envio final ao CNPq são sempre feitos por você.
- Só parte dos formulários foi conferida no site; no guia, eles estão marcados como "conferido".
- O site do Lattes pode mudar, e avisos dele às vezes travam o controle do navegador.

Projeto independente, sem vínculo com o CNPq.

## Autoria

Criado por **Laura Barros** · [@laurabarros5](https://github.com/laurabarros5)

Distribuído sob a [licença MIT](LICENSE): você pode usar, modificar e compartilhar, mantendo o crédito.
