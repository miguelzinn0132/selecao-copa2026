# Loja Techstore Júnior

Site estático de uma loja fictícia (e-commerce simples), com catálogo de produtos e carrinho de compras funcional, feito em HTML, CSS e JavaScript puro (sem frameworks ou backend).

## Estrutura do repositório

```
sa_samuel-main/
├── index.html
├── css/
│   └── styles.css
├── scripts/
│   └── scripts.js
└── img/
    ├── logo.png
    ├── bg.jpg
    ├── mouse.webp
    ├── nokia.png
    ├── monitor.png
    ├── psvita.png
    └── cart.png
```

## Descrição de cada arquivo

### `index.html`
Página principal e única do site. Define toda a estrutura da interface:
- **Cabeçalho**: logo da loja e título ("A Melhor Loja, para você!").
- **Barra lateral (sidebar)**: menu de navegação com dois links — "Produtos" e o ícone do carrinho — que alternam qual seção fica visível.
- **Seção "Produtos"**: lista os 4 itens à venda (Aqua Mouse, Nókia Tijolão, Monitor Gamer e PS Vita), cada um com imagem, preço e botão "Adicionar ao carrinho".
- **Seção "Carrinho"**: mostra os itens adicionados, um formulário (nome/e-mail) e o total da compra.
- Um `<div id="toast">` usado para exibir notificações rápidas (ex.: "item adicionado").
- Carrega `css/styles.css` (estilo) e `scripts/scripts.js` (comportamento) no final da página.

### `css/styles.css`
Toda a estilização visual do site, incluindo:
- Efeito "glassmorphism" (cartões translúcidos com blur) usado no card principal, na sidebar, no formulário e nos itens da lista de produtos/carrinho.
- Layout em grid para os produtos e layout flexível para a estrutura geral (sidebar + conteúdo).
- Estilos dos botões (adicionar ao carrinho, remover, finalizar compra), incluindo estados de hover.
- Estilo da notificação toast (posição fixa, fade in/out).
- Fundo da página (`img/bg.jpg`) e responsividade básica da barra de rolagem customizada.

### `scripts/scripts.js`
Toda a lógica/interatividade do site, sem nenhuma biblioteca externa:
- **Navegação entre seções**: escuta cliques nos links da sidebar e alterna a classe `active`, mostrando "Produtos" ou "Carrinho" sem recarregar a página.
- **`mostrarToast(mensagem)`**: exibe uma notificação temporária (2 segundos) no rodapé da tela.
- **`atualizarCarrinho()`**: redesenha a lista do carrinho, calcula o total, aplica automaticamente **10% de desconto** para compras a partir de R$ 500,00, e trata o caso de carrinho vazio.
- **Botões "Adicionar ao carrinho"**: identificam o produto clicado (pelo texto do item), definem nome e preço fixos, adicionam ao array `carrinho` em memória e atualizam a interface.
- **Botão "Remover"**: gerado dinamicamente para cada item do carrinho, remove o item do array e atualiza a lista.

> Observação: o carrinho é mantido apenas em uma variável JavaScript (`let carrinho = []`), ou seja, os dados **não persistem** ao recarregar a página, e o formulário de "Finalizar compra" não envia dados para nenhum servidor (é apenas visual).

### `img/`
Pasta com todos os recursos visuais do site:

| Arquivo | Uso |
|---|---|
| `logo.png` | Logo da loja, usado no cabeçalho e como favicon |
| `bg.jpg` | Imagem de fundo de toda a página |
| `cart.png` | Ícone do carrinho no menu lateral |
| `mouse.webp` | Foto do produto "Aqua Mouse" |
| `nokia.png` | Foto do produto "Nókia Tijolão" |
| `monitor.png` | Foto do produto "Monitor Gamer" |
| `psvita.png` | Foto do produto "PS Vita" |

## Como executar

Por ser um site 100% estático (sem backend), basta abrir o `index.html` diretamente no navegador, ou servir a pasta com um servidor local simples, por exemplo:

```bash
npx serve .
# ou
python3 -m http.server
```

ou acessar o link do site [aqui](https://lojatechstorejunior.netlify.app/)
