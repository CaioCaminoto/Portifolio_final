# Portfólio Pessoal Web — Caio Corrêa

Site de portfólio pessoal desenvolvido com **HTML e CSS** como Projeto Integrador da unidade curricular **LIMA – Linguagem de Marcação**, do curso de **Desenvolvimento de Sistemas** do **SENAI**.

O site funciona como uma vitrine profissional: reúne em uma única página quem eu sou, meus projetos, minhas habilidades, meus interesses e as formas de entrar em contato comigo.

**Site no ar:** [https://portifolio-final.SEU-USUARIO.workers.dev](https://portifolio-final.SEU-USUARIO.workers.dev)

---

## Sumário

- [Identificação](#identificação)
- [Objetivo e público-alvo](#objetivo-e-público-alvo)
- [Seções do site](#seções-do-site)
- [Tecnologias](#tecnologias)
- [Estrutura de pastas](#estrutura-de-pastas)
- [Identidade visual](#identidade-visual)
- [Requisitos técnicos e onde foram aplicados](#requisitos-técnicos-e-onde-foram-aplicados)
- [Responsividade](#responsividade)
- [Versão para impressão](#versão-para-impressão)
- [Desafios e soluções](#desafios-e-soluções)
- [Como executar o projeto](#como-executar-o-projeto)
- [Publicação](#publicação)
- [Próximos passos](#próximos-passos)
- [Créditos](#créditos)
- [Autor e contato](#autor-e-contato)

---

## Identificação

| | |
|---|---|
| **Projeto** | Portfólio Pessoal Web |
| **Autor** | Caio Araújo Caminoto Corrêa |
| **Curso** | Desenvolvimento de Sistemas — SENAI |
| **Unidade curricular** | LIMA – Linguagem de Marcação |
| **Tipo** | Projeto Integrador |
| **Cidade** | Americana / SP |

---

## Objetivo e público-alvo

**Objetivo:** apresentar minha trajetória, meus projetos, minhas habilidades e minhas formas de contato em um site moderno, organizado e responsivo, aplicando na prática os recursos de HTML e CSS estudados no curso.

**Público-alvo:**

- **Recrutadores e empresas**, que precisam conhecer meu perfil e meus projetos de forma rápida e clara;
- **Colegas e professores**, que acompanham minha evolução no curso.

Por isso o site segue a linha **profissional na estrutura e amigável no tom**: visual limpo e organizado, com textos próximos e pessoais.

---

## Seções do site

O site é **one page**: todo o conteúdo fica em uma única página, e o menu do topo leva até cada seção.

| # | Seção | Conteúdo |
|---|---|---|
| 1 | **Início (hero)** | Nome, frase de boas-vindas, breve apresentação e botões de chamada |
| 2 | **Sobre mim** | Foto, trajetória, objetivo profissional e um pouco da rotina fora dos estudos |
| 3 | **Projetos** | Cards com imagem, descrição, tecnologias e link do repositório |
| 4 | **Habilidades** | Linguagens, frameworks e ferramentas, com ícones |
| 5 | **Interesses** | Futebol, video game e programação |
| 6 | **Contato** | LinkedIn, GitHub, Instagram, e-mail, currículo em PDF e botão de impressão |
| — | **Rodapé** | Identificação do autor e do projeto |

### Projetos apresentados

| Projeto | Descrição | Tecnologias |
|---|---|---|
| **Sistema APR** | Sistema de Análise Preliminar de Risco desenvolvido em equipe no SENAI | Laravel, PHP, HTML, CSS, JavaScript |
| **Portfólio pessoal** | Este site | HTML, CSS |
| **Em breve** | Projeto back-end em desenvolvimento, com Laravel | Laravel, PHP |

---

## Tecnologias

- **HTML5** — estrutura semântica da página
- **CSS3** — estilo, layout, animações, responsividade e impressão
- **JavaScript** — apenas o `window.print()` do botão de impressão
- **Fonte Poppins** — carregada localmente com `@font-face`

Nenhum framework ou biblioteca foi usado: todo o código foi escrito à mão.

---

## Estrutura de pastas

```
Portifolio_final/
├── index.html          → estrutura e conteúdo do site
├── README.md           → esta documentação
├── css/
│   └── style.css       → todo o estilo do site, organizado por seção
├── imagens/            → fotos, prints dos projetos, ícones, favicon e currículo em PDF
└── fonts/              → arquivos da fonte Poppins (Regular, SemiBold e Bold)
```

HTML e CSS ficam em arquivos separados, ligados por esta linha no `<head>`:

```html
<link rel="stylesheet" href="css/style.css" />
```

O `style.css` é dividido por comentários na mesma ordem das seções do site (configurações gerais, header, seção 1 a 6, rodapé e impressão), o que facilita encontrar e manter cada parte.

---

## Identidade visual

### Paleta de cores

| Cor | Código | Onde é usada |
|---|---|---|
| Preto | `#141414` | Header, hero e rodapé |
| Branco | `#FFFFFF` | Seções de leitura |
| Cinza claro | `#F4F4F4` | Seções alternadas e plaquinhas de habilidades |
| Vermelho | `#D62839` | Botões, destaques e links |
| Vermelho claro | `#FF5A66` | Textos em vermelho sobre o fundo preto |
| Cinza escuro | `rgb(92, 92, 92)` | Textos secundários |

**Justificativa:**

- **Vermelho** é minha cor preferida, por isso virou a cor de destaque. É usado só em botões e detalhes, para chamar atenção sem cansar.
- **Preto** no topo e no rodapé passa seriedade e dá um ar profissional.
- **Fundo claro** nas seções de conteúdo deixa a leitura leve e o site mais amigável.
- Foram usados **dois tons de vermelho** porque um só não tinha contraste suficiente nos dois fundos: o `#D62839` é usado sobre o branco e o `#FF5A66` sobre o preto. Os dois atingem o contraste mínimo recomendado para leitura (4,5:1).

### Tipografia

- **Fonte:** Poppins — moderna e arredondada, combina com o tom amigável do site.
- **Pesos:** 400 para textos, 600 para títulos e 700 para destaques.
- **Hierarquia:** um único `h1` (meu nome no hero), `h2` nos títulos das seções e `h3` dentro delas.

---

## Requisitos técnicos e onde foram aplicados

| # | Requisito | Onde foi aplicado |
|---|---|---|
| 1 | **Seletores** — elemento, classe, ID, agrupado e avançado | `body`, `img` · `.card`, `.botao` · `#inicio`, `#sobre` · `.card, .interesse` · `:hover` e `#contato > p` |
| 2 | **Cores** — hexadecimal, RGB, RGBA e `currentColor` | Paleta em hex · textos em `rgb(92, 92, 92)` · sombras e brilho do hero em `rgba()` · borda do botão secundário com `currentColor` |
| 3 | **Gradientes** (3 lugares) | Fundo do hero, botões principais e rodapé |
| 4 | **CSS Columns** | Texto do *Sobre mim* em 2 colunas (`column-count` e `column-gap`) |
| 5 | **Transformações 2D** | `scale()` nos botões · `rotate()` nas fotos de perfil do contato · `translate()` nos cards e na entrada do nome |
| 6 | **Transitions** | Links do menu, botões e cards |
| 7 | **Animation** | `@keyframes aparecer` (nome surge ao abrir a página) e `@keyframes quicarHorizontal` / `quicarVertical` (logo do SENAI quicando no *Sobre mim*) |
| 8 | **Border-image** | Card de destaque do *Sistema APR*, com borda em gradiente vermelho |
| 9 | **Múltiplos backgrounds** | Hero: brilho vermelho transparente sobre um gradiente escuro |
| 10 | **Fontes personalizadas** | Poppins carregada da pasta `fonts/` com `@font-face` |
| 11 | **Impressão** | `@page`, `@media print` e botão com `window.print()` |

### Exemplos no código

**Múltiplos backgrounds e gradiente (hero):**

```css
#inicio {
  background: linear-gradient(rgba(214, 40, 57, 0.25), rgba(214, 40, 57, 0)),
    linear-gradient(135deg, #141414, #2A2A2A);
}
```

**CSS Columns (Sobre mim):**

```css
.sobreTexto {
  column-count: 2;
  column-gap: 32px;
}
```

**Transformação com transição (botões):**

```css
.botao {
  transition: transform 0.3s;
}
.botao:hover {
  transform: scale(1.05);
}
```

**Animação (nome no hero):**

```css
@keyframes aparecer {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

**Border-image (card de destaque):**

```css
.cardDestaque {
  border: 4px solid;
  border-image: linear-gradient(135deg, #D62839, #FF5A66) 1;
}
```

**Fonte local:**

```css
@font-face {
  font-family: "Poppins";
  src: url("../fonts/Poppins-Regular.ttf");
  font-weight: 400;
}
```

---

## Responsividade

O mesmo site se reorganiza conforme o tamanho da tela:

- **Viewport** no `<head>`, para o celular usar a largura real da tela:
  ```html
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  ```
- **Imagens flexíveis**, que encolhem junto com a tela:
  ```css
  img {
    max-width: 100%;
    height: auto;
  }
  ```
- **Grade automática** nos cards de projetos e interesses: no computador ficam 3 por linha e no celular 1, sem precisar de media query:
  ```css
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  ```
- **Media queries** até 768px de largura: o menu vai para baixo da logo, o nome diminui, os botões empilham e o *Sobre mim* passa para uma coluna.

---

## Versão para impressão

O botão **Imprimir / salvar em PDF**, na seção de contato, abre a janela de impressão do navegador:

```html
<button onclick="window.print()" class="botao botaoSecundario">Imprimir / salvar em PDF</button>
```

Na impressão, o `@media print`:

- esconde o menu, os botões e o logo animado;
- remove os fundos escuros e deixa o texto preto no branco (mais legível e economiza tinta);
- desliga a animação do nome;
- evita que os cards sejam cortados entre uma página e outra (`break-inside: avoid`).

O `@page` define a folha **A4** com margem de **2 cm**.

---

## Desafios e soluções

**O header sumia ao rolar a página.**
Como o menu só existia no topo, quem estava no meio do site precisava voltar até lá para navegar, e o clique na logo para voltar ao início perdia o sentido. A solução foi fixar o header no topo com `position: sticky`.

**O header passou a cobrir os títulos das seções.**
Com o header fixo, ao clicar no menu o título da seção ficava escondido atrás dele. A solução foi o `scroll-margin-top`, que faz a seção parar um pouco abaixo do topo.

**O `border-image` ignora o `border-radius`.**
Ao testar a borda em gradiente, descobri que ela não respeita cantos arredondados. Mantive os cantos retos nesse card, o que também ajuda a diferenciá-lo dos outros.

**Organização do código.**
No começo os nomes das classes estavam em padrões diferentes. Padronizei tudo em *camelCase* (`heroBotoes`, `sobreTexto`, `cardDestaque`) e agrupei estilos repetidos, como `.card, .interesse`, para evitar duplicação.

---

## Como executar o projeto

Não precisa instalar nada.

1. Clone o repositório:
   ```bash
   git clone https://github.com/CaioCaminoto/Portifolio_final.git
   ```
2. Abra a pasta e dê dois cliques no `index.html`, ou abra com a extensão **Live Server** do VS Code.

---

## Publicação

O site está publicado na **Cloudflare**, conectado a este repositório do GitHub. A cada alteração enviada para a branch `main`, ele é atualizado automaticamente com o comando:

```bash
npx wrangler deploy --assets=. --name=portifolio-final --compatibility-date=2025-12-01
```

---

## Próximos passos

- Adicionar o projeto back-end em Laravel quando ele for concluído;
- Incluir novos projetos conforme avanço no curso.

---

## Créditos

- **Fonte Poppins** — Google Fonts, licença [SIL Open Font License](https://openfontlicense.org/)
- **Ícones das tecnologias** — [Devicon](https://devicon.dev/), licença MIT
- **Fotos dos interesses** — [Unsplash](https://unsplash.com/)

---

## Autor e contato

**Caio Araújo Caminoto Corrêa**
Estudante de Desenvolvimento de Sistemas — SENAI

- **GitHub:** [github.com/CaioCaminoto](https://github.com/CaioCaminoto)
- **LinkedIn:** [linkedin.com/in/caio-araujo-a66681410](https://www.linkedin.com/in/caio-araujo-a66681410/)
- **E-mail:** caioaccorrea@gmail.com
