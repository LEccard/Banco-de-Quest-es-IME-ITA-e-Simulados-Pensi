# Banco de Questões IME, ITA e Simulados Pensi

Site estático (HTML + JSON) para consultar questões de Física por prova, tipo, ano e assunto, e copiar o enunciado em Markdown/LaTeX no formato do painel dastra (HedgeDoc).

## Estrutura

- `index.html`: o site inteiro (sem build).
- `data/assuntos.json`: árvore de assuntos (Física 1 a 4, tópicos e subtópicos).
- `data/provas.json`: lista dos arquivos de questões carregados pelo site.
- `data/<prova>.json`: questões de uma prova. Campos: `id`, `prova`, `ano`, `fase` (Objetiva/Discursiva), `n`, `ass` (lista de `"Tópico|Subtópico"`), `fig` (caminho da figura), `st` (enunciado em Markdown, `{{fig}}` marca a posição da figura), `alts` (alternativas), `g` (índice da correta, 0 = A; `null` se ainda não cadastrado), `gab` (gabarito da discursiva: só a resposta final de cada item, vai para `answer` na lista), `res` (gabarito comentado em Markdown; sai depois de uma linha `---` em "Copiar Texto"). Nas questões Pensi, `orig` é o id da questão de outra prova que foi usada (ou uma lista de ids) e `adapt: true` indica que ela foi adaptada; o site usa isso para mostrar "Já usada" em cima da questão original.
- `figuras/<prova>/`: figuras recortadas dos PDFs.

## Rodar localmente

Qualquer servidor estático serve, por exemplo `python3 -m http.server` na pasta do projeto.
