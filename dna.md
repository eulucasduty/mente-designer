# DNA — a mente por trás dos 20 sites

> Engenharia reversa de 20 sites do mesmo designer (medições reais via DevTools, viewport 1440×900, jul/2026). Dados brutos em `data/fingerprints.json`. Isto aqui é o **como ele pensa** — as regras que se repetem em TODOS os projetos, independente do setor.
>
> Uso ético: estas são **técnicas e proporções**, não assets. Cada site novo sai com marca, copy e imagens do SEU cliente.

---

## A descoberta nº 1: a fórmula é UMA só

**20 de 20 sites = Webflow + Lenis.** 17/20 somam GSAP, 16/20 ScrollTrigger, 9/20 SplitType.

O "segredo" não é variedade de ferramentas — é **maestria numa pilha mínima**:

```
Webflow (estrutura/CMS) + Lenis (scroll suave) + GSAP/ScrollTrigger (coreografia) + SplitType (texto)
```

E o dado mais revelador: **Monolith Studio não tem GSAP** — só Lenis + interações nativas — e ainda parece "site de agência". Conclusão: **o feel premium vem 60% do Lenis + tipografia + ritmo**, não da quantidade de animação. A gente já usa exatamente essa pilha (validada na LP do DutyX).

## As 10 leis do designer

### 1. Lenis SEMPRE (é a assinatura invisível)
O scroll com inércia é o que separa "site" de "experiência" no primeiro segundo. Não é negociável em nenhum projeto dele.

### 2. Uma ou duas fontes premium — NUNCA três
| Uso | O que ele faz | Exemplos vistos |
|---|---|---|
| Corpo/UI | 1 grotesk premium | PP Neue Montreal (6 sites!), Lay Grotesk (2), Suisse, Sohne, Satoshi, Matter |
| Display | a MESMA grotesk maior, OU 1 display de personalidade | Salmond, Friend, SK Modernist, Work Sans var. |
| Acento técnico | mono em micro-labels | Fragment Mono (2 sites) |
| Luxo/wellness | serif THIN de alto contraste | Aime (2 sites), TT Ramillas |
| Contraste dramático | grotesk + caligráfica | Neue Haas + Vivaldi (BanXhies) |

Regra prática: **grotesk de trabalho + (opcional) 1 voz de personalidade**. Fontes de foundry (Pangram Pangram etc.), nunca fonte de sistema genérica. *(Equivalente grátis que já validamos: Archivo + Anton + mono do sistema.)*

### 3. Dois arquétipos de hero — escolha UM
- **A) "Frase editorial"** (11 dos 20): 3-8 palavras, **4-6vw** (58-85px), peso 300-500, lh 0.9-1.05, letter-spacing levemente negativo, sentence case. Sóbrio, confiante.
- **B) "Wordmark monumental"** (6 dos 20): **1 palavra, 8-21vw** (85-302px!), lh 0.7-0.85, letter-spacing MUITO negativo (-4 a -27px), uppercase. Thin = luxo (Amrit 8vw), Bold = impacto (OXI 21vw, Monolith 19.8vw). O nome da marca É o hero.

### 4. Paleta: neutro + 1 cor de assinatura racionada
- Base: **quase-preto** `rgb(1-13)` OU **neutro claro** (bege/creme/cinza `rgb(212-242)`). Nunca #000/#fff puros (confere com nossa regra).
- **1 cor viva de assinatura, usada em 1-3 seções no máximo**: amarelo #FBAA19 (OneTech), vermelho #FC3636 (BanXhies), azul #009BCE (Q-Refinish), azul #044AB3 (Cantor8), laranja/âmbar (HT). A cor rara é o que a torna memorável.
- Setor dita a base: tech/indústria/tattoo = escura · wellness/luxo/food = clara terrosa.

### 5. Vídeo é a mídia rainha (não 3D, não ilustração)
- **Loops mudos como background**: `autoplay muted loop playsinline`. Média ~5 por site; Brant tem **20**, Pasha **18**, Frequency 14.
- Variante: vídeo **em hover/in-view** (portfólios — Kieran, Frequency): carrega pausado, dá play na interação.
- Streaming Mux/m3u8 quando o vídeo é longo (Diamond Rose).
- **Frame-scrub é raro e cirúrgico**: só 2/20 (Diamond Rose com 203 frames; HT com Lottie de 16MB). É o efeito-assinatura de UM momento, não o prato principal.
- Canvas/WebGL: 1 por site em metade deles (efeito pontual); Three.js real em só 1 (MyHealthPrac).
- POUCAS fotos estáticas (média ~50 imgs) — vídeo curto substitui galeria.

### 6. Páginas longas, seções cheias
7 a 22 telas de altura (média **~14 telas**), 6-18 seções. Cada seção é um "slide" quase-fullscreen com UMA ideia. A home é uma narrativa, não um índice.

### 7. Sticky em tudo, pin com moderação
`position: sticky` aparece em 17/20 (até 11 elementos/site) — mídia que fica, textos que passam por cima, headers de coluna. **Pin real do ScrollTrigger: no máximo 1 por página** (6 sites têm exatamente 1 pin-spacer). Confirma nossa regra "1 pin forte por página".

### 8. Marquee é o tempero da casa
12/20 têm marquee/ticker — às vezes MUITAS instâncias (OneTech 54, Kieran 49, BanXhies 32): logos, comandos, títulos repetidos, listas de serviços. Loop infinito CSS, pausa no hover.

### 9. O que ele quase NUNCA usa (disciplina)
- Preloader: 1/20. Cursor custom: 1/20. Carrossel com lib (Swiper): 1/20. Barba/transições de página: 0. Locomotive: 0 (Lenis venceu).
- Tradução: **nada de firula que atrasa o primeiro paint**. A sofisticação está no scroll, não na entrada.

### 10. Peso sob controle
Requests 15-120 na maioria (média ~75). Vídeos comprimidos no CDN, poucas imagens, fonts woff2. As páginas longas carregam por partes (lazy natural do Webflow). Bate com nosso budget: ≤2MB primeira carga.

## Padrões especiais no repertório
- **Página-portal** (Armur): uma "cortina" de 1 tela com cursor custom antes do site principal — cinema puro. Usar quando a marca é experiência (filme, evento, drop).
- **Fontes batizadas** (Q-Industrial): a família da marca renomeada (Q-L/Q-R/Q-M) — detalhe de sistema de design levado a sério.
- **Duas irmãs, mesma mente** (Q-Refinish/Q-Industrial; Diamond Rose/Frequency): mesmo esqueleto, pele diferente — ele REUSA a própria fórmula entre clientes. É literalmente o que esta pasta permite fazer.

## A fórmula-mestre (cole no início de qualquer projeto)

```
1 pilha      → Webflow-like (ou HTML puro) + Lenis + GSAP/ST (+ SplitType)
2 fontes     → grotesk premium + (opcional) 1 voz [serif thin | display | mono | script]
2 cores      → base neutra (quase-preto OU claro terroso) + 1 assinatura viva racionada
1 hero       → frase editorial 4-6vw OU wordmark monumental 8-21vw
~14 telas    → seções-slide de 1 ideia, sticky por toda parte
vídeo        → loops mudos de fundo (o "3D barato" que sempre funciona)
1 pin        → um único momento pinado/scrubado de assinatura
temperos     → marquee(s), micro-labels mono, 1 canvas de efeito
zero         → preloader, cursor custom, carrossel, popup
```

O nosso método DutyX (`dutyx/_blocos/site-foda/lp-3d-scrollytelling.md`) já cobre o "COMO" de quase tudo isso — esta pasta é o **calibre de gosto** pra decidir O QUÊ usar em cada projeto. Receitas específicas: `receitas-codigo.md`.
