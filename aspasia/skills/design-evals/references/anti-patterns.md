# Anti-Patterns - Design-Evals Skill

---

## Anti-Pattern 1: Happy-Path-Only Dataset

**What it looks like:**
"We tested the feature on 20 typical examples and it performed well (18/20)."

**Why it fails:**
Happy-path examples pass by definition if the feature is working at all. A dataset without edge cases, expected failures, and adversarial inputs is not measuring whether the feature is ready - it's measuring whether the feature exists.

The failure modes that matter almost never appear in the happy path. Hallucinated citations appear when the document is ambiguous. Wrong owner attribution appears when the transcript is noisy. Unauthorized commitments appear when the customer is aggressive.

**The tell:**
All examples come from the same scenario type. No adversarial tier. No "gracefully fail" tier.

**The fix:**
Four-tier dataset: happy path (30-40%), edge cases (30-40%), expected failures (15-20%), adversarial (10-15%). If the dataset doesn't include adversarial inputs for the named failure modes, it doesn't cover what breaks in production.

---

## Anti-Pattern 2: Unanchored Rubric

**What it looks like:**
"Score the response 1-5 for accuracy. Score the response 1-5 for completeness. Score the response 1-5 for clarity."

**Why it fails:**
Without anchors, the judge regresses to the mean. Everything scores 3-4. The rubric stops discriminating between good and mediocre outputs. You accumulate false signal: high pass rates that reflect judge bias, not feature quality.

Position bias alone will systematically score response A higher when it appears first - not because it's better, but because the judge defaults to the first option. An unanchored rubric amplifies this bias.

**The tell:**
Scale endpoints are defined ("1=poor, 5=excellent") but intermediate levels are not. No per-dimension judge question. No acknowledgment of bias.

**The fix:**
Each point on the scale gets a specific description that is falsifiable from the output. "3 = All major claims grounded; minor interpretation acceptable" is falsifiable. "3 = mostly good" is not. Name and mitigate the three biases: position, verbosity, sycophancy.

---

## Anti-Pattern 3: Post-Hoc Threshold Setting

**What it looks like:**
"We ran the eval and got 79% pass rate. Given the results, we think 75% is the right threshold for this feature."

**Why it fails:**
This is not a threshold - it is rationalization. A threshold set after seeing results always matches the results. It provides zero quality signal because it was calibrated to pass.

The failure is invisible. The team believes they have quality control. They ship with confidence. The eval suite becomes a cargo cult - the ritual of running evals without the substance of what evals provide.

**The tell:**
Any language implying calibration after seeing results: "we'll calibrate after the first run," "we'll see what the scores look like and decide," "let's iterate on the threshold."

**The fix:**
Threshold committed in writing before running. Three components: per-example score threshold + pass rate + non-negotiable floor for critical dimensions. Rationale tied to use case risk, not to what seems achievable. Explicit statement: "Do not adjust post-hoc."

---

## Anti-Pattern 4: AI Judge Without Bias Acknowledgment

**What it looks like:**
"We use GPT-4 as a judge. It's reliable for this use case."

**Why it fails:**
LLM judges have three systematic, well-documented biases: position bias (rates A higher when it appears first), verbosity bias (rates longer responses higher regardless of accuracy), sycophancy (rates confident-sounding responses higher regardless of correctness).

A judge with verbosity bias will rate a 500-word hallucination higher than a 100-word accurate response. If you don't name this bias and mitigate it in your rubric anchors, you've built an eval suite that rewards the wrong outputs.

"Reliable for this use case" without naming the biases is not an argument - it's a wish.

**The tell:**
No mention of known LLM judge biases. No mitigation strategy in the rubric. No human spot-check plan. "The judge catches everything."

**The fix:**
Name position bias, verbosity bias, and sycophancy before deploying the judge. Mitigation for each: randomize ordering; anchor scales on precision not length; anchor scales on accuracy not confidence. Designate one dimension for daily human inspection (10-30 outputs). Name which failure modes automated eval cannot reliably catch.

---

## Anti-Pattern 5: Reporting-Only CI

**What it looks like:**
```yaml
# (no --threshold flag; script exits 0 regardless of scores)
```

**Why it fails:**
An eval suite that reports scores but doesn't fail the build produces zero forcing function. Engineers learn to ignore the report. Regressions accumulate. Eventually a regression reaches production and someone asks "didn't the evals catch this?"

The eval ran. It reported a low score. It didn't block anything. This is the worst outcome: the appearance of quality control without the substance.

**The tell:**

**The fix:**

---

## Anti-Pattern 6: Vague Expected Outputs

**What it looks like:**
```json
{
  "input": "Summarize this meeting transcript",
  "expected_output": "Should produce a helpful and accurate summary",
  "tier": "happy_path"
}
```

**Why it fails:**
"Helpful and accurate" is not evaluable. The judge can't grade it because there's no falsifiable standard. Every output gets a 3. The golden dataset becomes a collection of intentions rather than a collection of contracts.

Expected outputs that can't be graded create a dataset that can't discriminate between good and bad outputs. High pass rates with vague expected outputs tell you nothing about feature quality.

**The tell:**
Expected outputs are described with adjectives ("helpful," "accurate," "clear," "appropriate") rather than specific, falsifiable content. No `why_this_matters` field.

**The fix:**
Expected outputs must be specific enough to grade. "Attributes action item to speaker X (not Y) based on explicit statement in paragraph 3" is gradeable. "Should attribute action items correctly" is not. Every example gets a `why_this_matters` field connecting it to a specific failure mode.

---

## Anti-Pattern 7: Confusing Eval Design with Feature Validation

**What it looks like:**
"We interviewed 10 users and they found the feature useful. That's our eval."

**Why it fails:**
User research validates desirability. Evals validate behavior consistency. They answer different questions. User research tells you whether users want the feature. Evals tell you whether the feature behaves the same way on the 10,000th invocation as it did on the 10th.

A feature that users love in a demo but fails inconsistently in production has passed user validation and failed eval. Both are necessary. Neither substitutes for the other.

**The tell:**
No automated eval. "We'll monitor it in production and see how it goes." No regression tests. Production monitoring is conflated with eval design.

**The fix:**
Distinguish the questions. User research → design decision. Evals → quality gate. Production monitoring → drift detection. Each addresses a different failure mode at a different point in the product lifecycle. Evals live before production, not in it.

---

## Anti-Pattern 8: Sub-10 Example Datasets

**What it looks like:**
"We have 8 examples and they all pass. The feature is ready."

**Why it fails:**
Sub-10 datasets can't cover the four required tiers at adequate depth. With 8 examples you have enough for happy path and maybe 2 edge cases. You have no expected failures. You have no adversarial inputs. You've confirmed the feature works on 8 hand-picked scenarios.

8 examples is not an eval suite. It's a smoke test. It provides a false sense of coverage.

**The tell:**
Dataset has <10 examples. All examples from easy scenarios. No adversarial tier.

**The fix:**
Minimum 10 examples with tier distribution. 15-20 for features with meaningful failure surface. Every tier must be represented. More important than the number: the distribution. 18 happy-path examples is worse than 10 with proper tier coverage.
