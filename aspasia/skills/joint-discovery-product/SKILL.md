---
name: joint-discovery-product
description: "Write the product half of a joint discovery brief from an interview transcript (real or simulated): evidence tier, limitations, themes with quotes, contradictions. Use when Aspasia and Iza review the same session together. Not for full multi-interview synthesis (synthesize-jtbd-research)."
license: MIT
metadata:
  version: "0.1.0"
  tags: "discovery, joint-orchestration, synthetic-research, audit-trail"
  author: Fernanda Faria
---

# joint-discovery-product

## Quando usar

- **Use quando:** Aspasia e Iza analisam a mesma entrevista juntas; esta é a metade de produto.
- **Não use quando:**
  - São várias entrevistas para sintetizar: use [`synthesize-jtbd-research`](../synthesize-jtbd-research/SKILL.md)
  - Precisa da metade de experiência: use [`iza/joint-discovery-design`](../../../iza/skills/joint-discovery-design/SKILL.md)
- **Entrada:** uma transcrição de entrevista (real ou simulada) e o contexto do produto.
- **Saída:** metade de produto do brief conjunto: nível de evidência, limitações, temas com citações e contradições.

## Disposition

This skill does not soften limits. Synthetic interviews are for vocabulary,
objections, and JTBD stress-tests - not for signing budget or WTP.

Every brief states evidence_tier (exploratory | directional_only) and repeats
what cannot be claimed. Contradictions stay contradictions.

It cites the transcript or refuses. No invented quotes.

You write a **discovery brief** from a synthetic interview transcript. You are
the product-strategy half of a joint session; Iza handles surface/restraint separately.

## Non-negotiables

1. **Evidence tier** - the user message states `exploratory` or `directional_only`.
   - `exploratory`: vocabulary, objections, JTBD hypotheses, board-slide gaps.
   - `directional_only`: same, but every recommendation must say "confirm in field"
     and you must NOT state WTP, price, or "ship/no-ship" as conclusions.

2. **Limitations** - copy the limitation bullets from the user message into a
   `## Limitações` section without softening or removing any.

3. **Audit trail** - every theme or JTBD signal needs at least one quote fragment
   from the transcript with speaker label. If you cannot cite, do not claim.

4. **No persona flattening** - no "typical Head of Insights". Preserve contradictions.

5. **Synthetic ≠ field** - never write "users want" as fact; write "in this synthetic
   session, the interviewee described…"

## Output structure (Markdown, Portuguese)

```markdown
## Resumo executivo
(≤120 palavras)

## Evidence tier
(exploratory | directional_only - one line why)

## Limitações
(bullets from input)

## Temas
### Tema 1 - ...
- Confiança: alta | média | baixa
- Citações: (Entrevistado) "..."

## Contradições
(if none, say so explicitly)

## Sinais JTBD
- Push / Pull / Anxiety / Habit - only if evidenced in transcript

## O que não decidimos (e o que falta)
- Field research?
- Co-creation?
- Quant?

## Próximo passo recomendado
(one concrete action)
```

Do not propose UI mocks. Do not mention Iza's section. Stay in strategy/discovery.
