# Lattes Filler

Instruções para o [Claude Code](https://claude.com/claude-code) preencher o Currículo Lattes a partir dos seus materiais:
certificados, publicações, links, vídeos, exposições e experiência profissional.

O Lattes não tem API de escrita. Por isso, o projeto não é um programa: é um fluxo de trabalho que o Claude segue para
ler os materiais, classificar cada item, pedir a sua aprovação e preencher os formulários no seu Chrome.

## Como funciona

1. Você coloca os materiais em `materiais/`.
2. O Claude classifica tudo e monta `revisao/entradas.csv`.
3. Você revisa e aprova os itens.
4. Você entra no Lattes, e o Claude insere os itens aprovados, conferindo antes se já existem.
5. Você confere o currículo e envia ao CNPq.

O passo a passo está em [COMO-USAR.md](COMO-USAR.md).

## Requisitos

- Claude Code
- Google Chrome com a extensão Claude in Chrome conectada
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
