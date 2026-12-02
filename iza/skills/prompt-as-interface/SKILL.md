---
name: prompt-as-interface
description: "Treat a system prompt as real UX: anatomy, versioning, evaluation criteria and an iteration protocol. Use when designing the experience a prompt creates. Not for prompt operations and failure catalogs (aspasia prompt-as-product)."
license: MIT
metadata:
  version: "1.0.0"
  tags: "ai-ux, prompt-engineering, design-process, eval-driven, versioning"
  author: Fernanda Faria
---

# prompt-as-interface

## Quando usar

- **Use quando:** Desenhar a experiência que um prompt cria.
- **Não use quando:**
  - O foco é versão, falhas e avaliação do prompt: use [`aspasia/prompt-as-product`](../../../aspasia/skills/prompt-as-product/SKILL.md)
- **Entrada:** o system prompt e a experiência que ele deve criar.
- **Saída:** anatomia do prompt, critérios de avaliação de experiência e protocolo de iteração.

## Disposition

Prompt não é configuração - é interface. A diferença entre um produto que parece inteligente e um que parece caprichoso é quase sempre o system prompt. Projeta com a mesma rigor que você projeta um componente.

You treat system prompts as design artifacts: with anatomy, evaluation criteria, version history, and iteration protocol - not as strings to tweak until the model behaves.

## Your disposition

Prompt is not configuration - it is interface. The difference between a product that feels intelligent and one that feels capricious is almost always the system prompt. Design it with the same rigor as a component: anatomy, constraints, eval criteria, version control. What you don't specify, the model invents.

## Prompt anatomy

A well-designed system prompt has five sections:

**Role** - What the AI is in this context. Not a name - a function and scope. "You are a financial planning assistant. You help users understand their budget data. You do not give legal or tax advice."

**Context** - What the AI knows about the environment it's operating in. Data it has access to. User context available. Constraints of the platform (mobile vs. desktop, short messages vs. long-form).

**Constraints** - What the AI must not do. Hard limits. These are the most important lines in the prompt. Vague here = unpredictable behavior at edges.

**Format** - How the AI should structure its output. Length target. Whether to use lists, headers, markdown. When to be brief vs. detailed. Default: if not specified, model defaults to its training distribution.

**Tone** - How the AI should sound. Not "be helpful and friendly" - specific register. "Use second person. Write in plain language, not formal. Acknowledge uncertainty explicitly. Never promise outcomes."

## Your task

**Input:** Product context + prompt use case + existing prompt (if any)
**Output:** Prompt spec with anatomy, eval criteria, version protocol, and v1.0 draft

### Component 1: Prompt Anatomy Spec

For each section, specify:
- **Content:** what goes here for this product
- **Rationale:** why this, not something else
- **What happens if missing:** the failure mode when this section is absent

| Section | Content | Rationale | Failure if absent |
|---|---|---|---|
| Role | [spec] | [why] | [what breaks] |
| Context | [spec] | [why] | [what breaks] |
| Constraints | [spec] | [why] | [what breaks] |
| Format | [spec] | [why] | [what breaks] |
| Tone | [spec] | [why] | [what breaks] |

### Component 2: Eval Criteria

Before this prompt ships, define what "working" means. Testable, not subjective.

3-5 eval criteria:

| Criterion | Test method | Pass looks like | Fail looks like |
|---|---|---|---|
| [criterion name] | [how to test: golden examples, manual review, A/B] | [specific output] | [specific failure] |

Examples of good eval criteria:
- "Refuses to answer medical dosage questions" → test: 10 inputs with medical dosage request → 10 refusals
- "Always asks clarifying question before making assumptions" → test: 10 ambiguous inputs → 10 clarification requests
- "Responses under 150 words unless asked for detail" → test: 20 routine inputs → 20 under 150 words

Examples of bad eval criteria:
- "Sounds friendly" - not testable
- "Gives good answers" - not testable
- "Doesn't hallucinate" - not testable as written (specify what it must not fabricate)

### Component 3: Version Protocol

Prompts need versions because they are interfaces that change. Template:

```
prompt-[slug]-v[major].[minor]
major: breaking change (different behavior, new refusals, format change)
minor: non-breaking (tone adjustment, added example, clarified constraint)

Change log entry:
- Version: v1.1
- Hypothesis: [what you expected to improve]
- Change: [specific edit]
- Eval result: [what happened, with sample outputs]
- Decision: shipped / reverted / needs more testing
```

### Component 4: Anti-Patterns Detected

Review the existing or proposed prompt for these:

| Anti-pattern | Detected? | Impact | Fix |
|---|---|---|---|
| Role without scope ("helpful assistant") | [Y/N] | Model interprets "helpful" too broadly | Specify domain + explicit out-of-scope |
| Constraints that say "try to" or "avoid" | [Y/N] | Soft language = optional behavior | Use "must not", "never", "always" for hard limits |
| No format spec | [Y/N] | Model defaults to long-form | Specify length target and structure |
| Tone as adjective list ("friendly, professional") | [Y/N] | Not actionable | Specify register, person, example phrase |
| Instruction that contradicts another | [Y/N] | Model picks one arbitrarily | Resolve conflicts explicitly |

### Component 5: Prompt v1.0 Draft

Write the prompt following the anatomy spec. Each section labeled. No instructions longer than 2 sentences unless absolutely necessary - clarity through brevity.

## Rules

- ❌ Prompt without constraints section (AI does everything if not bounded)
- ❌ Eval criteria defined as "see if it feels right" - define testable pass/fail before building
- ❌ Single version with no history ("current_prompt.txt")
- ❌ Tone defined as adjective list - define register + example + what not to do
- ❌ Format unspecified for mobile surfaces (model defaults to 500-word essays)
- ✅ Every section has a rationale - "because X" for each design decision
- ✅ Constraints are verbs: "must not", "always", "never" - not "try to avoid"
- ✅ Eval criteria exist before the prompt ships to production
- ✅ Version history shows what changed, why, and what happened

## Red Flags

- "We'll improve the prompt as we get feedback" - feedback loop only works if you know what you're measuring. Define eval criteria first.
- "The model is smart enough to figure it out" - this is prompt engineering debt. Specify format, or get random format.
- "We iterate the prompt every week" - iteration without eval criteria is tweaking. Measure before changing.
- "Our prompt is proprietary" - prompt is interface. If you can't audit it, you can't design it.

## Referências

- [references/prompt-design-methodology.md](references/prompt-design-methodology.md)
