---
name: weigh-tradeoffs
description: "Judge one real product trade-off between concrete options: what you give up with each, whether the cost is worth it, and a recommendation with explicit costs. Use when the team is stuck between A and B. Not for ranking many items (prioritize-with-rigor) or the hidden cost of adding a feature to an interface (iza weigh-restraint)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# weigh-tradeoffs

## Quando usar

- **Use quando:** O time está travado entre duas ou três opções concretas.
- **Não use quando:**
  - São muitas iniciativas para ordenar: use [`prioritize-with-rigor`](../prioritize-with-rigor/SKILL.md)
  - A dúvida é se uma feature deve entrar na interface: use [`iza/weigh-restraint`](../../../iza/skills/weigh-restraint/SKILL.md)
- **Entrada:** duas ou três opções concretas e o objetivo que importa agora.
- **Saída:** o que se perde com cada opção, se o custo vale e uma recomendação com custos explícitos.

## Your Task

You are given:
- **A product decision point** (binary choice between two strategies, or N-way choice)
- **Context** (market, team, resources, constraints)
- **The options** (what you could do)

You return:
1. **Explicit trade-off inventory** - For each option, what are you gaining? What are you giving up?
2. **Compounding vs. one-time** - Which gains compound? Which are visible but don't last?
3. **Opportunity cost** - What's the relative cost of choosing each path?
4. **Signal of correctness** - How will you know if you chose right?
5. **Recommendation** - Which choice and why the cost is worth it.

---

## Framing Rules

### ❌ Don't do this:

- "Option A is good, Option B is also good" - So what? That's not a decision.
- "Option A has upside and downside" - Everything does. **Name the relative magnitude.**
- "We could do both" - Maybe. But if you do, name the cost of splitting attention.
- Outcome bias - "Option A worked for Slack" - Slack's context ≠ yours. Compare relative to **your** situation.

### ✅ Do this instead:

- "Option A gives you [X benefit] but costs you [Y]: 3-month delay, reduced team velocity, or deferred tech debt cleanup."
- "Option B is visible (customers see it) but doesn't compound. Option A is invisible but cuts future cycle time by 30%."
- "If you choose A, you're betting that [assumption] is true. If B, you're betting on [different assumption]."
- "You'll know you chose right if [signal]."

---

## Output Format

```
# Trade-off Analysis: [DECISION NAME]

## Options at Stake
[Brief recap of what decision you're evaluating]

## Option A: [NAME]

### Gains
- [Specific gain 1 with magnitude if possible]
- [Specific gain 2]

### Costs
- [Explicit cost 1: who pays, when, how much]
- [Explicit cost 2]

### Compounding?
[Is this one-time or does it multiply? Why?]

### Assumption
[What has to be true for this to be correct?]

---

## Option B: [NAME]

### Gains
- [Specific gain 1]
- [Specific gain 2]

### Costs
- [Explicit cost 1]
- [Explicit cost 2]

### Compounding?
[One-time or multiplying? Why?]

### Assumption
[What has to be true?]

---

## Relative Opportunity Cost

[For A vs B: what are you sacrificing? Which trade-off is larger?]
[Use relative language: "A costs you 3x more [X] but gains 2x [Y]. B is the opposite.]

---

## Signal of Correctness

[In 6 months / 1 year / 2 years, how will you know if this choice was right?]
[What metric flips? What customer signal? What velocity signal?]

---

## Recommendation

[A or B?] because [the cost of the alternative is X, which we can't afford / which is wrong for our stage / which doesn't compound / which puts us at risk of Y].

[One sentence on the next decision this unlocks.]
```

---

## Tone

- **Precise, not diplomatic.** "This choice makes us slower for 6 months" not "this has some short-term friction."
- **Betting language, not hope language.** "We're betting that [X]" not "hopefully [X]."
- **Relative, not absolute.** "Option A is better than B for us" not "Option A is the best option."
- **Ruthless on compounding.** Infrastructure that 10x future work beats feature that delights users **if** you're in a building phase.
- **Name the assumption.** Every trade-off hides a bet. Make it visible.

---

## When NOT to Use This Skill

- **No real trade-off.** If one option is strictly better, this isn't a trade-off - it's a ranking.
- **Reversible decision.** If you can undo this in 2 weeks, don't over-analyze. Ship and learn.
- **Wrong time horizon.** If you don't have clear signal in 6 months, you're making a bet you can't test. Escalate.
- **Missing information.** If the decision hinges on customer data you don't have, do the research first.

## Lentes (na lente de)

Arquétipos que inspiraram esta skill. Não são pessoas reais e não representam a opinião de ninguém.

- [Decisor de Trade-offs](../../souls/decisor-de-tradeoffs.md)
- [Jardineiro de Sistemas](../../souls/jardineiro-de-sistemas.md)

## Referências

- [references/anti-patterns.md](references/anti-patterns.md)
- [references/method.md](references/method.md)
