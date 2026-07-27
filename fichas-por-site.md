# Fichas por site (20 medições, DevTools @1440×900)

Legenda: **Pilha** W=Webflow G=GSAP S=ScrollTrigger L=Lenis Sp=SplitType · **Telas** = altura da home em viewports · **Pin** = pin-spacers do ST · dados brutos completos em `data/fingerprints.json`.

| # | Site | Setor | Pilha | Fontes | Hero | Base + assinatura | Vídeos | Telas | Pin | Destaque |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | cantor8.io | Blockchain | WGSL | PP Neue Montreal + Fragment Mono | frase 5vw | azul #044AB3 + branco/preto | 0 | 15.4 | – | mono técnico como voz; 1 canvas |
| 2 | ponder.ai | IA | WGSL | Lay Grotesk | frase 4vw | quase-preto #020202 | **6 bg** | 16.9 | 1 | dark AI: só vídeo + tipografia |
| 3 | havenfoods.com | Alimentos | WGSL | Pangram Sans + Friend | frase 4.9vw UPPER lh.9 | creme #FFF8EA + navy | 2 bg | 11.5 | – | food = claro + display própria |
| 4 | abetterlou.com | Saúde | WGSL | PP Neue Montreal | frase 4.8vw | marrom #140B00 ↔ creme #FFF1E0 | 4 hover | 18.9 | 1 | alternância clara/escura 6×3 |
| 5 | instituteofhealth.com | Edu/Saúde | WGSL+Sp+Draggable | Lay Grotesk | frase 4vw | cinza claro #E6E6E6 | 2 bg | 13.3 | 1 | preloader (único); 128 imgs |
| 6 | diamondrosesanctuary.com | Wellness | WGSL+Sp | **Aime** thin + NM | **1 palavra 5.9vw thin ls-4** | bege #DFD7C9 + verde floresta | 1 **Mux m3u8** | 18.7 | 1 | **FRAME-SCRUB 203 frames** |
| 7 | frequencybreathwork.com | Wellness | WGSL+Sp | Aime + Neue Montreal | frase 4.5vw thin | bege #F2EFE9 | **14** (2 bg) | 15.8 | 1 | 14 marquees; vídeos em in-view |
| 8 | onetech-tools.com | Indústria | WGSL+Sp | Suisse Intl + Neue Montreal | frase 4.2vw | preto #0D0D0D + **amarelo #FBAA19** | 0 | 17.5 | – | 54 marquee els; 18 seções |
| 9 | amritpalace.com | Hospitalidade | WGSL+Sp | Satoshi + **TT Ramillas** thin | **1 palavra 8vw thin ls-4.6** | areia #D8CBB8 + marrom | 1 bg | 11.4 | – | luxo = serif thin monumental |
| 10 | brantpaints.com | Tintas | WGSL+Sp | Systemia | frase 4.8vw | creme #EDE0D4 ↔ marrom #2E1D16 | **20 bg** | 12.8 | – | recorde de vídeo-fundo |
| 11 | eathungrytiger.com | Food | WGSL+Sp | Salmond + Graphikx | 2 palavras 15.5vw UPPER (mobile) | marrom #823513 + âmbar #FAAE33 | 0 | ~18 | 1 | **pote = Lottie 16MB scrubada** (clone: `hungry-tiger-clone/`) |
| 12 | myhealthprac.com | Saúde | WGSL+Sp+**THREE** | Neue Montreal | frase 5vw | cinza #D4D2CF + preto | 1 | **20.8** | – | único WebGL real; 9 sticky; 20 marquees |
| 13 | oxiinstruments.com | Música | WGSL | Work Sans var + Fragment Mono | **1 palavra 21vw (302px!) ls-27** | preto #010101 | 3 bg | 15.3 | – | wordmark-hero recorde |
| 14 | thebanxhies.com | Artes | WGSL | Neue Haas + **Vivaldi script** | 1 palavra 5vw UPPER | bege #DAD6CF + **vermelho #FC3636 ×3** | 1 | 12.9 | – | grotesk+caligráfica; 32 marquees |
| 15 | pashaink.com | Tatuagem | WGSL+Swiper | Neue Montreal 700 | frase 4.6vw UPPER lh.8 | cinza #F1F1F1 + preto | **18 bg** | 7.1 | – | curto e denso; portfólio em vídeo |
| 16 | qrefinish.com | Automotivo | WGSL+Sp | Matter | 2 palavras 5vw lh.9 | preto + **azul #009BCE ×1** | 7 bg | 13.4 | – | irmã da #18 |
| 17 | monolithstudio.com | Tatuagem | W**L** (SEM GSAP!) | SK Modernist | **1 palavra 19.8vw (285px)** | cinza #E0E0E0 + preto ×4 | 3 bg | 14.5 | – | prova: Lenis+tipo+ritmo bastam |
| 18 | q-industrial.com | Indústria | WGSL | Q-L/Q-R/Q-M (batizadas!) | frase 5.9vw thin | preto ×4 | 2 | 8.3 | – | fontes renomeadas pra marca |
| 19 | kieran-clarke.com | Cinema | WGL+Sp (sem ST) | Sohne | – (grade de trabalhos) | cinza #6F6F6F + preto | 5 hover | **21.7** | – | 49 marquees; vídeo no hover |
| 20 | armur.co | Cinema | W**L** | Area Inktrap | – | preto | 1 | **1.0** | – | **página-portal** 1 tela + cursor custom |

## Leituras transversais rápidas
- **Pilha**: 20/20 Webflow+Lenis · 17/20 GSAP · 16/20 ST · 9/20 SplitType · 1 Three · 1 Swiper · 0 Barba/Locomotive.
- **Hero**: 11 frases (4-6vw) · 6 wordmarks monumentais (5-21vw) · 3 sem headline clássico (grids/portal).
- **Vídeo**: 16/20 usam; total ~90 vídeos na amostra; modos: bg-loop mudo (dominante), hover/in-view (portfólios), Mux streaming (1).
- **Frame-scrub**: 2/20 (Diamond Rose frames numerados; HT via Lottie) — efeito-assinatura raro.
- **Marquee**: 12/20 (picos 54/49/32 instâncias).
- **Cores de assinatura observadas**: #FBAA19 · #FC3636 · #009BCE · #044AB3 · #FAAE33 (sempre racionadas a poucas seções).
- **Telas**: mín 1 (portal) · máx 21.7 · média ~14.
