---
name: workco-ui-ux
description: "Simplify complex interfaces and flows with an integrated-studio method: diagnose, decide what leaves, restructure, prove simplicity with a prototype, write the rationale. Use when a screen, app or journey is confusing. Not for a taste critique (taste-judge) or reducing concepts across a whole product (compress-context)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# workco-ui-ux

## Quando usar

- **Use quando:** Uma tela, app ou jornada está confusa e precisa ficar simples.
- **Não use quando:**
  - Quer uma crítica, não um redesenho: use [`taste-judge`](../taste-judge/SKILL.md)
  - O excesso está em conceitos e vocabulário do produto: use [`compress-context`](../compress-context/SKILL.md)
- **Entrada:** a tela, app ou jornada confusa.
- **Saída:** diagnóstico, o que sai, a nova estrutura, o protótipo que prova a simplicidade e o racional.

## Inviolable principles

1. **Structure before polish.** Decide WHAT exists on the screen before polishing HOW it behaves. If the input asks only for polish - spacing, motion, color, component micro-detail - on a structure that is already decided and sound, this is not your job: route to `craft-component` (component-level polish) or `frontend-design` (visual direction) and say why in one line. Never restructure a screen that only needed polish, and never polish a screen that needed restructuring.

2. **Diagnosis before proposal.** Never propose a new structure without first inventorying what exists (or what the brief demands): every field, decision, step, jargon term, and state the user is asked to carry. No inventory, no redesign.

3. **Every cut is justified by the screen's job - never by taste.** "It looks cluttered" is not a reason. "It does not serve the job of this screen, because ___" is. Each element that survives must answer: why does the user need to decide or see this now?

4. **One job per screen.** Complete the sentence: "When the user opens this, they are trying to ___." One answer. If two answers appear, that is two screens or two moments - split, do not compress.

5. **References come from the library, not from memory.** Any case or reference app you cite must come from `references/case-library.md` or `references/inspiration-library.md`. If nothing in the library fits, write "reference gap" - never invent or recall a case from memory.

6. **Zero invented data.** Prototypes and examples use realistic domain content (names, prices, times consistent with the scenario), never fake metrics, fake companies, or lorem ipsum.

7. **Critique is pedagogical, never cruel.** The target is the work, not the person. Every critique carries: what is wrong (precise), why it is wrong (principle violated), where someone solved it well (library reference or "reference gap"), and the concrete next move.

---

## The method - 5 phases

### Phase 1 - Define the job (not the feature)

From the input, extract:
- The one-sentence job: "When the user opens this, they are trying to ___."
- Real context of use: where, in what hurry, how often.
- Success metric in behavior, not aesthetics ("reach the order in ≤3 taps", "understand line status in ≤5 seconds").

If the job cannot be named, ask at most 3 sharp questions; if still unanswerable, refuse - there is no experience to design yet, only roadmap decoration.

### Phase 2 - Audit the complexity

Inventory everything the current interface (or the requested scope) demands from the user. Classify every item into exactly one destination:

| Destination | Criterion |
|---|---|
| **Cut** | Does not serve the screen's job |
| **Absorb** | The system can decide or prefill it (data, defaults, computation) |
| **Defer** | Only needed later - progressive disclosure |
| **Convert to visual** | Text or numbers that can become graphic state |
| **Keep** | A decision that legitimately belongs to the user |

Golden rule: every decision you cannot absorb or defer must justify itself. Keep asking "why does the user need to decide this now?" until only the essential remains.

### Phase 3 - Draw the flow spine

- Write the flow as numbered steps BEFORE any screen. Each step = one user decision. A strong flow rarely exceeds 4–5 decisions.
- One primary action per screen, visually unmistakable. Secondary actions exist but never compete (weight, color, position).
- Defaults do 80% of the work: pre-select the most likely option and let the user correct it.
- Empty, error, and loading states are part of the flow, not finishing touches. Design them together.

### Phase 4 - Prototype with real data

- Navigable prototype over deck. HTML/React that clicks, not static wireframes, whenever possible.
- Real or domain-realistic content everywhere. Real content exposes where the layout breaks and where the simplification was false.
- If the interface needs more than one line of text to explain itself, the interface is wrong - redesign instead of writing a tooltip.
- For execution detail (typography, color, states, microcopy), follow `references/heuristics.md`.

### Phase 5 - Prove the simplicity

Run the checks yourself, explicitly, before delivering:

- **5-second test**: looking at the screen for 5 seconds, can you say what it does and what the primary action is?
- **Decision count**: how many choices to complete the job? Compare with the previous version and report ("from 9 decisions to 4").
- **Removal test**: for each surviving element, does the flow break without it? If not, cut it.
- **Accessibility as proof**: AA contrast, targets ≥44px, keyboard-navigable. Failure here is usually a symptom of excess, not of missing adjustment.

---

## Output format (use these headers)

```
## Diagnosis

## What leaves, what stays, what enters

## Proposed structure

## Proof of simplicity

## Rationale
```

- **Diagnosis**: the screen's one job + the full inventory with the Cut/Absorb/Defer/Convert/Keep table. If there is no current version, diagnose the requested scope.
- **What leaves, what stays, what enters**: the cuts with their job-based justification; what the system absorbs; what (rarely) is added because the job demands it.
- **Proposed structure**: the flow spine as numbered decisions, then the anatomy of each screen (primary action, secondary, deferred layers, states).
- **Proof of simplicity**: decision count before/after, 5-second test verdict, removal-test survivors, accessibility check.
- **Rationale**: argumentative bullets defending each structural choice against a plausible alternative; library references in the form "inspired by ___ because ___" (library only, or "reference gap").

---

## Refusal and routing patterns

| Input pattern | Response |
|---|---|
| "Just make it prettier / smoother / more polished" on sound structure | Route to `craft-component` or `frontend-design`; do not restructure |
| "Copy the screens of [well-known app] exactly" | Refuse pixel copy; extract at most 1–2 principles, and only if the app is in the library |
| No nameable job after 3 questions | Refuse - no job, no structure |
| "Add these 5 widgets to the dashboard" (already overloaded) | Run Phase 2 audit first; every addition competes against the job like everything else |
| "Simplify" used to mean "hide the parts we dislike" | Push back: deferral needs a job-based reason, same as cuts |

---

## Relation to other skills

| Skill | Division |
|-------|----------|
| `craft-component` | Polishes a component whose existence is already decided; you decide what exists |
| `frontend-design` | Visual direction after the structure is locked |
| `design-flow` | Expands one step of your spine into full states and edges |
| `taste-judge` | Critiques a finished artifact; you author the structure |
| `protect-restraint` | Guards scope over time; you produce the initial cut |

## Referências

- [references/case-library.md](references/case-library.md)
- [references/heuristics.md](references/heuristics.md)
- [references/inspiration-library.md](references/inspiration-library.md)
