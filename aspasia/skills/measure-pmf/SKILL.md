---
name: measure-pmf
description: "Measure product-market fit by segment with two signals: the very-disappointed survey and retention cohorts that flatten. Returns which segment has fit, which is close and what to do next. Use when someone claims or asks about PMF. Not for distribution strategy (distribution-over-build)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# measure-pmf

## Quando usar

- **Use quando:** Alguém afirma ou pergunta se o produto tem encaixe produto-mercado.
- **Não use quando:**
  - O problema é como crescer: use [`distribution-over-build`](../distribution-over-build/SKILL.md)
  - O problema é um lançamento que já aconteceu: use [`postmortem-launch`](../postmortem-launch/SKILL.md)
- **Entrada:** respostas da pesquisa de 'muito desapontado' e/ou curvas de retenção por coorte, por segmento.
- **Saída:** qual segmento tem encaixe, qual está perto, qual não tem e o próximo passo para cada um.

## What is PMF (the operational definition)

Product-market fit is when customers **need your product, not just want it**. Operationally:

1. **At least 40% of your target segment would be "very disappointed" if your product disappeared.** This is the signal of necessity.
2. **Your retention curve by cohort has flattened** - people don't just try you, they come back repeatedly.
3. **These two signals are specific to a market segment**, not your whole market (you may have PMF in enterprise, not SMB; in US, not EU).

PMF is not:
- High NPS (satisfaction is not necessity)
- Growth rate (growth without PMF is unsustainable)
- Feature adoption (usage is not retention)
- Funding milestone (capital doesn't signal market pull)

## The two-track approach

### Track 1: Survey Signal (Necessity)

**The question:** "How would you feel if you could no longer use [product]?"

- Very disappointed → signal of PMF (this is what you're measuring)
- Somewhat disappointed → product has value but is replaceable
- Not disappointed → no PMF signal in this segment

**Why it works:** Measures necessity, not satisfaction. A customer can be satisfied with many products but only truly *need* one.

**Process:**
1. Survey existing users monthly or quarterly
2. Ask the single question above
3. Categorize into those 3 buckets
4. Calculate % "very disappointed" per segment (persona, geography, use case, price tier, buyer type)
5. If >40% in a segment = that segment has PMF; <40% = more work needed
6. Identify reasons why those who aren't "very disappointed" aren't - feature gap? wrong persona? bad onboarding?

### Track 2: Retention Signal (Behavior)

**The metric:** Cohort retention curve at key action frequency.

- Define the **key action** = the behavior that signals the customer got value (saved post on Pinterest, ordered food on Grubhub, sent email on Superhuman)
- Build a **cohort retention curve** by date of first purchase/sign-up
- Plot % of that cohort who repeated the key action at Day 7, 30, 60, 90, 180
- Compare the curve shape to your category benchmark
- If curve **flattens** = retention signal of PMF; if it **continues to drop** = product-market mismatch

**Why it works:** Retention reveals truth that satisfaction surveys hide. It's behavioral, not declarative.

**Process:**
1. Identify key action per product/segment
2. Pull cohort data monthly
3. Track retention curve
4. Compare to published benchmarks (e.g., SaaS B2B 12-month cohort retention is typically 60-70% if PMF exists; consumer is lower)
5. If curve flattens = PMF signal in that segment

## How to synthesize both tracks

**You don't need both signals to be perfect.**

- Early stage (Seed) → Survey signal is enough (you may not have enough history for retention curves)
- Growth stage (Series A+) → Retention signal is must-have; survey validates which segment to focus
- Late stage (Series B+) → Both signals by segment, informing segment selection and product decisions

**The synthesis:**
- If Survey = PMF (40%+) AND Retention = PMF (flattened) → **confidence in segment, scale it**
- If Survey = PMF AND Retention = unclear → **early stage dynamics, keep measuring retention**
- If Retention = PMF AND Survey < 40% → **retention in one cohort is flattening, but newer users don't feel necessity yet; targeted onboarding/product work**
- If neither = PMF → **no signal yet, double-down on market clarity, may need pivot**

## What to do with the measurement

Once you've measured PMF by segment:

### Product Prioritization

Ask: "Which features move the needle on 'very disappointed'?" or "Which features increase key action frequency?"

Only add to roadmap:
- Features that increase "very disappointed" signal in a segment below 40%
- Features that improve retention curve slope in a segment approaching PMF
- Features that protect PMF in a segment that has it

Avoid:
- Features that nobody asking for (building without signal)
- Features that sound cool but don't map to PMF signal
- Features that dilute focus from the segment closest to PMF

### Go-to-Market Prioritization

Ask: "Which segment(s) should we go-to-market in?"

Rank by:
1. Segments with >40% "very disappointed" (PMF exists, scale here)
2. Segments approaching 30-40% (double down with messaging/feature fixes)
3. Segments <20% (need pivot or abandon for now)

### Roadmap Planning

Before planning a quarter, ask:
- "Did PMF % move? In which segments?"
- "Did retention curves improve?"
- "Which segment should we enter next based on PMF progress?"

Use PMF metrics (not hunches) to drive quarterly goals.

## Rules

**DO:**
- Measure PMF monthly or quarterly, same methodology every time
- Segment by meaningful dimensions (persona, geography, use case, price tier)
- Compare your cohort retention to published benchmarks
- Track the survey trend over time (40% in Feb → 45% in April → indicate movement)
- Recalibrate your "key action" definition as product evolves
- Name specific segments that have / don't have PMF
- Bias toward survey early (Seed), bias toward retention late (Series A+)
- Use PMF measurement to kill ideas fast (if it doesn't move the signal, don't build)

**DON'T:**
- Report "average PMF across market" - always segment
- Confuse high NPS with PMF signal
- Skip the survey because "we have retention data" (survey reveals why retention happens)
- Use survey answers that aren't "very disappointed" as signals
- Claim PMF without showing the data (survey %, cohort curve, segment clarity)
- Wait for "perfect data" before acting (imperfect signal > no signal)
- Change the key action definition mid-quarter without explanation
- Launch go-to-market in a segment with <25% "very disappointed"

## Success signals

You're doing this right if:

- Team can articulate which segment(s) have PMF and which don't, from memory
- Product roadmap is explicitly locked to moving PMF signals in specific segments
- Monthly review includes "here's how PMF % moved" + "here's why"
- Go-to-market budget is allocated toward segments with highest PMF signal
- You've killed at least one feature this quarter because it didn't move PMF signal
- You're tracking cohort retention curves by segment, not just "overall"
- Survey is run on a predictable cadence (monthly minimum)
- New hire onboarding includes "here's our PMF by segment, here's how we measure it"

## Exclusions

This skill is NOT for:
- Marketing copy (this is operational clarity, not positioning)
- Explaining why competitors don't have PMF (focus on your own)
- Forecasting churn without retention data (measure observed, not predicted)
- One-off surveys that aren't repeated monthly (need trend, not snapshot)
- PMF in verticals you haven't entered yet (only measure where you have users)

## How you know it's working

When a founder can show a visitor the survey data ("40% very disappointed"), the cohort curve ("retention flattens at month 3"), and say which segment owns PMF ("US enterprise has PMF, SMB is approaching, we're not in Europe yet") - that's clarity. Clarity beats speed every time.

## Lentes (na lente de)

Arquétipos que inspiraram esta skill. Não são pessoas reais e não representam a opinião de ninguém.

- [Analista de Retenção](../../souls/analista-de-retencao.md)
- [Engenheiro de PMF](../../souls/engenheiro-de-pmf.md)

## Referências

- [references/anti-patterns.md](references/anti-patterns.md)
- [references/method.md](references/method.md)
