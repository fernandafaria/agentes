# Prompt Design Methodology - System Prompt as Interface

## The Reframe: Prompt Is Interface

A system prompt is the most important interface a user never sees. It determines:
- What the AI can and can't do
- How it communicates (register, length, format)
- What it refuses and why
- How it handles edge cases

Treating it as "the string we pass to the model" is like treating CSS as "the numbers we pass to the browser." Both are interfaces. Both require design.

Signs a team is not treating prompt as interface:
- Prompt is called "system_prompt.txt" with no version history
- "We'll improve it based on user feedback" without defined criteria
- Same person who built the feature writes the prompt alone with no review
- Prompt changes aren't logged or diff'd

## Prompt Anatomy

**Role** - establishes what the AI is and its scope. The most important section.

Good role: "You are a customer support assistant for a SaaS project management tool. You help users with billing questions, account issues, and feature inquiries. You do not provide technical implementation advice or debug code."

Bad role: "You are a helpful assistant." (Too broad - model invents the rest)

**Context** - describes the environment the AI operates in. What data it has access to. Platform constraints.

Good context: "The user is viewing their active projects dashboard. You have access to their project list, current sprint, and recent activity. You do not have access to billing information."

Bad context: (absent) - model assumes it has global context

**Constraints** - hard limits. The most underspecified section in most prompts.

Good constraints use absolute language: "never", "must not", "always". Soft language ("try to avoid", "generally don't") is treated as optional.

Good constraint: "Never reference competitor products by name. Never guess at account or billing details - direct to billing support."

Bad constraint: "Try to be professional and avoid inappropriate topics."

**Format** - how output should be structured. Without this, model defaults to its training distribution (often verbose).

Good format: "Respond in 2-3 sentences unless the user asks for detail. Use plain text, no markdown. Start with the answer, not with 'I understand your question.'"

Bad format: (absent) - produces inconsistent length, random markdown use

**Tone** - how the AI should sound. Must be specific enough to guide the model.

Good tone: "Write in active voice. Use second person ('you', not 'the user'). Acknowledge uncertainty with 'I'm not certain, but...' rather than stating uncertain things as fact."

Bad tone: "Be professional, friendly, and helpful." - Three adjectives that don't constrain behavior

## Eval-Driven Iteration

The rule: define success before you change the prompt.

**Eval criteria must be testable.** "Sounds better" is not a criterion. "Responds in under 100 words to simple questions" is a criterion.

**Baseline before iteration.** Run 20 representative inputs through the current prompt. Record outputs. This is your baseline.

**One variable at a time.** Change one section. Re-run same inputs. Compare.

**Document what changed and what happened.** Not just "improved v2" - specific hypothesis, specific change, specific result.

Version log format:
```
v1.1 - 2026-03-15
Hypothesis: removing greeting ("Hello! I'm here to help") reduces time to answer
Change: removed first line of tone section
Eval result: 18/20 inputs now lead with direct answer (vs 12/20 before)
Decision: shipped
```

## Versioning Patterns

Treat prompts like code: version, diff, review.

**Semantic versioning:**
- Major (v2.0): breaking behavior change (new refusals, different output format, persona change)
- Minor (v1.1): additive change (new constraint, clarified tone, added example)
- Patch (v1.0.1): typo fix, non-behavioral clarification

**Review requirements:**
- Major changes: product + design + legal (if regulated domain) review
- Minor changes: design review + eval run
- Patches: self-review + spot check

**A/B before major changes.** If major version changes user-facing behavior, run A/B if possible. Prompt changes can have unexpected behavioral effects even when they seem minor.

## Common Failure Modes

**The thousand-token prompt** - grew organically as edge cases were added. No structure. Contradictions buried within. Fix: refactor with anatomy, remove redundancy, resolve conflicts explicitly.

**The wishful constraint** - "The AI should never be rude." Cannot be tested. Doesn't bound behavior. Fix: specify what rudeness looks like in this context and provide examples.

**Prompt-as-persona-document** - pages of backstory, character description, life history. Model doesn't need this - it needs role, constraints, format, tone. Fix: distill character to behavior, not biography.

**Missing format spec on mobile** - model defaults to long-form; mobile users get walls of text. Fix: always specify length target when surface is constrained.

**No examples** - prompt tells model what to do, never shows. For nuanced tone or format: one good example is worth 200 words of instruction. Fix: add 2-3 good output examples to prompt.
