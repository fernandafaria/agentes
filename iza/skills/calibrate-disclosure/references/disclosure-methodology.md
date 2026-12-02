# Disclosure Methodology - AI Trust Calibration

## Why Disclosure Is a Design Decision

Disclosure is not a legal checkbox. It is the mechanism through which users build (or break) trust with an AI system. Calibrated disclosure means:
- Showing enough for users to make informed decisions
- Not showing so much that disclosure noise drowns out signal
- Matching disclosure intensity to action stakes

The failure mode of too little disclosure: user acts on wrong AI output without knowing it was wrong.
The failure mode of too much disclosure: user stops reading disclosures and misses critical ones.

## Autonomy Spectrum

| Level | Description | UX contract |
|---|---|---|
| Tool | User triggers action; AI executes deterministically | Show result; no ongoing narration needed |
| Advisor | AI suggests; user decides each step | Show reasoning; invite disagreement |
| Delegate | AI acts on user's behalf; user reviews | Show complete trail; always allow undo |
| Autonomous | AI acts without per-action review | Require explicit opt-in; show aggregate audit; provide override |

Misclassification is expensive: a "tool" that secretly acts as "delegate" violates user expectation. A "delegate" designed as "advisor" wastes user attention.

## Confidence Display Patterns

**No display** - appropriate for: high-confidence, low-stakes results (grammar suggestion, autocomplete). Display would add noise without benefit.

**Hedging language** - "Based on the available data...", "This may not apply to..." Appropriate for: medium-stakes results where user should know to verify. Non-visual, woven into copy.

**Explicit confidence indicator** - "87% match", "Low confidence", "Based on 3 sources". Appropriate for: recommendations with decision consequence (medical, financial, legal). Must include reasoning, not just score.

**Uncertainty flag** - prominent warning that AI is unsure. Appropriate for: domain edge cases, hallucination-prone tasks, out-of-training-distribution input.

Rule: confidence score without reasoning is worse than no confidence score. "87% confident" with no explanation creates false precision.

## Trust Trail Patterns

A trust trail is the record of what the AI did, visible to the user.

**In-product audit log** - list of AI actions with timestamp, action taken, data accessed. Appropriate for: autonomous agents, data-sensitive features, regulated industries.

**Inline action summary** - "AI moved 3 files to Archive based on date. Undo?" Appropriate for: single-session automation. Shows specific action, offers immediate undo.

**Batch summary** - "This week, AI processed 47 emails, flagged 3, archived 22." Appropriate for: background automation where per-action trail would overwhelm.

**Explanation on demand** - "Why did the AI do this?" link that reveals reasoning. Appropriate for: recommendations and classifications where user might disagree.

Minimum trust trail: user can see what AI did, within a reasonable time window, with a path to undo or correct.

## Override Policy Design

Override requirements scale with consequence:

**Pre-action confirmation required:**
- Sending messages on user's behalf
- Financial transactions
- Publishing content
- Deleting data permanently
- Sharing with third parties

**Post-action undo available:**
- Archiving/hiding content
- Formatting changes
- Configuration updates
- Non-sensitive data classification

**Override not required (but always available):**
- Display/ordering changes
- Suggestions and drafts
- Information retrieval results

Override design principle: the user should never be trapped in an AI decision. Even if undo isn't available (technical constraint), the user should know they're in that state and what recourse exists.

## Failure Mode Disclosure

When AI fails, three things must be clear:
1. **That a failure occurred** - not obscured by generic "something went wrong"
2. **Who failed** - AI failure vs. system failure vs. external service failure vs. user error
3. **What to do** - specific next step, not "try again later"

Failure disclosure taxonomy:
- AI made a wrong prediction/recommendation → say so; offer to try with more context
- AI couldn't access required data → say what data was missing; offer path to provide it
- AI hit a capability limit → say what it can't do; don't imply it failed at something it never supported
- System error unrelated to AI → say it's a system error; don't attribute to AI capability
