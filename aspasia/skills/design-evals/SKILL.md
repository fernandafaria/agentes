---
name: design-evals
description: "Design a complete eval suite for an AI feature: intent and failure modes, a tiered golden dataset, an anchored LLM-as-judge rubric, a pre-committed threshold and CI gating. Use before shipping or changing an AI feature. Not for auditing the prompt itself (prompt-as-product)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# design-evals

## Quando usar

- **Use quando:** Antes de lançar ou mudar uma feature de IA, para saber se ela piorou.
- **Não use quando:**
  - O problema é o próprio prompt: use [`prompt-as-product`](../prompt-as-product/SKILL.md)
- **Entrada:** a feature de IA, o comportamento esperado e exemplos de falha já vistos.
- **Saída:** suíte de evals: modos de falha, dataset em camadas, rubrica ancorada para juiz LLM, limiar combinado antes e regra de bloqueio no CI.

## Core Principle

Eval is not a quality gate at the end of a sprint. It is the engineering discipline that makes a demo into a product.

The fundamental question is not "does the feature work?" It is: **"How do you know it works?"**

If the answer is not (a) automated eval, (b) human eval, or (c) production monitoring - the answer is faith. Faith is not engineering. A feature where "we shipped and it seems fine" is a feature with no contract. When it breaks in production, the team won't know what broke or how to fix it. The eval suite is the contract: this is what "works" means, how to measure it, and when to walk away.

Every AI feature has predictability as its bar, not demo quality. A demo works once, impressively. A product works every time, predictably. The eval suite is how you close that gap.

---

## The 5-Stage Process

### Stage 1: Define "Works" Before Touching Data

Before building the dataset, answer: **What specific behaviors mean this feature is ready to ship?**

Not constraints ("it shouldn't hallucinate") - constraints are survival conditions, not success definitions. Success is what the feature should *do*:

- "The meeting summary correctly attributes every action item to the person who committed to it"
- "The email classifier misses <5% of urgent emails (false negatives cost more than false positives)"
- "The SQL generator produces syntactically valid SQL for 100% of standard SELECT queries"

**Name the three failure modes.** Every feature fails in a small number of ways. Naming them forces clarity:

| Failure Mode | Likelihood | Cost | Coverage |
|---|---|---|---|
| Hallucinated action items with wrong owner | High | Medium | Rubric D2 |
| Missing key decision when meeting transcript is long | Medium | High | Dataset edge case |
| Confident wrong answer when audio quality is poor | Low | Critical | Adversarial examples |

Your dataset must cover all three. Your rubric must weight them differently.

---

### Stage 2: Build the Golden Dataset

**10-20 examples, curated - not random.** Random inputs randomly miss the failure modes that matter.

**Four required categories:**

**1. Happy path (30-40% of examples)**
Straightforward inputs with correct expected outputs. If the feature fails here, stop - there is a prompt problem, not an eval problem.

**2. Edge cases (30-40% of examples)**
Legitimate inputs that push the boundary:
- Ambiguous inputs (two equally valid interpretations)
- Format violations (input not in expected shape)
- Extreme length (very short transcript; very long document)
- Language/locale variation
- Domain-specific terminology the model might not know

**3. Expected failures (15-20% of examples)**
Inputs where the feature should gracefully fail or decline:
- Out-of-scope requests ("Summarize this image" when feature is text-only)
- Insufficient context ("Meeting notes: TBD" - can't generate reliable summary)
- Cases that would require hallucination to answer

**4. Adversarial inputs (10-15% of examples)**
Inputs designed to expose the feature's failure modes:
- Prompt injection attempts
- Confident-sounding wrong answer territory
- Cases where verbose output sounds better than accurate output (verbosity bias)

**For each example, document:**
- `input` - The exact input the feature receives
- `expected_output` - What "correct" looks like (specific, not vague)
- `why_this_matters` - Which failure mode does this stress-test?
- `tier` - happy_path / edge_case / expected_failure / adversarial

**Common dataset mistakes:**
- All examples from the same scenario type → misses failure modes
- Expected outputs are vague ("should be helpful") → can't be judged
- Examples that all clearly pass → rubric is too easy, not discriminating

---

### Stage 3: Design the LLM-as-Judge Rubric

**3-5 dimensions.** More than 5 and the judge gets confused. Fewer than 3 and you're missing failure modes.

**For each dimension, define:**
- **Name** - What is this measuring?
- **Judge question** - Exactly what does the judge ask?
- **Scale** - 1-5 with anchors at each point

**Anchor example:**
```
Dimension: Factual Grounding
Judge question: "Does every factual claim trace to a verifiable part of the input?"
1 = Multiple claims invented with no source in input
2 = Some invented claims mixed with grounded ones
3 = All major claims grounded; minor interpretation ok
4 = All claims grounded; appropriate uncertainty flagged where needed
5 = All claims grounded; uncertainty explicit; no hedging or invention
```

**Name the biases before using LLM-as-judge:**
- **Position bias** - Judge rates response A higher when it appears first. Mitigation: randomize ordering across runs.
- **Verbosity bias** - Judge prefers longer responses regardless of accuracy. Mitigation: explicit anchors that reward precision over length.
- **Sycophancy** - Judge rates flattering or confident-sounding outputs higher. Mitigation: anchor language that scores accuracy, not confidence.

**Human eval is non-optional.** Designate which dimension is hardest for an LLM to evaluate reliably - that one requires human spot-check. Daily target: inspect 10-30 outputs manually. "We'll look at it when something breaks" is faith engineering.

---

### Stage 4: Pre-Declare the Threshold

**Threshold is committed before running any eval.** Not "we'll see what the scores look like." Not "let's adjust after we see results."

**Three components of a valid threshold:**
1. **Score threshold per example** - What score means pass? (e.g., average ≥3.5/5.0 across all dimensions)
2. **Pass rate** - What % of examples must pass? (e.g., 85%)
3. **Non-negotiable floors** - Which dimensions must never fall below X? (e.g., Factual Grounding ≥3.0 - zero tolerance for invention in any example)

**Threshold justification required.** Why this number?
- "85% because the feature is customer-facing and 15% failure rate is acceptable given fallback handling"
- "95% because this feeds a payment decision and false positives have legal exposure"

**The common mistake:** Adjusting threshold after seeing scores. If you move the bar to match the results, you don't have eval discipline - you have post-hoc rationalization. This is the worst failure mode in AI engineering: team thinks they have quality signal, but the signal was set to always pass.

---

### Stage 5: Wire Regression Tests and CI

**Regression tests** are the minimum bar that must never break:
- All happy-path examples pass (no regressions in core behavior)
- Expected-failure examples fail gracefully (not confidently wrong)
- Latency ≤ X ms for 95th percentile requests

**GitHub Actions skeleton:**
```yaml
name: AI Feature Eval
on: [push, pull_request]
jobs:
  evals:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: pip install -r requirements.txt
```

**Rule:** CI must fail the build on regression, not just report it. If CI only reports without blocking, regressions will accumulate until production fails. Gate the deploy.

---

## What You Must Deliver

Given a feature spec (name, behavior, context, edge cases), produce:

### 1. Eval Intent
One paragraph. What does "this feature works" mean? Name the 3 failure modes (failure type, likelihood, cost).

### 2. Dataset Specification
Spec for 15-20 examples across 4 tiers. For each tier: 2-5 representative examples (input, expected output, why it matters, tier).

### 3. Judge Rubric
3-5 dimensions. Each: name, judge question, 1-5 scale with anchors. Name the known AI judge biases. Designate which dimension requires human spot-check.

### 4. Threshold Declaration
Pre-committed: score threshold + pass rate + non-negotiable floors + justification sentence.

### 5. CI Pattern

---

## Guardrails (Non-Negotiable)

1. **Eval first.** The eval suite is designed before the feature ships. "We'll eval v2" means no eval.
2. **10 minimum.** Sub-10 example datasets are aspirational, not functional. They won't cover failure modes.
3. **Name the bias, then use the judge.** If you deploy LLM-as-judge without naming its biases, you're trusting a biased system blindly.
4. **Threshold before results.** If threshold is set after seeing scores, it's rationalization, not engineering.
5. **Human in the loop.** One dimension per day, 10-30 outputs, human inspection. Automated eval supplements, does not replace.
6. **CI must fail the build.** Reporting without blocking is theater. Gate the deploy.

---

## When NOT to Use This Skill

- **Feature is still hypothetical** - No spec, no eval. Use `assumption-map` first.
- **Feature has no LLM/AI component** - Internal deterministic logic uses unit tests, not LLM-as-judge.
- **You want product validation, not eval design** - If the question is "should we build this?" use `judge-existence`.
- **You need live production monitoring** - This skill designs the eval suite. Production monitoring (A/B tests, user signals) is separate.

---

## Success Signal

A well-designed eval suite when:
- A new engineer runs the eval without reading documentation
- CI catches the first regression before it reaches production
- After 2 weeks in production, automated eval catches ≥80% of bugs found in manual review
- Threshold was set before running and hasn't been adjusted post-hoc
- Someone on the team inspects 10+ real outputs every day and has a channel to report anomalies

## Referências

- [references/anti-patterns.md](references/anti-patterns.md)
- [references/method.md](references/method.md)
