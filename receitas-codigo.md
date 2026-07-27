# Receitas de código — os padrões dele, prontos pra usar

> Código original nosso, calibrado com as MEDIDAS reais extraídas dos 20 sites. As receitas de scrolltelling pesado (frame-scrub, cover effect, char-reveal, HUD, chips) já existem completas em `dutyx/_blocos/site-foda/lp-3d-scrollytelling.md` + `templates/` — aqui entram os padrões NOVOS que a análise revelou, e os calibres exatos.

## 0. O boot da pilha (idêntico em 20/20 sites)
```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.13.0/gsap.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.13.0/ScrollTrigger.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/lenis@1.1.14/dist/lenis.min.js"></script>
<script>
gsap.registerPlugin(ScrollTrigger);
const lenis = new Lenis({ duration: 1.1, lerp: 0.09, smoothWheel: true });
lenis.on('scroll', ScrollTrigger.update);
gsap.ticker.add(t => lenis.raf(t * 1000));
gsap.ticker.lagSmoothing(0);
</script>
```
Lição do Monolith: se só puder ter UMA lib, é o Lenis.

## 1. Vídeo-fundo mudo (o workhorse — visto em 16/20, até 20 por site)
```html
<div class="vbg">
  <video autoplay muted loop playsinline preload="metadata"
         poster="assets/img/poster.webp">
    <source src="assets/video/loop.mp4" type="video/mp4" />
  </video>
</div>
<style>
.vbg{position:absolute; inset:0; overflow:hidden; z-index:0}
.vbg video{width:100%; height:100%; object-fit:cover}
/* texto por cima sempre em camada própria + halo */
.vbg ~ .conteudo{position:relative; z-index:1; text-shadow:0 2px 24px rgba(0,0,0,.55)}
</style>
```
Regras dele: mudo SEMPRE (`muted` é o que permite autoplay), `playsinline` (iOS), poster leve, loop de 3-8s, MP4 h264 comprimido (CRF 28-32). Vários por página é ok SE forem curtos e lazy.

## 2. Vídeo que toca no hover / quando entra na tela (portfólios — Kieran, Frequency)
```js
document.querySelectorAll('video[data-hoverplay]').forEach(v => {
  v.muted = true; v.loop = true; v.preload = 'metadata';
  const on = () => v.play().catch(()=>{});
  const off = () => { v.pause(); };
  if (matchMedia('(pointer:fine)').matches) {
    v.closest('.card').addEventListener('mouseenter', on);
    v.closest('.card').addEventListener('mouseleave', off);
  } else {
    new IntersectionObserver(es => es.forEach(e => e.isIntersecting ? on() : off()),
      { threshold: .5 }).observe(v);   // mobile: toca quando 50% visível
  }
});
```

## 3. Hero "wordmark monumental" (OXI 21vw · Monolith 19.8vw · Amrit 8vw)
```html
<h1 class="wordmark">MARCA</h1>
<style>
.wordmark{
  font-family: var(--disp);
  font-size: clamp(6rem, 20vw, 24rem);   /* impacto: 18-21vw · luxo: 7-9vw */
  line-height: .72;                       /* eles usam .7-.85 */
  letter-spacing: -.045em;                /* SEMPRE negativo e forte */
  text-transform: uppercase;
  font-weight: 700;                       /* luxo: 300 numa serif thin */
  margin: 0;
}
</style>
```
Decisão: marca com nome curto e forte → wordmark. Nome longo/descritivo → hero-frase (4-6vw, lh .9-1.05, sentence case, peso 300-500).

## 4. Marquee infinito (12/20 sites; OneTech tem 54)
```html
<div class="mq" aria-hidden="true"><div class="mq__t">
  <span>ITEM · </span><span>ITEM · </span><span>ITEM · </span><span>ITEM · </span>
  <span>ITEM · </span><span>ITEM · </span><span>ITEM · </span><span>ITEM · </span>
</div></div>
<style>
.mq{overflow:hidden}
.mq__t{display:flex; gap:0; width:max-content; animation:mqx 24s linear infinite}
.mq:hover .mq__t{animation-play-state:paused}
@keyframes mqx{to{transform:translateX(-50%)}}
@media (prefers-reduced-motion: reduce){ .mq__t{animation:none} }
</style>
```
Conteúdo duplicado 2× pro loop fechar. Variação dele: 2 marquees em direções opostas, um atrás do outro.

## 5. Seção de assinatura colorida (a cor rara — OneTech amarela, BanXhies vermelha, Q-Refinish azul)
```css
:root{ --assinatura:#FBAA19; --sobre-assinatura:#141414; }
.sec--assinatura{ background:var(--assinatura); color:var(--sobre-assinatura); }
```
Regra de racionamento: a cor viva aparece em **1-3 seções** e nos micro-acentos (setas, brackets, barra de progresso). O resto é neutro. É a escassez que cria a memória.

## 6. Sticky-parade (o esqueleto das seções longas dele)
```css
/* mídia gruda, texto desfila — visto em 17/20 (até 11 stickies) */
.dupla{ display:grid; grid-template-columns:1fr 1fr; gap:64px }
.dupla__media{ position:sticky; top:0; height:100svh; display:grid; place-items:center }
.dupla__fluxo{ /* vários blocos de 100svh que passam rolando */ }
```
E a versão "seções que se cobrem" (stacking cover) está pronta no nosso `lp-3d-scrollytelling.md` (movimento 7).

## 7. Página-portal (Armur — a cortina de cinema)
Uma rota `/` de **1 tela**: fundo escuro, wordmark, 1 vídeo/imagem, cursor custom, UM link "entrar". O site real vive em `/home`. Quando usar: filme, evento, drop de produto, qualquer marca cuja promessa é *experiência*.
```js
// cursor custom mínimo (só desktop)
if (matchMedia('(pointer:fine)').matches) {
  const c = Object.assign(document.createElement('div'), { className:'cursor' });
  document.body.append(c);
  const qx = gsap.quickTo(c, 'x', {duration:.25, ease:'power3'}),
        qy = gsap.quickTo(c, 'y', {duration:.25, ease:'power3'});
  addEventListener('pointermove', e => { qx(e.clientX); qy(e.clientY); }, {passive:true});
}
```
```css
.cursor{position:fixed; top:-12px; left:-12px; width:24px; height:24px; border-radius:50%;
  border:1.5px solid #fff; pointer-events:none; z-index:99; mix-blend-mode:difference}
```

## 8. Frame-scrub e Lottie scrubada (os 2 raros — Diamond Rose e HT)
Já temos o pipeline completo e MELHOR (gera o objeto 3D sem Blender):
- `dutyx/_blocos/site-foda/templates/gerador-mascote-3d.html` (+ `assar-frames.mjs`)
- Runtime scrub: movimento 7 do `lp-3d-scrollytelling.md`
Calibres da análise: Diamond Rose usa ~203 frames (acima do nosso budget — nós ficamos em 60-72 e roda melhor); HT usa Lottie de 16MB (pesado — nosso webp-scrub entrega igual com 1MB).

## 9. Micro-labels mono (Cantor8, OXI — o "tempero técnico")
```css
.label-mono{ font-family:ui-monospace, monospace; font-size:11px;
  letter-spacing:.18em; text-transform:uppercase; opacity:.65 }
/* usos vistos: coordenadas de canto, [ 042% ], FIG. 01, nº de seção 01/08 */
```

## 10. SplitType nos títulos (9/20) — reveal por linha
```js
document.querySelectorAll('[data-split]').forEach(el => {
  const s = new SplitType(el, { types: 'lines,words' });
  gsap.from(s.words, { yPercent: 110, duration:.8, stagger:.04, ease:'power4.out',
    scrollTrigger:{ trigger: el, start:'top 85%', once:true } });
});
```
(Nossa versão scrubada letra-a-letra — mais viva — está no playbook DutyX; esta é a one-shot clássica dele.)

## Calibres rápidos (números medidos, cole no CSS)
```css
:root{
  /* tipografia */
  --hero-frase: clamp(2.6rem, 5vw, 5.5rem);      /* lh .9-1.05, ls -.01em */
  --hero-wordmark: clamp(6rem, 20vw, 22rem);     /* lh .72, ls -.045em */
  --h2-secao: clamp(2.2rem, 4vw, 4.5rem);
  /* bases neutras vistas */
  --preto-1:#010101; --preto-2:#0D0D0D;
  --claro-1:#F1F1F1; --claro-2:#E6E6E6;
  --terroso-1:#DFD7C9; --terroso-2:#EDE0D4; --terroso-3:#FFF8EA;
}
/* página: mire ~12-16 telas de altura, 8-14 seções de 1 ideia */
```
