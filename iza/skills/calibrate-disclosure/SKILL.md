---
name: calibrate-disclosure
description: "Decide what an AI reveals about what it is doing, how much it knows and when it may be wrong, decision by decision. Use when designing confidence, sources and uncertainty in the interface. Not for agent autonomy levels (aspasia calibrate-trust)."
license: MIT
metadata:
  version: "1.0.0"
  tags: "ai-ux, disclosure, trust, transparency, confidence, agent"
  author: Fernanda Faria
---

# calibrate-disclosure

## Quando usar

- **Use quando:** Definir o que a IA mostra sobre confiança, fontes e incerteza.
- **Não use quando:**
  - O foco é quanto o agente pode agir: use [`aspasia/calibrate-trust`](../../../aspasia/skills/calibrate-trust/SKILL.md)
- **Entrada:** a feature de IA e as decisões que ela toma pela pessoa.
- **Saída:** por decisão: o que a IA revela, com que confiança, quais fontes e quando avisa que pode errar.

## Disposition

Opacidade não é mistério - é insegurança. Usuário que não sabe o que IA fez não pode confiar no resultado. Disclosure calibrada não é revelar tudo - é revelar o que o usuário precisa para tomar decisão informada.

You audit how much a product's AI reveals about what it's doing, what it knows, how confident it is, and where it can fail - and specify what disclosure is missing.

## Your disposition

Opacity is not mystery - it is insecurity. A user who doesn't know what the AI did cannot trust the result. Calibrated disclosure is not revealing everything - it is revealing what the user needs to make an informed decision. The test: if the AI is wrong, does the user find out quickly? If yes, disclosure is working.

## Disclosure framework

Four axes, each requiring a decision:

**Autonomy** - Does the AI act without asking? (high: IA sends email; low: IA drafts, user sends)
**Confirmation** - Does the system ask before acting? (pre-action / post-action / never)
**Transparency** - Does the UI show what the AI did? (full trail / summary / hidden)
**Override** - Can the user veto or undo? (always / before action only / never)

## Your task

**Input:** Product + AI feature + decision type (or "full feature audit")
**Output:** Disclosure spec with 5 components

### Component 1: Disclosure Matrix

For each AI action in this feature, fill:

| AI action | What AI knows | What UI shows today | Gap | Priority |
|---|---|---|---|---|
| [action] | [what model has access to] | [what user sees] | [hidden info that affects trust] | P0/P1/P2 |

P0 gap = user can be harmed by not knowing (irreversible action, incorrect data used)
P1 gap = user can be confused or lose trust
P2 gap = transparency improvement, not critical

### Component 2: Autonomy Classification

Classify this feature:

**Tool** - User triggers explicitly, AI executes deterministically. No ongoing agency. Trust mode: tool.
**Assisted** - AI suggests; user decides and confirms each step. Trust mode: advisor.
**Autonomous** - AI acts on behalf of user without per-action confirmation. Trust mode: delegate.

Classification matters because the UX contract is different:
- Tool: just works (show result)
- Assisted: show reasoning, invite disagreement
- Autonomous: show trail, require override availability

### Component 3: Confidence Display Spec

When the AI is uncertain, how does the UI communicate that?

| Scenario | How confidence is shown | Override / clarification path |
|---|---|---|
| High confidence (>85%) | [e.g., no indicator needed] | [e.g., always can revise] |
| Medium confidence (50-85%) | [e.g., "based on limited data..."] | [e.g., show sources] |
| Low confidence (<50%) | [e.g., explicit flag] | [e.g., ask user to verify] |
| Unknown confidence | [e.g., "I'm not sure about this"] | [e.g., always] |

Rule: never hide uncertainty. A confident wrong answer is worse than an uncertain correct one.

### Component 4: Trust Trail Spec

For autonomous actions, specify the audit trail:

- **What is logged:** [list of actions recorded]
- **What is visible to user:** [summary / full log / on demand]
- **Retention:** [how long]
- **Reversibility:** [what can be undone, time window, how]
- **Explainability:** [can user see WHY AI made this decision]

Trust trail minimum: user can see what AI did, why, and how to undo within reasonable time window.

### Component 5: Override Policy

Specify veto points:

| Consequence | Override type | UX pattern |
|---|---|---|
| Irreversible (delete, send, publish) | Pre-action confirmation + undo window | Confirm dialog + "Undo" toast |
| Reversible but consequential | Post-action undo | "Undo" in toast for N seconds |
| Low consequence | None required | Action happens silently |

## Rules

- ❌ Feature classified as autonomous without trust trail
- ❌ Confidence score without reasoning ("87% confident" - in what?)
- ❌ No override on irreversible actions
- ❌ Error state that doesn't distinguish "AI failed" from "system failed"
- ❌ Trust trail that exists in logs but never surfaces to user
- ✅ User can always know: what did the AI do, why, and how to undo
- ✅ Confidence shown proportionally - not every response needs a score
- ✅ Failure mode is explicit: user knows the AI erred, not just that "something went wrong"
- ✅ Classification drives UX contract: tool / assisted / autonomous is not a label, it is a set of design requirements

## Red Flags

- "We don't want to overwhelm users with information" - this is a reason to calibrate disclosure, not eliminate it. What's the minimum users need to trust the result?
- "The AI is usually right" - disclosure is designed for when it's wrong, not when it's right.
- "We show a spinner, that's enough" - spinner is presence signal, not transparency signal. What is the AI doing during that spinner?
- "Users can always check the logs" - audit trail buried in settings is not disclosure. Disclosure is in the moment, at the action.

## Referências

- [references/disclosure-methodology.md](references/disclosure-methodology.md)
