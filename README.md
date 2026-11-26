# note! — Tudo para o teu dia

## 1. Identificação

- Nome: Diogo Silva
- Turma: 26.0043

## 2. Descrição do projeto

Neste trabalho decidi fazer uma reformulação do website da note!, com o objetivo de melhorar a sua apresentação visual e tornar a navegação mais simples.

O website apresenta categorias de produtos, destaques da semana e uma campanha promocional.

## 3. Website publicado

GitHub Pages: 

## 4. Conceito visual

Optei por um design simples, moderno e organizado, mantendo o logótipo da marca e o laranja como cor de destaque.

Utilizei a tipografia Arial e imagens relacionadas com os produtos da loja.

Para tornar o website diferente, tive a ideia de criar um candeeiro que simula a iluminação da página e permite alternar entre o modo diurno e noturno.

## 5. Tecnologias utilizadas

- HTML — estrutura do website.
- CSS — cores, tamanhos, organização e transições.
- JavaScript — funcionamento do botão de iluminação.
- Flexbox — organização e alinhamento dos elementos.
- CSS Grid — organização dos produtos.
- Media Queries — adaptação a diferentes tamanhos de ecrã.

Não utilizei Bootstrap.

## 6. Modo diurno e noturno

O website começa no modo noturno, com fundos escuros, textos claros e o candeeiro desligado.

Ao carregar no botão «Ligar luz», o fundo passa a branco, os textos ficam escuros e o candeeiro acende.

O laranja mantém-se nos dois modos para preservar a identidade da marca.

## 7. Principais variáveis CSS

Utilizei variáveis CSS para facilitar a alteração das cores do website.

- `--cor-fundo` — cor de fundo.
- `--cor-texto` — cor dos textos.
- `--cor-destaque` — cor laranja (#EB5732).
- `--cor-superficie` — cor do cabeçalho e dos cartões.
- `--cor-secundaria` — cor dos textos secundários.
- `--cor-contorno` — cor das bordas.
- `--cor-promocao` — cor de fundo da promoção.

## 8. Transições

Utilizei três transições principais para tornar as interações mais suaves:

**Mudança da cor de fundo**

Ao ligar ou desligar a luz, a cor de fundo muda de forma gradual.

- Propriedade: `background-color`
- Duração: 0.7 segundos
- Temporização: `ease-in-out`

**Expansão das categorias**

Ao passar o rato sobre uma categoria, o cartão aumenta de largura.

- Propriedade: `flex`
- Duração: 0.6 segundos
- Temporização: `cubic-bezier(0.25, 0.8, 0.25, 1)`

**Iluminação do candeeiro**

Ao ligar a luz, o feixe de iluminação aparece de forma gradual.

- Propriedades: `opacity` e `transform`
- Duração: 0.8 segundos
- Temporização: `ease-in-out`

## 9. Fontes e recursos

- Logótipo: marca note!
- Imagens: Fonte de pesquisa -google 
- Candeeiro: criado em HTML e CSS.
- Ícone da lâmpada: emoji.
- Tipografia: Arial.

## 10. Dificuldades encontradas e soluções

Uma das dificuldades que tive foi criar o candeeiro e conseguir que a iluminação funcionasse em conjunto com a mudança das cores do website. Para resolver isso, utilizei variáveis CSS e JavaScript.

Também tive algumas dificuldades na adaptação do website a telemóveis, que resolvi através de media queries.

O logótipo inicialmente estava demasiado grande, pelo que tive de ajustar as suas dimensões através do CSS.

Ao longo do trabalho, fui fazendo vários ajustes nas cores, imagens e espaçamentos até conseguir um resultado mais organizado e equilibrado.