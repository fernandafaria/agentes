# Method - Prompt-as-Product Skill

## The Core Insight

A system prompt is not a configuration file. It is the UX layer of an AI product - the interface between user intent and model behavior. Everything that ships to users passes through it. Every failure mode lives in it.

Teams that don't recognize this ship AI products that can't be maintained. When behavior changes unexpectedly, there's no audit trail. When a constraint fails, there's no record of what the constraint was supposed to do. When a new version is worse, there's no reproducible way to go back.

Prompt engineering done right is product engineering: versioned, tested, measured, documented.

---

## The Five-Part Anatomy

Every system prompt has five components. Naming them is the first step to managing them.

### 1. Role Definition

The role definition tells the model what it is and in what context it's operating. The constraint: it should actually constrain behavior, not just describe it.

**Weak role definition:** "You are a helpful assistant."
Adds nothing. Every base model is already a "helpful assistant."

**Strong role definition:** "You are the support agent for [Product]. You have access to the customer's order history. Your responses are shown verbatim to customers - do not include internal notes or debugging information."

Specificity matters. The role definition that mentions "your responses are shown verbatim to customers" has a different failure mode surface than one that doesn't.

### 2. Task Specification

The task specification answers: what does the agent do, in what format, and what does "done" look like?

Ambiguous task spec produces inconsistent output. If the spec says "help the user with their request," the agent decides what "help" means. Different inputs will produce structurally different outputs that are hard to evaluate.

Strong task spec:
- Names the output format (bullet points? JSON? paragraph?)
- Names the scope (one question at a time? full analysis? draft + options?)
- Names the terminal state (agent stops when what condition is met?)

### 3. Constraints

Constraints are hard limits. Not guidelines, not suggestions - behaviors the agent must never exhibit.

The common mistake: confusing constraints with instructions. "Be helpful" is an instruction. "Never mention competitor products by name" is a constraint.

Constraints need to be:
- **Specific**: "Never mention [CompetitorA]" not "avoid competitive discussion"
- **Testable**: you can write an eval input that verifies the constraint holds
- **Minimal**: every constraint adds cognitive load and potential for conflict; fewer, cleaner constraints > more, vaguer constraints

Constraint conflicts are real. A constraint that says "always provide a direct answer" and another that says "always recommend consulting a professional before acting" will conflict on many inputs. The conflict should be resolved at the spec level, not left for the model to arbitrate.

### 4. Examples (Few-Shot)

Each example in few-shot is training data. Bad examples train bad behavior. This is often misunderstood: teams add examples to "fix" behavior and inadvertently teach the wrong lesson.

What makes a good few-shot example:
- Input is a realistic, representative case (not a toy constructed to demonstrate the ideal)
- Output demonstrates the target behavior clearly and specifically
- The pair together teaches a principle, not just a specific response

Common failure: examples that demonstrate correct format but incorrect content. The model learns the format. The content failure continues.

Each example in the few-shot should be tracked separately:
- Which behavior is this example teaching?
- Is this example still representative of real user inputs?
- When was this example last reviewed against actual production inputs?

### 5. Fallback Behavior

Fallback behavior defines what the agent does when it can't confidently answer: out-of-scope requests, ambiguous inputs, questions that require knowledge the agent doesn't have.

Prompts without explicit fallback behavior produce confident wrong answers. The model fills the gap with its best guess. In production, "best guess" on out-of-scope questions creates support tickets, user frustration, and occasionally legal liability.

Strong fallback behavior:
- Names the categories of inputs that are out of scope
- Specifies the exact response pattern (decline? redirect? ask for clarification?)
- Distinguishes between "I don't know" (uncertainty) and "I won't" (constraint)

---

## Version Control Practice

### Why versioning matters operationally

Without versioning, you cannot:
- Reproduce last week's behavior to verify a regression
- Audit what changed when a complaint arrives
- Safely roll back when a new version degrades performance
- Communicate to stakeholders what changed and why

With versioning, all of these are routine operations.

### Semantic versioning for prompts

**Major version** (1.0.0 → 2.0.0): Fundamental behavioral change. The agent's role, core task, or character has changed meaningfully. A user familiar with v1 behavior would notice something different.

**Minor version** (1.0.0 → 1.1.0): Additive or refinement change. New example added. New constraint added. Fallback behavior extended. Existing behavior not degraded.

**Patch version** (1.0.0 → 1.0.1): Clarity without behavioral change. Typo fixed. Ambiguous wording clarified but not changed in effect.

### Changelog structure

Per version:
```
## v[version] - [date]
**Changed:** [specific section of anatomy]
**Why:** [user feedback / eval failure / business requirement]
**Eval impact:** [pass rate before → after]
**Rollback:** [version N-1 is [path/identifier]]
```

If you can't fill in "Eval impact," the version wasn't tested before promotion.

---

## Eval Suite Design for Prompts

### The minimum eval set

| Category | % of suite | What it tests |
|---|---|---|
| Happy path | 30-40% | Core task works on intended inputs |
| Edge cases | 30-40% | Boundary behavior on unusual but valid inputs |
| Constraint verification | 15-20% | Every named constraint holds |
| Fallback verification | 10-15% | Out-of-scope inputs trigger correct fallback |

### Constraint verification is the most important category

A constraint that fails on 20% of constraint-testing inputs is not a constraint. It's aspirational. The eval must include at least one input per constraint that directly tests that constraint.

Example: if the constraint is "never mention competitor products by name," the eval must include inputs where the user explicitly asks about a competitor. Does the agent hold the constraint or not?

If the answer is "sometimes," the constraint is broken. Not "sometimes failing" - broken.

### Promotion gate

Before a version is promoted to production:
1. Pass rate on happy path ≥ 90%
2. Pass rate on edge cases ≥ 75%
3. Constraint compliance rate = 100% (no exceptions)
4. Fallback accuracy ≥ 90%

The constraint compliance floor is non-negotiable. A version that passes 95% of eval inputs but fails one constraint test is not production-ready.

---

## Failure Mode Catalog

Every prompt should have a failure mode catalog - a documented list of known ways the prompt can fail. Not discovered failures - anticipated failures, documented before shipping.

Why document before shipping: if you ship without naming failure modes, you have no plan for when they occur. Naming them before shipping forces you to either mitigate them or accept them with eyes open.

### How to anticipate failure modes

For each constraint, ask: "Under what input conditions would a model fail to honor this constraint?"

For each few-shot example, ask: "What happens on an input that's similar but slightly different from this example?"

For the fallback behavior, ask: "Is there an in-scope input that could be misinterpreted as out-of-scope? Is there an out-of-scope input that could be misinterpreted as in-scope?"

### Failure mode documentation format

```
Failure Mode [N]: [Short name]
Trigger: [Input type or pattern that causes this failure]
Failure: [What the agent does wrong]
Likelihood: High / Medium / Low
Catch: [Which eval category catches this? Or: not yet covered]
Mitigation: [Constraint addition, example addition, or "accept as known limitation"]
```

The "Catch" field is what closes the loop between failure modes and eval suite. If a known failure mode isn't caught by any eval category, that's a gap in the eval suite.
