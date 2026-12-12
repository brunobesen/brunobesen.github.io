# Site de Bruno Besen

Feito em Quarto. Toda alteração salva na branch `main` atualiza o site sozinha em cerca de 2 minutos.

## Como atualizar

| Quero... | Edito este arquivo |
|---|---|
| Atualizar publicações | Substituo `refs.bib` pelo .bib exportado do Zotero, do Scholar ou do ORCID |
| Adicionar uma disciplina | Acrescento um bloco em `disciplinas.yml` |
| Adicionar uma palestra | Acrescento um bloco em `palestras.yml` |
| Adicionar um(a) orientando(a) | Acrescento um bloco em `orientacoes.yml` |
| Mostrar Ensino, Palestras ou Orientações no menu | Descomento a linha em `_quarto.yml` |
| Trocar a bio, o cargo ou os links | `index.qmd` |
| Colocar a foto | Envio `images/foto.jpg` e descomento `image:` em `index.qmd` |
| Colocar o CV em PDF | Envio `files/cv.pdf` e descomento o trecho em `cv.qmd` |
| Mudar a cor principal | `_brand.yml` |

Ao editar os `.yml`: use 2 espaços de recuo, datas no formato AAAA-MM-DD e, quando houver dois-pontos no título, coloque o título entre aspas. Depois de preencher o primeiro bloco de um `.yml`, apague a linha `[]`.
