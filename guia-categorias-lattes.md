# Guia de categorias do Lattes

Onde cada tipo de material entra no Currículo Lattes e quais campos o formulário pede.
Caminhos no formato `Menu > Submenu > Item`. **Rótulos a conferir no site na primeira inserção** (ver CLAUDE.md, etapa 5).

## Regras de decisão rápidas

| Material | Categoria |
|---|---|
| Artigo em revista científica (com ISSN), publicado | Produções > Produção bibliográfica > Artigos completos publicados em periódicos |
| Artigo aceito, ainda não publicado | Produções > Produção bibliográfica > Artigos aceitos para publicação |
| Livro inteiro (autora ou organizadora) | Produções > Produção bibliográfica > Livros e capítulos > Livros publicados/organizados ou edições |
| Capítulo em livro | Produções > Produção bibliográfica > Livros e capítulos > Capítulos de livros publicados |
| Texto em jornal, revista não científica, magazine | Produções > Produção bibliográfica > Texto em jornal ou revista (magazine) |
| Trabalho publicado nos anais de um evento | Produções > Produção bibliográfica > Trabalhos publicados em anais de eventos (Natureza: Completo / Resumo expandido / Resumo) |
| Tradução, prefácio, posfácio, partitura | Produções > Produção bibliográfica > (Tradução / Prefácio, posfácio / Partitura musical) |
| Catálogo, texto curatorial, verbete, resenha e outros textos | Produções > Produção bibliográfica > Outras produções bibliográficas |
| Palestra, comunicação oral, pôster apresentado (sem publicação em anais) | Produções > Produção bibliográfica > Apresentação de trabalho e palestra (no menu do site fica na coluna Produção Bibliográfica) |
| Curso / oficina / minicurso que ela **ministrou** (curta duração) | Produções > Produção técnica > Curso de curta duração ministrado |
| Disciplina regular que ela leciona/lecionou numa instituição | Atuação > Atuação profissional > (instituição/vínculo) > Atividades > Ensino |
| Aula como convidada em disciplina de outra pessoa | Apresentação de trabalho e palestra (Natureza: Conferência/palestra ou Outra) |
| Videoaula, apostila, material didático | Produções > Produção técnica > Desenvolvimento de material didático ou instrucional |
| Entrevista, participação em programa de TV/rádio/podcast, mesa-redonda | Produções > Produção técnica > Entrevistas, mesas redondas, programas e comentários na mídia |
| Canal, site, blog, perfil de divulgação | Produções > Produção técnica > Redes sociais, websites e blogs |
| Vídeo como **obra** (videoarte, documentário, curta) | Produções > Produção artística/cultural > Artes visuais (Natureza: Vídeo / Cinema) |
| Obra exposta (pintura, desenho, fotografia, escultura, instalação, gravura) | Produções > Produção artística/cultural > Artes visuais (Natureza conforme a obra) |
| Exposição em que ela **expôs** | Produções > Produção artística/cultural > Artes visuais — uma entrada por obra/conjunto, com o evento "Exposição" e se é individual ou coletiva |
| Exposição que ela **organizou/curou** | Eventos > Organização de eventos, congressos, exposições e feiras (Tipo: Exposição) |
| Espetáculo, performance, música | Produções > Produção artística/cultural > Artes cênicas / Música |
| Outra produção artística (curadoria de mostra de filmes, ação cultural etc.) | Produções > Produção artística/cultural > Outra produção artística/cultural |
| Participou de evento (ouvinte ou apresentando) | Eventos > Participação em eventos, congressos, exposições e feiras |
| Organizou congresso, seminário, mostra | Eventos > Organização de eventos, congressos, exposições e feiras |
| Banca de TCC, mestrado, doutorado, concurso | Bancas > Participação em bancas de trabalhos de conclusão / Participação em bancas de comissões julgadoras |
| Orientação (IC, TCC, mestrado, doutorado) | Orientações > Orientações e supervisões concluídas / em andamento |
| Parecer para revista | Atuação > Revisor de periódico |
| Editora/conselho editorial de revista | Atuação > Membro de corpo editorial |
| Projeto de pesquisa/extensão | Projetos > Projetos de pesquisa / extensão / desenvolvimento |
| Prêmio | Dados gerais > Prêmios e títulos |
| Graduação, especialização, mestrado, doutorado (como aluna) | Formação > Formação acadêmica/titulação |
| Curso livre, extensão, oficina, MBA, certificação feitos como aluna | Formação > Formação complementar |
| Emprego, estágio, bolsa, trabalho autônomo/colaboração numa organização | Atuação > Atuação profissional (ver seção própria abaixo) |
| Newsletter (o veículo inteiro, que ela edita) | Produções > Produção técnica > Redes sociais, websites e blogs |
| Texto de destaque publicado em newsletter | Produções > Produção bibliográfica > Textos em jornais de notícias/revistas (se a newsletter for periódica, com nome e data) ou Outras produções bibliográficas |

### Vídeos de redes sociais e textos de newsletter
- O **canal/perfil** entra uma vez em "Redes sociais, websites e blogs", com período, tema e URL, marcado como divulgação.
- Vídeos **individuais** só entram em separado quando se destacam: série ou vídeo com conteúdo didático estruturado,
  grande alcance, feito em parceria com instituição, ou citado em outro lugar. Esses vão em "Desenvolvimento de material
  didático ou instrucional" (Natureza: Vídeo), marcados como divulgação. Cadastrar todos os posts polui o currículo.
- **Newsletter**: o mesmo critério — o veículo uma vez, e só os textos mais relevantes individualmente.
- Quando houver muitos vídeos/textos, liste-os todos no CSV com `status = sugerido_nao_incluir` para os comuns e
  `pendente` para os destaques, e deixe a usuária decidir.

### Casos que geram mais de uma entrada
- **Certificado de apresentação em congresso**: Participação em eventos (forma: apresentação oral/pôster) **e**, se saiu
  nos anais, Trabalhos publicados em anais; se não saiu nos anais, Apresentação de trabalho e palestra.
- **Exposição coletiva com obra dela que ela também organizou**: Artes visuais (obra) + Organização de eventos.
- **Curso ministrado com material próprio**: Curso de curta duração ministrado + (opcional) Desenvolvimento de material didático.

### Atividades de divulgação
Itens voltados ao público geral (palestras abertas, entrevistas, vídeos de divulgação, exposições) podem ser marcados
como **divulgação científica** no formulário. Marque só quando fizer sentido e anote no CSV (`divulgacao: sim`).

## Campos por formulário

Obrigatórios em **negrito**. Todos aceitam ainda: palavras-chave (até 6), áreas do conhecimento (até 3), setores de
atividade, informações adicionais, idioma, homepage/DOI.

**Artigo em periódico** — **título**, **ano**, **periódico (busca por ISSN ou nome)**, **autores**, volume, fascículo,
página inicial/final, DOI, idioma, meio de divulgação (impresso/meio digital).

**Livro** — **tipo** (publicado / organizado / edição), **título**, **ano**, **editora**, **cidade**, **autores**, ISBN,
nº de páginas, edição, volume.

**Capítulo** — **título do capítulo**, **título do livro**, **ano**, **editora**, **organizadores**, **autores**, ISBN,
páginas, cidade.

**Trabalho em anais** — **natureza** (completo/resumo/resumo expandido), **título**, **ano**, **nome do evento**,
**cidade do evento**, **ano do evento**, **título dos anais**, **autores**, páginas, ISBN/ISSN, editora.

**Texto em jornal/revista** — **título**, **jornal ou revista**, **data**, **autores**, páginas, local.

**Apresentação de trabalho e palestra** — **natureza** (comunicação / conferência ou palestra / congresso / seminário /
simpósio / outra), **título**, **ano**, **nome do evento**, **autores**, cidade, instituição promotora, país.

**Curso de curta duração ministrado** — **nível** (extensão / aperfeiçoamento / especialização / outro), **título**,
**ano**, **duração** (horas/semanas/meses), **instituição promotora**, **autores**, local.

**Material didático** — **natureza** (texto / vídeo / desenho / outra), **título**, **ano**, **autores**, finalidade.

**Entrevistas / mídia** — **natureza** (entrevista / mesa redonda / programa / comentário), **título**, **ano**,
**emissora/meio**, **tema**, **autores**, data, cidade.

**Redes sociais, websites e blogs** (conferido em 2026-11-06; menu Produções > Produção Técnica) — **natureza** (Rede
Social / Forum / Blog / Site), **título**, **ano**, país, idioma, URL, "10 mais relevantes?" (sim/não), "educação e
popularização de C&T?" (sim/não), tema, **participantes** (digitar o nome e escolher na lista: se houver mais de uma
forma de citação, perguntar à usuária qual usar), palavras-chave, áreas, setores, outras informações. Um só
formulário, botão "Salvar". Esperar ~2 s após abrir antes de clicar na natureza, senão o clique se perde.

**Artes visuais** — **natureza** (pintura, desenho, gravura, escultura, fotografia, instalação, cinema, vídeo, outra),
**título**, **ano**, **autores**, **atividade** (exposição individual / coletiva / outra), **evento ou exposição**,
**instituição promotora**, **local** (cidade, país), técnica, dimensões, data de início.

**Participação em eventos** (conferido em 2026-11-06) — **forma de participação** (Convidado / Participante = apresentou
trabalho / Ouvinte), **tipo da apresentação** (select: Pôster/Painel / Apresentação oral / Outras formas; digitar "Oral"
cai em "Outras formas", use as setas), **nome do evento** (texto livre), **ano**, **classificação** (Internacional /
Nacional / Regional / Local), **natureza** (select: Congresso, Encontro, Seminário, Simpósio, Oficina, Outra...),
cidade, país, URL, título da apresentação (só convidado/participante), divulgação C&T. Botão "Salvar".

**Texto em jornal ou revista (magazine)** (conferido em 2026-11-06) — natureza (Jornal de notícias / Revista (Magazine)),
título, ano, país, idioma, **meio de divulgação** (select em minúsculas: "meio digital", "meio magnético", "impresso"...;
digitar "meio d"), URL, título do jornal/revista, ISSN, data de publicação (dd/mm/aaaa, abre calendário: clicar no dia
para fechar), volume, páginas, local, **autores**.

**Organização de eventos** — **tipo** (congresso / exposição / concurso / festival / outro), **título**, **ano**,
**autores (organizadores)**, instituição promotora, local, duração, itinerante (sim/não), catálogo (sim/não).

**Formação acadêmica/titulação** — **nível** (graduação / especialização / mestrado / doutorado / pós-doc etc.),
**instituição**, **curso**, **ano de início**, ano de conclusão ou "em andamento", título do trabalho final,
orientador(a), bolsa (agência).

**Formação complementar** (conferido no site em 2026-11-06) — tela 1: **Nível** (select: Curso de curta duração /
Outros / ...), **Instituição** (lupa: busca na base; se não achar, "Cadastrar nova instituição" pede nome, sigla, país, UF),
**Curso** (lupa: lista os cursos daquela instituição; se não houver, "Cadastrar novo curso" pede nome e área do
conhecimento em árvore), carga horária, **status** (em andamento / concluído / incompleto) → "Avançar". Tela 2: **início
(ano)**, conclusão (ano), bolsa (sim/não + agência), palavras-chave, visibilidade → "Salvar".

**Atuação profissional** — duas camadas:
1. **Instituição** (busca na base do Lattes; se não existir, cadastrar com nome, sigla, país, UF, cidade).
2. **Vínculo** dentro da instituição: **tipo de vínculo** (servidor público / celetista / livre / colaborador /
   bolsista / professor visitante / outro), **enquadramento funcional** (cargo), **mês/ano de início**, mês/ano de fim
   ou "atual", carga horária semanal, dedicação exclusiva (sim/não), outras informações.
3. **Atividades** do vínculo (opcional, uma por tipo/período): Direção e administração (cargo/órgão), Pesquisa e
   desenvolvimento (linha de pesquisa), Ensino (disciplinas), Extensão universitária, Serviços técnicos especializados,
   Treinamentos ministrados, Conselhos/comissões/consultoria, Outras atividades técnico-científicas.

Conferido no site em 2026-11-06: a lista mostra instituições; clicar abre "Vínculos" e "Atividades". **Tipo do vínculo**
é escolhido numa janelinha (lupa) com Servidor público / Celetista / Professor Visitante / Bolsista / Outro (especifique);
com "Outro" o campo vira texto livre (ex.: "Estágio", "Sócia-fundadora", "Pesquisadora colaboradora"). Em universidades o
**enquadramento** também vem de lista (Professor Titular... / Outro (especifique)); em empresas é texto livre (o campo corta
textos longos, ~40 caracteres). Período: mês/ano de início, Atual/Anterior, fim. "Outras informações" é texto livre e
**pode já conter a descrição que a usuária escreveu**: ler antes de alterar um vínculo existente. O site às vezes abre
alertas JavaScript (ao abrir um registro ou confirmar "Outro") que travam o navegador: pedir à usuária para fechar.

Uma mudança de cargo na mesma organização = novo vínculo (ou atualização do enquadramento) na mesma instituição, não uma
nova instituição.

**Disciplina (Atuação > Ensino)** — **nível** (graduação / pós / especialização / extensão), **curso**, **disciplinas**,
**data de início** (mês/ano), data de término.
