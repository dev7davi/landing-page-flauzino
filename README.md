# Landing Page — Agência Flauzino

Landing page para a Agência Flauzino, especializada em Tráfego Pago e conversão de leads.

**Demo:** [techferrari.com/flauzino](https://techferrari.com/flauzino)

## Sobre o projeto

Desenvolvido como trabalho de design e front-end para apresentar os serviços da agência. O posicionamento é direto: não se trata de feed bonito ou vídeos — o objetivo é fazer o cliente vender mais. Esse tom está presente em cada elemento da página.

A metáfora dos tubarões atravessa toda a identidade — *"Você é um peixinho ou um tubarão? Porque nossos clientes são Tubarões!"* A página usa ilustrações de tubarões em versão colorida e monocromática, logo com tubarão e backgrounds com textura de mar.

## Tecnologias

- HTML5
- CSS3 (flexbox, animações, responsividade)
- JavaScript
- Swiper.js 11 (carrossel de depoimentos/serviços)
- Fontes customizadas: Gilroy ExtraBold / Light e Lovelo Black

## Seções e funcionalidades

- **Hero** com carrossel infinito de frases ("Seja Tubarão") em loop CSS puro
- **Sobre nós** com proposta de valor e diferencial em relação a outras agências
- **Serviços** — tráfego pago, automação de e-mail e atendimento, redes sociais — cada um com ilustração própria (SVG/WebP)
- **Depoimentos** com carrossel Swiper.js com setas de navegação e depoimentos reais de clientes
- **Contatos** com links para WhatsApp, Instagram e e-mail

## Destaques de design

- Tipografia exclusiva com fontes Gilroy ExtraBold / Light e Lovelo Black (arquivos `.otf` locais)
- Identidade visual temática (tubarões) com SVGs e WebPs customizados
- Múltiplas variações de logo (claro/escuro/colorido)
- Animações de entrada por scroll via `IntersectionObserver` / `getBoundingClientRect()` com classe `.scrolled1`
- Layout com áudio ambiente opcional

## Estrutura

```
landingpage_site_flauzino/
├── index.html
├── agflauzino.css
├── agflauzino.js
├── swiper-bundle.min.css / .js
├── font_gilroy/        → Tipografia customizada (Gilroy ExtraBold / Light)
├── font_lovelo/        → Tipografia customizada (Lovelo Black)
├── imagem_logoag/      → Logo da agência (SVG/WebP)
├── imagem_logoshark/   → Logo tubarão
├── imagem_serv/        → Ícones de serviços
├── imagem_back/        → Backgrounds
├── tubaroes_color/     → Ilustrações decorativas coloridas
└── tubaroes_nocolor/   → Ilustrações decorativas monocromáticas
```
