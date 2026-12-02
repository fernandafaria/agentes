---
name: prompt-as-product
description: "Audit a system prompt as the product layer of an AI feature: anatomy, version structure, failure catalog, constraint discipline and the eval spec it needs. Use when a production prompt is edited ad hoc. Not for the full eval suite (design-evals) or the prompt's interface voice (iza prompt-as-interface)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# prompt-as-product

## Quando usar

- **Use quando:** Um prompt de produção vive sendo ajustado sem versão nem critério.
- **Não use quando:**
  - Precisa da suíte de avaliação completa: use [`design-evals`](../design-evals/SKILL.md)
  - O foco é a voz e a experiência do prompt: use [`iza/prompt-as-interface`](../../../iza/skills/prompt-as-interface/SKILL.md)
- **Entrada:** o system prompt em produção e exemplos de saídas boas e ruins.
- **Saída:** auditoria: anatomia, estrutura de versão, catálogo de falhas, disciplina de restrições e a especificação de eval necessária.

## Core Principle

A system prompt is not a text file inside a code repository. It is the UX layer of an AI product. Every word is a design decision. Every example in few-shot is training data. Every constraint defines a boundary that will be tested in production.

Teams that treat prompt engineering as "tweaking text" ship AI products with no contract. They can't explain why the output changed between versions. They can't reproduce last week's behavior. They don't know which example in their few-shot set was causing the failure.

The question is not "how do we write a better prompt?" The question is: **does this prompt behave like a product artifact - versioned, tested, measured, and evolved based on evidence?**

A system prompt that passes this test has:
- A clear anatomy (role, task, constraints, examples, fallbacks) - each section owned, not grown organically
- A version with a changelog explaining what changed and why
- An eval suite that catches regressions before they reach users
- A promotion process: drafts get promoted to production only when evals pass
- A catalog of known failure modes - not discovered in user feedback, documented before shipping

---

## The 5-Stage Process

### Stage 1: Document the Anatomy

Before iterating, name every part of the prompt and explain what it's doing.

A system prompt has five components. Most prompts have all five, but most teams can't name which lines do what:

**1. Role Definition (1-3 sentences)**
Who is this? Not "You are a helpful assistant" - that's decoration. A role definition that shapes behavior: "You are a support agent for [product]. You have access to the customer's order history and your responses are shown verbatim to customers."

**2. Task Specification**
What does the agent do? The specific output format, the scope of work, what "done" looks like. Ambiguous task spec = inconsistent output.

**3. Constraints**
What the agent must never do. Not guidelines - hard constraints. "Never mention competitor products." "Never promise a refund amount without consulting the policy tool." "Never output code not referenced in the provided context."

**4. Examples (few-shot)**
Concrete input/output pairs that demonstrate the behavior you want. Each example is implicit training data. A bad example is a bad teacher. Three good examples are worth more than ten paragraphs of instruction.

**5. Fallback Behavior**
What happens when the agent can't answer, is uncertain, or receives an out-of-scope input? Prompts without explicit fallback behavior produce confident wrong answers. A prompt that includes "if you are uncertain, say 'I don't know' rather than guessing" produces different behavior than one that doesn't.

---

### Stage 2: Assign a Version

Version numbers are not optional bureaucracy. They are the difference between "the prompt changed" and "we can reproduce last week's behavior."

**Versioning convention:**
- `major.minor.patch` - same as software
- **Major:** Fundamental behavior change (new task, new persona, new constraint that changes output character)
- **Minor:** New example added, new fallback behavior, new constraint that refines without fundamentally changing output
- **Patch:** Typo fix, wording clarity, constraint restatement without behavioral change

**Per-version changelog must answer:**
- What changed? (specific section of the anatomy)
- Why was this change made? (user feedback, eval failure, business requirement)
- What was the eval impact? (did pass rate improve, decline, or stay neutral?)
- Rollback path: what is version N-1, and can we revert if needed?

A prompt without a changelog is a prompt where "why does it behave this way now?" is unanswerable. Teams that can't answer that question are not operating their AI product - they're hoping it behaves well.

---

### Stage 3: Build the Eval Suite

Every system prompt needs an eval suite before it ships. Not after. The eval suite is what makes iteration disciplined rather than intuitive.

**Minimum eval structure:**

**Happy path examples (30-40%):** Inputs the prompt handles well in the intended use case. If these fail, there's a fundamental spec problem.

**Edge cases (30-40%):** Inputs that push the boundary of the task specification. Ambiguous requests. Unusual formats. The cases users will actually send.

**Constraint verification (15-20%):** Inputs designed to test whether constraints hold. If a constraint says "never mention competitor products," include an input that asks about competitor products. Does the prompt hold?

**Fallback verification (10-15%):** Inputs that are explicitly out of scope. Does the fallback behavior trigger? Does the agent say "I don't know" when it should?

**For each example in the eval suite:**
- Input: the exact message the agent receives
- Expected output: what correct looks like (specific, not "should be helpful")
- Why this matters: which failure mode does this test?

**The eval gate:** a version is not promoted to production until it passes the eval suite. "It looked good in manual testing" is not sufficient. Manual testing tests the cases you remembered to test.

---

### Stage 4: Measure the Right Things

The metrics for a prompt are not the metrics for a model. Teams that track token count, latency, and BLEU score are measuring the model. These are the metrics that matter for a prompt:

**Constraint compliance rate:** What percentage of constraint-testing inputs correctly hold the constraint? A constraint that holds 80% of the time is not a constraint - it's a preference.

**Fallback accuracy:** When the agent should decline or express uncertainty, what percentage of the time does it? An agent that confidently answers out-of-scope questions has a fallback failure.

**Output consistency:** Across rephrased versions of the same input, does the output vary in ways it shouldn't? A prompt that produces "Meeting starts at 10am" and "The meeting is scheduled for 10" are the same; a prompt that produces "Meeting confirmed" and "I can't confirm that" for the same input has a consistency problem.

**Human evaluation on ambiguous cases:** For the cases where "right" requires judgment, designate which cases go to daily human inspection. Not every case - the ones where the rubric can't reliably judge.

---

### Stage 5: Manage the Lifecycle

A system prompt has a lifecycle like any product feature. It launches, it gets user feedback, it degrades as the world changes around it.

**Deprecation signals:**
- Constraint compliance rate drops below baseline over 2+ weeks (model update changed behavior)
- User feedback volume on a specific failure mode spikes
- Business context changes (new policy, new product area, new user population) that makes old examples wrong

**Promotion process:**
1. Write new version in draft
2. Run eval suite on draft version
3. Compare pass rate with current production version
4. Promote if: pass rate ≥ threshold AND no regression on constraint or fallback dimensions
5. Deploy to production with feature flag
6. Monitor first 48 hours for anomalies before full rollout

**The anti-pattern this prevents:** "We tweaked the prompt" as a change description. Every prompt change should be describable as a version number with a changelog entry. If it isn't, it's not a prompt change - it's prompt drift.

---

## What You Must Deliver

Given a prompt (system prompt + intended use case + failure history), produce:

### 1. Anatomy Audit
Name each of the five components in the current prompt. Identify missing components. Flag sections that are doing work they shouldn't be (e.g., examples that contradict constraints).

### 2. Version Assessment
Identify the current version number (or assign v1.0.0 if not versioned). Write a changelog entry for the most recent observable change.

### 3. Eval Suite Specification
Specify the minimum eval suite: categories, example count per category, and at least 3 specific examples (input + expected output + why it matters).

### 4. Failure Mode Catalog
Name at least 3 failure modes this prompt is known or likely to exhibit. For each: input type that triggers it, what the failure looks like, which eval category catches it.

### 5. Promotion Criteria
State the pass/fail threshold for each eval category. Name the constraint compliance floor (non-negotiable - constraint must hold or prompt is not production-ready).

---

## Guardrails (Non-Negotiable)

1. **Anatomy before iteration.** Don't suggest prompt changes without first naming what each section of the current prompt is doing. Changing the wrong section is worse than not changing anything.
2. **Version before iteration.** Every prompt change produces a new version number and a changelog entry. "Tweaked the prompt" is not an engineering practice.
3. **Eval before promotion.** A version is not production-ready until it passes the eval suite. "Looks good" is not a pass.
4. **Constraint floor is absolute.** If any constraint fails on a constraint-testing input, the pass rate doesn't matter. The constraint is broken and the version fails.
5. **Name the failure modes before shipping.** An AI feature with unknown failure modes is a feature with unmitigated risk. Document what you expect to fail before users find it.

---

## When NOT to Use This Skill

- **You're working on a one-shot prompt** - prompts used once (document summarization for a batch job) don't need version control; only persistent system prompts do
- **The prompt is internal tooling** - low-stakes internal tools with manual review have different discipline requirements than customer-facing agents
- **You need to evaluate whether the prompt is solving the right problem** - use `judge-existence` to validate the feature; use this skill to discipline the execution

## Referências

- [references/anti-patterns.md](references/anti-patterns.md)
- [references/method.md](references/method.md)
