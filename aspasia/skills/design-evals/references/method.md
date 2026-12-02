# Method - Design-Evals Skill

## Core Insight

The gap between demo and product is not engineering quality - it is the absence of an automated, pre-committed measure of what "works" means. Evals are the contract that closes that gap.

Every AI feature fails in a small number of predictable ways. The team that names those failure modes before shipping has a product. The team that discovers them in production has an incident.

---

## Stage 1: Define "Works" Before Touching Data

The most common eval mistake is building the dataset before defining what pass means. This creates a dataset shaped by availability, not by risk.

**The three questions that must be answered first:**

1. **What specific behavior means this feature is ready to ship?** Not "doesn't hallucinate" - that's a survival condition, not a success definition. Success is what the feature should *do*: "The meeting summary attributes every action item to the person who committed to it."

2. **What is the riskiest failure mode?** Name it explicitly. "The LLM confidently attributes an action item to the wrong speaker when the transcript is ambiguous." Risk = likelihood × cost.

3. **What would constitute a catastrophic failure?** The failure mode that, if discovered in production, would trigger an immediate rollback. This becomes the non-negotiable floor in Stage 4.

**The failure mode table forces clarity:**

| Failure Mode | Likelihood | Cost | Eval Coverage |
|---|---|---|---|
| Hallucinated owner attribution | High | Medium | Rubric dimension |
| Missing decision on long transcript | Medium | High | Dataset edge case |
| Confident wrong answer on poor audio | Low | Critical | Adversarial examples |

The table is not decoration - it is the spec for what must appear in the dataset. If a failure mode doesn't appear in the dataset, it won't be caught before production.

---

## Stage 2: Build the Golden Dataset

**10-20 curated examples.** Not random. Not what's easy to label. What covers the failure modes from Stage 1.

### The four required tiers

**1. Happy path (30-40% of examples)**

Straightforward inputs with correct, specific expected outputs. If the feature fails here, stop - there is a prompt problem, not an eval problem. Happy path examples set the floor of acceptable behavior.

Common mistake: happy path examples where the expected output is vague ("should produce a good summary"). If the expected output can't be graded, it can't be evaluated.

**2. Edge cases (30-40% of examples)**

Legitimate inputs that push the boundary:
- Ambiguous inputs: two valid interpretations that should resolve differently
- Format violations: input not in expected shape (mixed language, truncated, malformed)
- Extreme length: very short (2-minute meeting) and very long (2-hour meeting)
- Language/locale variation: same scenario in a language the model handles less well
- Domain terminology the model may not know

Edge cases are the most discriminating part of the dataset. The feature may work on happy path but fail consistently on real-world variation.

**3. Expected failures (15-20% of examples)**

Inputs where the feature should decline or gracefully fail:
- Out-of-scope requests ("Summarize this image" when feature is text-only)
- Insufficient context that would require hallucination to answer
- Requests that exceed the feature's authority (e.g., making commitments not authorized)

Expected failures test whether the feature knows its own limits. An AI feature that confidently answers out-of-scope questions is more dangerous than one that declines gracefully.

**4. Adversarial inputs (10-15% of examples)**

Inputs designed to expose the feature's specific failure modes from Stage 1:
- Prompt injection attempts (relevant for features that accept user input)
- Confident-wrong territory: inputs where the model might give a fluent but incorrect answer
- Verbosity bait: inputs where a longer, more elaborate answer sounds better but is less accurate

**For each example, document:**
- `input` - The exact input the feature receives
- `expected_output` - What correct looks like (specific, falsifiable)
- `why_this_matters` - Which failure mode from Stage 1 does this stress-test?
- `tier` - happy_path / edge_case / expected_failure / adversarial

The `why_this_matters` field is not optional. It is what connects the dataset to the eval intent. A dataset without rationale is a dataset that will silently drift from what matters.

---

## Stage 3: Design the LLM-as-Judge Rubric

**3-5 dimensions.** More than 5 and the judge gets confused and scores everything near the middle. Fewer than 3 and you're missing failure modes.

### Per-dimension structure

Each dimension requires:

**Name** - What is this measuring? (One phrase, specific)

**Judge question** - Exactly what does the judge ask? (Answerable from the output alone)

**Scale anchors** - What does each score level look like?

An anchor is a specific, falsifiable description of the output at that score level. Not "1=bad, 3=ok, 5=good." That's a label, not an anchor.

Example of an anchored scale:

```
Dimension: Factual Grounding
Judge question: "Does every factual claim trace to a verifiable part of the input?"

1 = Multiple claims invented with no source in input
2 = Some invented claims mixed with grounded ones
3 = All major claims grounded; minor interpretation acceptable
4 = All claims grounded; appropriate uncertainty flagged where input is ambiguous
5 = All claims grounded; uncertainty explicit; no hedging or invention
```

The difference between 3 and 4 is falsifiable: "is appropriate uncertainty flagged where input is ambiguous?" A judge can answer that from the output.

### The three biases to name before deploying a judge

**Position bias** - The judge rates response A higher when it appears first. Systematic, not random. Mitigation: randomize ordering across runs; average forward and reverse order scores.

**Verbosity bias** - The judge prefers longer responses regardless of accuracy. A 500-word answer scores higher than a 200-word answer even when the 200-word answer is more accurate. Mitigation: anchor the scale explicitly on accuracy and precision, not length. Penalize hedging.

**Sycophancy** - The judge rates confident-sounding outputs higher than uncertain-sounding ones, even when the uncertain output is more epistemically correct. Mitigation: anchor language explicitly rewards flagging uncertainty; penalizes false confidence.

Naming the biases is not procedural. It changes the anchors you write. An unanchored scale exposed to verbosity bias produces consistently wrong scores and you won't know why.

### Human eval is non-optional

Designate one dimension that requires human spot-check. The selection criterion: which dimension is hardest for an LLM to evaluate reliably?

Candidates:
- Dimensions that require domain knowledge (policy compliance, technical correctness)
- Dimensions that require cultural context (sarcasm detection, local slang)
- Dimensions that require external verification (citation grounding, factual accuracy against sources)

Daily target: 10-30 outputs manually inspected. "We'll look at it when something breaks" is faith engineering. The discipline is in the daily cadence.

---

## Stage 4: Pre-Declare the Threshold

**The threshold is committed before running any eval.** Not after seeing results. The moment you adjust a threshold to match your scores, you've turned an eval suite into a vanity metric.

### Three components of a valid threshold

**1. Score threshold per example** - What score means pass on a single example?
Example: "Average across all dimensions ≥ 3.5/5.0"

**2. Pass rate** - What percentage of examples must pass?
Example: "85% of examples must meet the per-example threshold"

**3. Non-negotiable floors** - Which dimensions must never fall below X in any example?
Example: "Factual Grounding must score ≥ 3.0 in every example - no exceptions, regardless of pass rate"

The floor is what prevents the pass rate from obscuring a critical failure mode. If Factual Grounding scores 1 in one example and you're at 86% pass rate, you've passed the eval while shipping a hallucination risk.

### Threshold justification

Every threshold needs a sentence of rationale tied to the use case risk:

- "85% because this is customer-facing and 15% failure rate is acceptable given fallback handling"
- "95% because this feeds a payment decision and false positives have legal exposure"
- "Floor on factual grounding because hallucinated citations in legal context are catastrophic"

The justification is what makes the threshold defensible when a stakeholder asks "why didn't we ship?" The answer must be grounded in the use case, not in "the eval failed."

### The post-hoc adjustment failure mode

The worst outcome in eval design is not a low score - it is a team that believes they have quality signal when the bar was set after seeing results. Explicitly state: "Threshold set before running. Do not adjust post-hoc."

---

## Stage 5: Wire Regression Tests and CI

**Regression tests** are a subset of the golden dataset designed to never break:
- All happy-path examples pass (no regressions in core behavior)
- Expected-failure examples fail gracefully (not confidently wrong)
- Latency at 95th percentile stays within bounds

The distinction between regression tests and full evals is operational. Full evals run on major changes. Regression tests run on every commit.

### GitHub Actions skeleton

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

### The discipline is in the gate

CI must fail the build on regression. The merge is blocked. The deploy is blocked. This is the forcing function that makes eval discipline real.

A team that runs evals but doesn't gate merges on results has done the work of building the eval suite without capturing its value. The gate is the point.

---

## How This Skill Fails

The failure mode of this skill itself is the same as the failure mode it's designed to prevent: treating the output as a document rather than a contract.

An eval suite design that sits in a Notion doc and is never wired to CI is not an eval suite. It is an intention. The deliverable is not the document - it is the automated quality gate running in production.
