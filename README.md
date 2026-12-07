# Blog Djonatan — conteúdo

Os artigos do blog [blog.djonatan.online](https://blog.djonatan.online) vivem aqui, em
`articles.json`. O blog carrega este ficheiro em runtime a partir do URL raw do GitHub,
por isso **publicar um artigo novo não precisa de republicar o site nem de aprovar
nada no Cloudflare** — basta atualizar este ficheiro.

## Como adicionar um artigo novo

1. Edita `articles.json` e adiciona o novo objeto no início do array `articles`
   (o primeiro artigo da lista é o destaque).
2. Campos de cada artigo (iguais aos que o blog já usava):
   `id`, `cat`, `title`, `dek`, `desc` (meta description), `date`
   (ex.: "7 de dezembro de 2026"), `read` (ex.: "6 min"), `img` (caminho do
   asset no site, ex.: `assets/logo-*.png`), `alt`, `sourceName`, `sourceUrl`,
   `body` (array de strings HTML: `<p>`, `<h2>`, `<h3>`, `<code>`…).
3. Se for uma notícia curta para o "Radar rápido", adiciona também um item ao
   array `radar` (`url`, `title`, `text`) e remove o mais antigo.
4. Atualiza o campo `updated` no topo do ficheiro.
5. Faz commit para o branch `main`. O blog passa a mostrar o artigo novo
   automaticamente (sem cache agressiva: o fetch usa `cache: "no-store"`).

## Ficheiros

- `articles.json` — os 15 artigos atuais + Radar rápido.
- `sitemap.xml` — página inicial + 1 URL por artigo
  (`https://blog.djonatan.online/#<id>`). Manter atualizado quando um artigo
  novo for adicionado.
