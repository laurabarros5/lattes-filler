# Lattes Filler — instruções para o Claude

Este projeto preenche o Currículo Lattes (CNPq) da usuária a partir dos materiais que ela coloca em `materiais/`.
O Lattes não tem API de escrita: a inserção é feita preenchendo os formulários do site no Chrome da usuária
(Claude in Chrome, `mcp__claude-in-chrome__*`), com a sessão que ela mesma abriu.

Responda sempre em português.

## Fluxo de trabalho

Siga as etapas na ordem. Não pule a revisão.

### 1. Ler os materiais
- Se `revisao/entradas.csv` ou `materiais/links.txt` não existir, crie a partir do arquivo `.exemplo` da mesma pasta.
  Esses arquivos têm dados pessoais e ficam fora do git: nunca os adicione ao repositório.
- Leia tudo em `materiais/` que ainda não aparece na coluna `origem` de `revisao/entradas.csv`.
  - PDFs/documentos: leia o texto (use a skill `pdf` para PDFs escaneados).
  - Fotos/prints de certificados, cartazes, convites: leia a imagem.
  - Links/DOIs (em `materiais/links.txt` ou dentro de listas): abra a página para extrair os dados; para DOIs, consulte
    `https://api.crossref.org/works/<DOI>` para obter título, autores, periódico, volume, páginas, ISSN e ano.
  - Listas em texto/Word/Excel: cada linha/item vira uma entrada candidata.
- Um arquivo pode gerar várias entradas (ex.: um certificado de evento em que ela apresentou trabalho = participação em
  evento + apresentação de trabalho). Um mesmo item pode aparecer em vários arquivos: junte-os numa entrada só.

### 2. Classificar
- Use `guia-categorias-lattes.md` para escolher a categoria (caminho exato no menu do Lattes) e os campos obrigatórios.
- Quando o material permitir mais de uma categoria, escolha pela regra do guia e explique a escolha em `observacoes`.
- Nunca invente dados. Campo obrigatório sem informação → deixe vazio e escreva `FALTA: <campo>` em `observacoes`.
- Nomes de autores no formato de citação do Lattes (`SOBRENOME, Nome`), na ordem original, separados por ` / ` (nunca `;`, que é o separador do CSV).
- Experiência profissional: monte primeiro a linha do tempo por organização (instituição → vínculos → atividades), a
  partir de currículo, LinkedIn exportado (PDF), contratos, declarações. Datas em mês/ano; sem mês confirmado →
  `FALTA: mês de início/fim`. Na inserção, ao abrir Atuação profissional, compare com os vínculos já cadastrados e
  **atualize** os existentes (ex.: data de término) em vez de criar duplicados; descreva no CSV o que muda
  (`detalhes: acao: atualizar | campo: valor antigo → novo`).
- Para muitos itens do mesmo tipo (vídeos, posts, textos de newsletter), siga a seção "Vídeos de redes sociais e textos de
  newsletter" do guia.

### 3. Revisão pela usuária
- Grave/atualize `revisao/entradas.csv` (separador `;`, UTF-8 com BOM, para abrir certo no Excel). Colunas:
  `id;origem;categoria_lattes;titulo;ano;autores;detalhes;status;observacoes`
  - `categoria_lattes`: caminho do menu, ex.: `Produções > Produção bibliográfica > Artigos completos publicados em periódicos`
  - `detalhes`: demais campos do formulário como `campo: valor | campo: valor`
  - `status`: `pendente` (novo) → `aprovado` (pela usuária) → `inserido` / `atualizado` / `erro` / `ja_existia`;
    `conferir` para itens que ela diz já estarem no Lattes: só comparar e completar, nunca criar novo;
    `sugerido_nao_incluir` para itens que provavelmente não valem entrada própria (ela pode aprovar mesmo assim);
    `descartado` quando ela decide não incluir (fica na planilha só como registro)
- Mostre à usuária um resumo em tabela (id, categoria, título, ano, pendências) e peça que aprove, corrija ou descarte.
  Só itens com `status = aprovado` vão para o Lattes. A aprovação dela no chat também vale: atualize o CSV com ela.

### 4. Inserir no Lattes (Chrome)
- Carregue as ferramentas do Chrome numa única chamada ToolSearch (veja a skill `anthropic-skills:chrome-browser`).
- Abra `https://wwws.cnpq.br/cvlattesweb/pkg_login.prc_form` numa aba nova (ou lattes.cnpq.br > "Atualizar currículo"). **O login (gov.br/CNPq) é sempre feito pela usuária**: nunca
  digite senha, CPF ou código, e não resolva CAPTCHA. Peça que ela entre e avise quando estiver na tela de edição.
- Abas: **nunca feche a primeira aba do grupo do Claude** (a de lattes.cnpq.br). Se ela fechar, o grupo se desfaz e a
  aba do currículo deixa de ser acessível. Abra lattes.cnpq.br > "Atualizar currículo": a aba de edição abre como popup
  e entra sem novo login se a sessão estiver ativa.
- Para ler o currículo atual, abra as listas de cada seção pelo menu da edição. O link público `lattes.cnpq.br/<id>` pede
  CAPTCHA, e o ícone de olho da barra lateral já travou o controle do navegador.
- Para cada entrada aprovada:
  1. Navegue até a categoria e confira se o item já existe na lista (mesmo título/ano). Se existir, marque
     `ja_existia` e não duplique.
  2. Clique em "Incluir novo item", preencha os campos com os dados do CSV. Em artigos com DOI, use a busca por DOI do
     próprio formulário quando ela aparecer e confira os campos que ela preencher.
  3. Marque "Relevância"/"Divulgação científica" só se estiver no CSV.
  4. Antes de salvar, leia o formulário de volta e compare com o CSV. Salve.
  5. Atualize o `status` no CSV na hora (`inserido` ou `erro` + motivo em `observacoes`).
- Se um formulário pedir algo que não está no CSV, pare naquele item, marque `erro` com o campo que falta e siga para o
  próximo. Pergunte à usuária no fim, em lote.
- Se a sessão expirar, peça para ela entrar de novo; não tente fazer login.
- **Não clique em "Enviar"/"Atualizar currículo" ao CNPq** no final: avise que as entradas foram salvas e que o envio é
  feito por ela.

### 5. Manter o guia correto
Os nomes de menus e campos em `guia-categorias-lattes.md` foram escritos de antemão. Na primeira vez que abrir cada
formulário, compare com o site real e corrija o guia (rótulos, campos obrigatórios, opções de "Natureza"/"Tipo").
