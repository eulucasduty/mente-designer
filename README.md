# mente-designer/ — o cérebro por trás de 20 sites de referência

> **Instalar como skill do Claude Code:** clone este repo dentro de `.claude/skills/` do seu projeto (ou de `~/.claude/skills/` para usar em todos):
> ```bash
> git clone https://github.com/eulucasduty/mente-designer .claude/skills/mente-designer
> ```
> O `SKILL.md` faz o Claude carregar este DNA automaticamente quando você pedir landing pages animadas, scrollytelling ou efeitos de scroll.

Engenharia reversa (via Chrome DevTools, jul/2026) de 20 sites do portfólio de um designer de elite — Cantor8, Ponder AI, Haven Foods, Diamond Rose, OXI, Monolith, Hungry Tiger e outros. Esta pasta destila **como ele pensa e constrói**, pra gente criar sites nesse nível com qualquer marca.

> **Ética/uso:** aqui só existem TÉCNICAS, PROPORÇÕES e PADRÕES medidos — nenhum asset, copy ou identidade de terceiros. Todo site novo sai 100% com a marca do cliente. Estudar estrutura = sim; copiar conteúdo = nunca.

## Arquivos

| Arquivo | O que é | Quando abrir |
|---|---|---|
| **`dna.md`** | A mente: as 10 leis + a fórmula-mestre | SEMPRE, antes de qualquer projeto |
| **`fichas-por-site.md`** | Tabela dos 20 sites + leituras transversais | Pra escolher referência por setor/vibe |
| **`receitas-codigo.md`** | Os padrões dele em código, com calibres medidos | Durante a construção |
| **`catalogo-efeitos.md`** | **Glossário nomeado dos 22 efeitos** (stacking, wipe, pin, ken burns, velocity skew…) com código | Pra pedir animação por nome |
| **`demos/stacking-e-wipe.html`** | **Demo AO VIVO** do stacking (cortina vertical) + wipe (lateral) | `node server.mjs` → :8091 |
| **`data/fingerprints.json`** | Dados brutos das 20 medições | Consulta fina / máquina |

> **Ver as animações ao vivo:** `node server.mjs` (dentro de `mente-designer/`) → abra **http://localhost:8091/demos/stacking-e-wipe.html**.

## Como usar num projeto novo (fluxo de 5 passos)

1. **Leia `dna.md`** (5 min) — internalize a fórmula-mestre.
2. **Escolha o esqueleto por setor** em `fichas-por-site.md`: tech/IA → Ponder/Cantor8 · luxo/wellness → Diamond Rose/Amrit · food → Haven/HT · indústria → OneTech/Q-* · portfólio → Kieran/Pasha · experiência → Armur (portal).
3. **Decida os 4 eixos** (é isso que o designer decide primeiro):
   - Hero: **frase editorial** (4-6vw) ou **wordmark monumental** (8-21vw)?
   - Base: **quase-preta** ou **clara terrosa**? + qual **cor de assinatura** (racionada)?
   - Fontes: qual grotesk de trabalho + qual voz de personalidade (serif thin / display / mono / script)?
   - Mídia-rainha: **vídeo-loop mudo** (padrão dele) ou frame-scrub 3D (nosso diferencial)?
4. **Monte com as receitas**: `receitas-codigo.md` (padrões dele) + `dutyx/_blocos/site-foda/lp-3d-scrollytelling.md` (nosso scrolltelling completo com templates).
5. **Feche no checklist** do `dna.md` (lei 9 e 10): zero firula de entrada, 1 pin, ~14 telas, peso sob controle.

## O resumo do resumo

A mágica dele **não é ferramenta secreta** — é disciplina numa fórmula única: **Webflow + Lenis (20/20) + GSAP/ScrollTrigger**, 2 fontes premium, base neutra + 1 cor rara, vídeo-loop mudo como mídia principal, páginas de ~14 telas com sticky por toda parte, 1 único pin de assinatura e marquees de tempero. Nós já dominamos essa pilha (LP do DutyX) — esta pasta é o calibre de gosto pra repetir em qualquer cliente.
