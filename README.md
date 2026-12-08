# Portfólio de Fotografia — Pedro Figueira

Site autoral de fotografia desenvolvido com base nas aulas de HTML, CSS e Vibe Coding (Cinema e Audiovisual — ESPM).

## Estrutura do projeto

- `index.html`: página inicial com apresentação (*Sobre mim*), destaque dos 3 ensaios fotográficos e canais rápidos de contato.
- `projetos.html`: galeria completa de ensaios e tabela de ficha técnica.
- `contato.html`: formulário de contato, tipo de ensaio e link direto `mailto:`.
- `404.html`: página amigável de erro com o mesmo cabeçalho, menu e rodapé.
- `style.css`: folha de estilos externa responsiva (Flexbox, CSS Grid, media queries para telas até `700px`, transições em `:hover` e botão fixo *Voltar ao topo* em CSS puro).
- `iscript.js`: aprimoramento opcional para exibir confirmação visual ao enviar o formulário em `contato.html`.
- `favicon.svg`: ícone vetorial do portfólio.
- Arquivos de imagem usados pelas páginas ficam na raiz do repositório, ao lado dos arquivos HTML, para corresponder aos caminhos publicados no GitHub Pages.

## Como adicionar suas fotografias

Coloque suas fotografias na raiz do repositório e use caminhos relativos nos atributos `src` das páginas HTML. Prefira nomes em minúsculas, sem espaços nem acentos (e arquivos `.jpg` otimizados com menos de 500 KB):

1. `retrato-fotografo.jpg` — retrato de apresentação em `index.html`
2. `noite-urbana.jpg` — fotografia da série *Silêncio no Asfalto*
3. `arquitetura-luz.jpg` — fotografia da série *Geometria de Concreto*
4. `retrato-estudio.jpg` — fotografia da série *Luz e Carvão*

## Checklist de publicação (GitHub Pages)

- [x] `index.html` na raiz do repositório
- [x] Caminhos relativos em todas as páginas (`style.css` e imagens na raiz)
- [x] Nomes de arquivos em minúsculas, sem espaços e sem acentos
- [x] Layout responsivo testado para celular (sem rolagem horizontal)
- [x] Página `404.html` e `favicon.svg` configurados
- [ ] Link do site publicado no GitHub Pages: `https://usuario.github.io/portfolio-pedro-figueira/`
