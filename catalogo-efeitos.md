# Catálogo de efeitos — os nomes + o código

> O glossário pra você pedir animação por nome. Cada efeito: **o que é**, **quando usar** e o **snippet** (GSAP + ScrollTrigger + Lenis — a pilha da casa). Demo ao vivo dos 2 mais pedidos em `demos/stacking-e-wipe.html`. Código completo aplicado nos 5 sites de `../sites/` e na LP do DutyX.
>
> Base de tudo (colar 1 vez): ver `receitas-codigo.md §0`. Os snippets abaixo assumem `gsap`, `ScrollTrigger` e `lenis` já ligados.

---

## 🏛️ Os "grandes" — efeitos que estruturam a página

### 1. Stacking sections (cover / cortina vertical) ⭐
**Uma seção sobe e cobre a anterior**, que fica "presa" no topo. Sinônimos: *stacking cards*, *stack scroll*, *sticky stack*, *scroll stack*, *cover reveal*.
**Quando:** transição entre capítulos, dar peso a cada seção, sensação premium de "andar por camadas".
**Como:** `position: sticky` + fundo OPACO. A seção seguinte (mais pra baixo no HTML) pinta por cima da que está grudada. Painéis de 1 tela = versão limpa.
```css
.stack > section{ position:sticky; top:0; min-height:100vh; background:#000 /* opaco! */ }
/* seções > 1 tela: grudam pela BASE pra não cortar o rodapé delas */
.stack > section.alta{ top:auto; bottom:0 }
```
⚠️ TODAS as seções do stack precisam ser sticky — se uma for estática no meio, a anterior "reaparece" quando ela rola embora.

### 2. Clip-path reveal / wipe (cortina lateral) ⭐
**Conteúdo revelado por uma máscara que abre/fecha** — das laterais pro centro, de cima, em círculo. Sinônimos: *clip reveal*, *wipe*, *curtain wipe*, *reveal mask*.
**Quando:** entrada de imagem/seção com elegância; transição de página; "abrir a cortina".
**Como:** anima `clip-path: inset()` (ou `circle()`, `polygon()`).
```js
// abre das laterais pro centro, amarrado ao scroll
gsap.fromTo('.wipe', {clipPath:'inset(0 50% 0 50%)'}, {clipPath:'inset(0 0% 0 0%)', ease:'none',
  scrollTrigger:{trigger:'.wipe', start:'top 80%', end:'top 30%', scrub:true}});
// variações: inset(50% 0) = cortina de cima/baixo · circle(0%)→circle(75%) = íris
```

### 3. Pin + scrub (cena pinada / scrollytelling) ⭐
**A tela "trava" e a cena evolui** conforme você rola (o robô da DutyX, a lata do KAWA). Sinônimos: *pinned scene*, *scroll-scrub*, *sticky scene*.
**Quando:** contar uma micro-história com 1 objeto/ideia. **Máximo 1 por página** (regra do designer).
```js
gsap.timeline({scrollTrigger:{trigger:'.cena', start:'top top', end:'+=120%', scrub:1, pin:true}})
  .to('.objeto', {scale:1.3, rotate:10, ease:'none'}, 0)
  .to('.texto', {yPercent:-80, autoAlpha:0, ease:'none'}, 0);
```

### 4. Horizontal scroll (galeria pinada lateral)
**A página trava e o conteúdo corre pro lado** (galeria do BLOCO). Sinônimos: *horizontal pin*, *side-scroll gallery*.
```js
var track=document.querySelector('.htrack');
gsap.to(track, {x:()=>-(track.scrollWidth-innerWidth), ease:'none',
  scrollTrigger:{trigger:'.hsec', start:'top top', end:()=>'+='+(track.scrollWidth-innerWidth),
    scrub:1, pin:'.hpin', invalidateOnRefresh:true}});
```

### 5. Frame-scrub 3D (objeto que gira no scroll)
Sequência de frames num `<canvas>`, frame amarrado ao scroll (robô DutyX, jar Hungry Tiger). Pipeline completo (gera o objeto sem Blender): `../dutyx/_blocos/site-foda/lp-3d-scrollytelling.md`.

---

## ✨ Entrada e transição

### 6. Preloader (contador + cortina)
Cortina de abertura com % subindo; ao fim, sobe/some e dispara a entrada coreografada. Todos os 5 sites têm.
```js
lenis.stop();
gsap.set(chars,{yPercent:118}); // esconde a entrada real
var o={v:0};
gsap.timeline({onComplete:()=>{ pre.remove(); lenis.start(); }})
  .to(o,{v:100, duration:1, onUpdate:()=>num.textContent=Math.round(o.v)+'%'})
  .to('.pre__bar i',{scaleX:1, duration:1}, 0)
  .to('.pre',{yPercent:-100, duration:.7, ease:'power4.inOut'})
  .add(()=>gsap.to(chars,{yPercent:0, stagger:.03, ease:'power4.out'}), '-=.4');
```

### 7. Entrada coreografada (reveal on load)
Kicker → título → sub → botões entram em cascata (stagger) logo após o preloader. Já embutido no §6.

### 8. Page transition (cortina entre páginas)
Ao clicar num link, uma cortina cobre a tela, troca o conteúdo, e abre. É o §2 (wipe) aplicado à navegação. Sinônimo: *barba-style transition* (mas dá pra fazer sem Barba, só GSAP).

---

## 🔤 Texto

### 9. Char/word reveal (split text — letra por letra) ⭐
Título sobe **letra por letra** de dentro de uma máscara. Sinônimos: *split reveal*, *text stagger*, *mask reveal*.
```js
// divide em linhas (.ln overflow:hidden, white-space:nowrap) e letras (.ch)
gsap.fromTo(chars, {yPercent:115}, {yPercent:0, stagger:.02, ease:'none',
  scrollTrigger:{trigger:el, start:'top 94%', end:'top 48%', scrub:true}});
```
⚠️ `.ln{white-space:nowrap}` obrigatório → 2-3 palavras por linha.

### 10. Blur reveal (desfocado → nítido)
Texto/foto entra fora de foco e ganha nitidez (assinatura calma da VELA). Sinônimo: *focus-in*.
```js
gsap.fromTo(el, {filter:'blur(9px)', autoAlpha:0}, {filter:'blur(0px)', autoAlpha:1, ease:'none',
  scrollTrigger:{trigger:el, start:'top 88%', end:'top 55%', scrub:true}});
```

### 11. Glitch
Micro-tremidas/deslocamentos em elementos de acento (neons do NOVA9). Sinônimos: *rgb shift*, *datamosh-lite*.
```js
setInterval(()=>{ var el=acentos[Math.random()*acentos.length|0];
  gsap.timeline().to(el,{x:2,opacity:.55,duration:.05}).to(el,{x:-2,duration:.05}).to(el,{x:0,duration:.05});
}, 2600);
```

---

## 🖱️ Interação e ambiente

### 12. Reveal on scroll (rise / fade-up) ⭐
O básico que faz tudo "subir" ao entrar. **Scrubado** (amarrado à barra) = feel premium; **once** = clássico.
```js
gsap.fromTo(el, {y:50, autoAlpha:0}, {y:0, autoAlpha:1, ease:'none',
  scrollTrigger:{trigger:el, start:'top 92%', end:'top 64%', scrub:true}});
```

### 13. Parallax
Camadas em velocidades diferentes = profundidade. Fundo mais lento, foto deslizando dentro da moldura.
```js
gsap.fromTo(img, {yPercent:-8}, {yPercent:8, ease:'none',
  scrollTrigger:{trigger:img.parentElement, start:'top bottom', end:'bottom top', scrub:true}});
```

### 14. Velocity skew (reage à velocidade do scroll) ⭐
Marquees/elementos **entortam** quanto mais rápido você rola. Assinatura viva.
```js
var q=gsap.quickTo('.mq__t','skewX',{duration:.35, ease:'power2'});
lenis.on('scroll', e=> q(gsap.utils.clamp(-12,12,(e.velocity||0)*.5)) );
```

### 15. Magnetic button (botão que atrai o mouse)
O botão "cola" no cursor quando você chega perto. Sinônimo: *magnetic hover*.
```js
var qx=gsap.quickTo(btn,'x',{duration:.4,ease:'power3'}), qy=gsap.quickTo(btn,'y',{duration:.4,ease:'power3'});
btn.addEventListener('mousemove', e=>{ var r=btn.getBoundingClientRect();
  qx((e.clientX-r.left-r.width/2)*.3); qy((e.clientY-r.top-r.height/2)*.3); });
btn.addEventListener('mouseleave', ()=>{ qx(0); qy(0); });
```

### 16. Custom cursor (cursor próprio)
Bolinha que segue o mouse e cresce nos links (NOVA9, Armur). Sinônimo: *follower cursor*.
```js
var qx=gsap.quickTo('.cursor','x',{duration:.22,ease:'power3'}), qy=gsap.quickTo('.cursor','y',{duration:.22,ease:'power3'});
addEventListener('pointermove', e=>{ qx(e.clientX); qy(e.clientY); }, {passive:true});
```

### 17. Ken Burns (foto que respira)
Zoom lento e infinito nas imagens — nada fica 100% parado. Sinônimo: *slow zoom*.
```js
gsap.to(img, {scale:1.08, duration:6, ease:'sine.inOut', yoyo:true, repeat:-1});
```

### 18. Float (objeto flutuando)
Sobe e desce eternamente (a lata do KAWA, o tênis do NOVA9). Sinônimo: *bob*.
```js
gsap.to('.obj', {y:-16, duration:2.6, ease:'sine.inOut', yoyo:true, repeat:-1});
```

---

## 🔢 Dados e ritmo

### 19. Counter / count-up (número que sobe)
Contador anima de 0 até o valor quando entra na tela (métricas do BLOCO).
```js
var obj={v:0};
ScrollTrigger.create({trigger:el, start:'top 85%', once:true, onEnter:()=>
  gsap.to(obj,{v:+el.dataset.count, duration:1.4, ease:'power2.out',
    onUpdate:()=>el.textContent=Math.round(obj.v)}) });
```

### 20. Marquee (faixa infinita)
Texto/logos em loop horizontal, pausa no hover. Combina com §14 (velocity skew). Variação: 2 faixas em direções opostas.
```css
.mq__t{ display:flex; width:max-content; animation:mqx 24s linear infinite }
@keyframes mqx{ to{ transform:translateX(-50%) } }  /* conteúdo duplicado 2× */
```

### 21. Draw SVG (linha que se desenha)
Um traço que "se desenha" no scroll — a rota do PICO, sublinhados. Sinônimo: *line draw / stroke reveal*.
```js
var L=path.getTotalLength(); gsap.set(path,{strokeDasharray:L, strokeDashoffset:L});
gsap.to(path,{strokeDashoffset:0, ease:'none',
  scrollTrigger:{trigger:path, start:'top 85%', end:'bottom 45%', scrub:true}});
// bônus: bolinha viajando na linha → path.getPointAtLength(L*progress) no onUpdate
```

### 22. Color morph (fundo troca de cor entre seções)
O `body`/seção muda de cor ao cruzar um marco (KAWA).
```js
ScrollTrigger.create({trigger:'#sec2', start:'top 55%', end:'bottom 55%',
  onEnter:()=>gsap.to('body',{backgroundColor:'#ECE9DA', duration:.7}),
  onLeaveBack:()=>gsap.to('body',{backgroundColor:'#F4F1E8', duration:.7}) });
```

---

## Como escolher a dose (a régua do designer)
- **1 pin/scrub forte por página** (§3 ou §5) — o resto é tempero.
- Stacking (§1) OU horizontal (§4) como "coluna vertebral" de uma seção — não os dois juntos.
- Ambiente sempre ligado (§14, 17, 18, 20) = a página "respira" sem pesar.
- Entrada (§6, 7, 9) define a primeira impressão — capriche.
- Acessibilidade: em **site de cliente**, respeite `prefers-reduced-motion` com versão calma. Em **demo/portfólio**, motion sempre ligado (`?motion=off` pra desligar).
