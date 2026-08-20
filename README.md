# Seleção Brasileira na Copa do Mundo 2026

Site estático (HTML/CSS puro) com informações sobre a Seleção Brasileira na Copa do Mundo de 2026: lista de convocados, agenda de jogos, formulário de apoio e um resumo histórico das copas conquistadas pelo Brasil.

## Estrutura do repositório

```
selecao-copa2026-main/
├── index.html
├── css/
│   └── styles.css
└── img/
    ├── logo-cbf.png
    ├── jogador1.jpg ... jogador6.jpg
    ├── brasil.jpg
    ├── marrocos.jpg
    ├── haiti.jpg
    ├── escocia.jpg
    └── copa1958.jpg, copa1962.jpg, copa1970.jpg, copa1994.jpg, copa2002.jpg, copa2022.jpg
```

### `index.html`
Página principal (e única) do site. Contém toda a estrutura de conteúdo, dividida em seções:

- **`<header>`** — Título da página, logo da CBF e menu de navegação (`nav`) com âncoras para as seções `#convocados`, `#agenda` e `#form`.
- **`#convocados`** — Lista numerada com os jogadores convocados (Neymar, Alisson, Vinícius Júnior, Casemiro, Endrick, Weverton), cada um com sua foto.
- **`#agenda`** — Agenda dos jogos da primeira fase, mostrando data e o confronto (bandeira do Brasil x bandeira do adversário: Marrocos, Haiti e Escócia).
- **`#form`** — Formulário de contato/apoio com campos de nome, e-mail, mensagem e um botão de enviar (sem lógica de envio implementada, é apenas HTML).
- **`#hexa`** — Linha do tempo com o histórico dos títulos mundiais do Brasil (Copas de 1958, 1962, 1970 e 1994), alternando imagem e texto à esquerda/direita.
- **`<footer>`** — Rodapé com marca da CBF e link para o Instagram (ícone embutido em base64 diretamente no HTML).

Não há JavaScript no projeto; toda a interatividade visual vem do CSS.

### `css/styles.css`
Folha de estilos responsável por toda a aparência do site: cores (predominantemente amarelo, verde e azul, remetendo à Seleção), layout das seções via `float`/`flex`/`grid`, bordas arredondadas, espaçamentos e estilização dos elementos de cada seção (`#convocados`, `#agenda`, `#form`, `#hexa`, `footer`, etc.).

### `img/`
Pasta com todos os recursos visuais usados no `index.html`:

- **`logo-cbf.png`** — Logo da CBF, usada no cabeçalho e como favicon da aba do navegador.
- **`jogador1.jpg` a `jogador6.jpg`** — Fotos dos jogadores convocados exibidas na seção de Convocados.
- **`brasil.jpg`, `marrocos.jpg`, `haiti.jpg`, `escocia.jpg`** — Bandeiras usadas na seção Agenda de Jogos para representar os confrontos.
- **`copa1958.jpg`, `copa1962.jpg`, `copa1970.jpg`, `copa1994.jpg`** — Imagens usadas na linha do tempo histórica das Copas (seção `#hexa`).
- **`copa2002.jpg`, `copa2022.jpg`** — Imagens presentes na pasta mas ainda não referenciadas no `index.html` (não estão sendo usadas atualmente na página).

## Como visualizar

Basta abrir o arquivo `index.html` em qualquer navegador — não há dependências, build step ou servidor necessário.
