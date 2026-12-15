# Vitrine da Mata (projeto demonstrativo)

Catálogo demo em arquivo único (`index.html`, CSS e JS inline) de uma loja fictícia de cosméticos e beleza em Palmares, PE. Marca, produtos, preços e endereço são fictícios e a página traz o selo "Projeto demonstrativo".

## O que tem

- Identidade própria: verde mata, barro e creme, tipografia Cormorant Garamond e Jost, foto em arco.
- 12 produtos em 5 categorias (Pele, Cabelo, Maquiagem, Perfumes e Corpo), com filtro por categoria e busca por nome.
- Sacola de pedido com quantidades, remoção, subtotal, regra de entrega (R$ 7,00 em Palmares, grátis a partir de R$ 99) e total.
- Botão que monta a mensagem do pedido e abre o link `wa.me` com o texto pronto. O número usado é fictício: 5581900000000.
- Campos de nome, entrega ou retirada, bairro e forma de pagamento entram na mensagem.
- Animações GSAP com ScrollTrigger e layout responsivo para celular, tablet e desktop.
- Imagens do Unsplash com cor de fundo de reserva caso alguma não carregue.

## Como abrir

Abra `index.html` no navegador. Não precisa de servidor nem de instalação. GSAP, fontes e imagens vêm de CDN, então a página pede internet para o visual completo. Para usar de verdade, troque a constante `NUMERO_WHATS` no script pelo número real da loja.
