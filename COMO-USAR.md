# Como usar o Lattes Filler

1. **Coloque os materiais em `materiais/`**: PDFs, certificados, fotos/prints, listas em Word/Excel/texto.
   Links e DOIs vão em `materiais/links.txt`, um por linha. Pode usar subpastas.
   Para a experiência profissional, ajudam: um currículo antigo, o PDF do LinkedIn ("Salvar como PDF" no perfil),
   declarações e contratos com datas.
2. **Abra uma conversa com o Claude nesta pasta** e diga: *"Processe os materiais novos."*
   Ele lê tudo, classifica nas categorias do Lattes e preenche `revisao/entradas.csv`.
3. **Revise** a tabela que ele mostrar (ou abra o CSV no Excel). Corrija o que precisar e diga quais itens aprovar,
   por exemplo: *"Aprova todos menos o 4; no 7 o ano é 2023."* Itens com `FALTA:` precisam de uma informação sua.
4. **Abra o Chrome e entre no Lattes** (https://lattes.cnpq.br/ > "Atualizar currículo") com seu login gov.br. Diga
   *"Pode inserir no Lattes."* O Claude preenche e salva cada item aprovado, sem duplicar o que já existe, e marca o
   status no CSV.
5. **Envie o currículo ao CNPq você mesma** quando terminar de conferir.

Precisa da extensão Claude in Chrome instalada e conectada. O Claude nunca digita sua senha nem resolve CAPTCHA.
Se não sabe onde algo entra no Lattes, veja `guia-categorias-lattes.md`.
