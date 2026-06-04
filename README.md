# Bar da Ana — Documentação do Site

## Índice

1. [Visão Geral](#visão-geral)
2. [Estrutura de Arquivos](#estrutura-de-arquivos)
3. [HTML — index.html](#html--indexhtml)
4. [CSS — style.css](#css--stylecss)
5. [JavaScript — script.js](#javascript--scriptjs)
6. [Como Adicionar ou Editar Itens do Cardápio](#como-adicionar-ou-editar-itens-do-cardápio)
7. [Como Trocar Imagens](#como-trocar-imagens)
8. [Responsividade](#responsividade)
9. [Dependências Externas](#dependências-externas)

---

## Visão Geral

Site institucional e de cardápio para o **Bar da Ana**, localizado em São Paulo. Desenvolvido com HTML, CSS e JavaScript puro (sem frameworks), com estética dark premium e tipografia sofisticada.

**Funcionalidades principais:**
- Página única com rolagem suave entre seções
- Banner com foto de fundo e animação de entrada
- Seção "Sobre" com estatísticas do bar
- Cardápio dinâmico gerado por JavaScript, com filtro por categoria
- Seção de contato com links para WhatsApp, Google Maps e horário de funcionamento
- Layout totalmente responsivo para mobile

---

## Estrutura de Arquivos

```
bar-da-ana/
├── index.html      # Estrutura da página
├── style.css       # Estilos visuais
├── script.js       # Dados e lógica do cardápio
└── imagens/
    └── bar.png     # Foto de fundo do banner
```

---

## HTML — index.html

A página é dividida nas seguintes seções:

### `<header>`
Cabeçalho fixo no topo da tela com o nome do bar e navegação. Usa `position: sticky` para permanecer visível durante a rolagem.

```html
<header>
  <h1>Bar da Ana</h1>
  <nav>
    <a href="#sobre">Sobre</a>
    <a href="#cardapio">Cardápio</a>
    <a href="#contato">Contato</a>
  </nav>
</header>
```

Os links da nav usam âncoras (`#sobre`, `#cardapio`, `#contato`) para rolar até as seções correspondentes na mesma página.

---

### `.banner`
Hero section com altura de 100vh. A foto de fundo é definida via CSS (`imagens/bar.png`). Contém:

- `.banner__bg-text` — texto decorativo gigante "BAR" ao fundo
- `.banner__eyebrow` — subtítulo discreto acima do título principal
- `<h2>` — título principal com a palavra *happy hour* em itálico dourado
- `a.botao` — botão de chamada para ação que rola até o cardápio
- `.banner__scroll-hint` — seta animada indicando que há mais conteúdo abaixo

---

### `#sobre`
Seção com texto descritivo do bar e três estatísticas em destaque:

| Elemento | Conteúdo |
|---|---|
| `.sobre__stats` | Container das estatísticas |
| `.stat__num` | Valor numérico (ex: "15+") |
| `.stat__desc` | Rótulo do número (ex: "Drinks autorais") |

---

### `#cardapio`
Seção cujo conteúdo interno é **gerado completamente pelo JavaScript** (`script.js`). O HTML inicial é apenas um ponto de entrada:

```html
<section id="cardapio"></section>
```

Ao carregar a página, o JS substitui o conteúdo por filtros de categoria e os cards de cada item.

---

### `#contato`
Três cards de contato:

1. **WhatsApp** — link `https://wa.me/5511995762974` abrindo conversa direta
2. **Endereço** — link para o Google Maps com a localização do bar
3. **Horário** — informação estática, sem link

---

### `<footer>`
Rodapé simples com nome do bar e ano de copyright.

---

## CSS — style.css

### Variáveis de design (`:root`)

Todas as cores e fontes são centralizadas em variáveis CSS para fácil manutenção:

| Variável | Valor | Uso |
|---|---|---|
| `--gold` | `#dbf305` | Cor de destaque principal (amarelo-limão) |
| `--gold-dim` | `rgba(219,243,5, 0.12)` | Fundo suave dourado (badges, ícones) |
| `--gold-glow` | `rgba(219,243,5, 0.35)` | Brilho em sombras e hover |
| `--bg` | `#0c0c0c` | Fundo geral da página |
| `--bg-card` | `#141414` | Fundo dos cards |
| `--bg-card-hover` | `#1a1a1a` | Fundo dos cards ao passar o mouse |
| `--border` | `rgba(255,255,255, 0.07)` | Bordas sutis |
| `--border-hover` | `rgba(219,243,5, 0.3)` | Bordas douradas no hover |
| `--text` | `#f0ece4` | Texto principal (branco quente) |
| `--text-muted` | `rgba(240,236,228, 0.45)` | Texto secundário (mais apagado) |
| `--serif` | `'Playfair Display'` | Fonte para títulos |
| `--sans` | `'DM Sans'` | Fonte para corpo e UI |

**Para mudar a cor de destaque do site inteiro**, basta alterar `--gold` em `:root`.

---

### Seções e classes principais

#### Header
- `header` — sticky com blur de fundo (`backdrop-filter`)
- `nav a::after` — sublinhado animado que cresce no hover

#### Banner
- `.banner__bg-text` — texto decorativo com `color: transparent` e `-webkit-text-stroke`
- `.banner__content` — animação `fadeUp` ao carregar
- `.banner__scroll-hint` — animação `bounce` infinita

#### Cards do cardápio
- `.item` — card com borda, bordas arredondadas e efeito de elevação no hover
- `.item::before` — gradiente radial dourado que aparece no hover (via `opacity`)
- `.item__img-wrap` — container da imagem com altura fixa de 180px e overflow hidden
- `.item__img` — imagem com zoom sutil (`scale(1.06)`) ao hover no card pai
- `.item__price` — preço em Playfair Display dourado, tamanho 24px
- `.item__footer` — borda superior separando o preço do corpo do card

#### Filtros do cardápio
- `.filtro-btn` — botão pill transparente com borda sutil
- `.filtro-btn--ativo` — estado ativo com fundo dourado e texto preto

#### Contato
- `.contato__card` — card com ícone SVG, texto e seta (`→`) que se move no hover
- `.contato__icon` — quadrado arredondado com fundo `--gold-dim` e ícone SVG

---

### Animações

| Nome | Efeito | Onde é usado |
|---|---|---|
| `fadeUp` | Sobe 40px com fade-in | Conteúdo do banner ao carregar |
| `bounce` | Sobe e desce suavemente | Seta de scroll no banner |

---

## JavaScript — script.js

### Estrutura de dados — `cardapio`

Array de objetos que representa todo o menu. Cada categoria tem a seguinte forma:

```js
{
  categoria: "Bebidas",   // Nome exibido na UI
  emoji: "🥤",           // Emoji exibido no filtro e no título da seção
  itens: [
    {
      nome: "Coca-Cola Lata",
      preco: 6.00,        // Número (não string) — a formatação é feita pela função
      imagem: "https://...", // URL da imagem (Unsplash ou local)
    },
    // ...
  ]
}
```

**Categorias atuais:**

| Emoji | Categoria | Qtd. de itens |
|---|---|---|
| 🥤 | Bebidas | 3 |
| 🍺 | Cervejas | 3 |
| 🍟 | Porções | 3 |
| 🍹 | Drinks | 3 |

---

### Funções

#### `formatarPreco(valor)`
Converte um número para o formato de moeda brasileiro.

```js
formatarPreco(6.00) // → "R$ 6,00"
```

Usa `Intl` via `toLocaleString("pt-BR", { style: "currency", currency: "BRL" })`.

---

#### `criarCardItem(item)`
Recebe um objeto de item e retorna um elemento `<div class="item">` completo com imagem, nome e preço.

A imagem tem `onerror="this.style.display='none'"` para se ocultar automaticamente caso a URL falhe, e `loading="lazy"` para carregamento sob demanda.

---

#### `criarSecaoCategoria(categoria)`
Recebe um objeto de categoria e retorna uma `<div class="cardapio__secao">` com o título da categoria e o grid de cards.

---

#### `criarFiltros(container)`
Gera os botões de filtro dinamicamente a partir das categorias existentes no array `cardapio`. O botão "Todos" sempre aparece primeiro.

Ao clicar em um filtro, percorre todas as `.cardapio__secao` e alterna `display: none` / `display: ""` conforme a categoria selecionada.

---

#### `renderizarCardapio()`
Função principal. Localiza o elemento `#cardapio` no DOM, limpa seu conteúdo e injeta:
1. O cabeçalho da seção (título "Cardápio")
2. Os filtros de categoria
3. Uma seção para cada categoria do array `cardapio`

---

#### Inicialização
```js
document.addEventListener("DOMContentLoaded", renderizarCardapio);
```
A renderização só ocorre após o DOM estar completamente carregado.

---

## Como Adicionar ou Editar Itens do Cardápio

Toda manutenção do cardápio é feita **somente no arquivo `script.js`**, no array `cardapio`.

### Adicionar um novo item a uma categoria existente

```js
// Em "Drinks", adicione um novo objeto ao array itens:
{
  nome: "Aperol Spritz",
  preco: 25.00,
  imagem: "https://images.unsplash.com/photo-XXXXXXX?w=400&q=80",
},
```

### Adicionar uma nova categoria

```js
{
  categoria: "Sobremesas",
  emoji: "🍮",
  itens: [
    {
      nome: "Pudim de Leite",
      preco: 12.00,
      imagem: "https://...",
    },
  ],
},
```

O botão de filtro correspondente será criado automaticamente.

### Remover um item
Basta apagar o objeto do array `itens` da categoria desejada.

### Alterar preço
Edite o campo `preco` (use número, ex: `18.50`). A formatação em R$ é automática.

---

## Como Trocar Imagens

As imagens são URLs do Unsplash com parâmetros de tamanho (`?w=400&q=80`). Para trocar:

**Opção 1 — Unsplash (recomendado para produção com internet)**
1. Acesse [unsplash.com](https://unsplash.com)
2. Encontre a foto desejada
3. Copie a URL da imagem e adicione `?w=400&q=80` ao final
4. Substitua o valor do campo `imagem` no `script.js`

**Opção 2 — Imagem local**
1. Coloque a imagem na pasta `imagens/`
2. Use o caminho relativo: `imagem: "imagens/nome-do-arquivo.jpg"`

---

## Responsividade

O site adapta seu layout para telas menores que **768px** via media query no `style.css`:

| Elemento | Desktop | Mobile |
|---|---|---|
| Header | Logo + nav em linha | Logo e nav empilhados |
| Stats (Sobre) | 3 colunas lado a lado | 1 coluna empilhada |
| Grid do cardápio | `auto-fill` mínimo 280px | 1 coluna |
| Grid de contato | `auto-fill` mínimo 260px | 1 coluna |
| Footer | Logo + copyright lado a lado | Centralizado e empilhado |

---

## Dependências Externas

| Recurso | URL | Uso |
|---|---|---|
| Google Fonts | `fonts.googleapis.com` | Playfair Display + DM Sans |
| Unsplash | `images.unsplash.com` | Imagens do cardápio |
| WhatsApp API | `wa.me/5511995762974` | Link de contato direto |
| Google Maps | `maps.google.com` | Link de localização |

> O site **não usa nenhuma biblioteca JavaScript** (sem jQuery, React, etc.). Todo o código é vanilla JS puro.
