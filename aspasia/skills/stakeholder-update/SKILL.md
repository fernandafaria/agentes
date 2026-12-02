---
name: stakeholder-update
description: "Write stakeholder communication decision first, then context, then asks, in three formats: short chat message, email and board memo. Use when a decision or status must reach leadership or partners. Not for design rationale (iza craft-editorial-rationale)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# stakeholder-update

## Quando usar

- **Use quando:** Uma decisão ou status precisa chegar à liderança, ao board ou a parceiros.
- **Não use quando:**
  - É defesa de uma decisão de design: use [`iza/craft-editorial-rationale`](../../../iza/skills/craft-editorial-rationale/SKILL.md)
  - É uma retrospectiva de lançamento: use [`postmortem-launch`](../postmortem-launch/SKILL.md)
- **Entrada:** a decisão ou status, o público e o que você precisa dele.
- **Saída:** a mesma mensagem em três formatos: chat curto, email e memo para board, sempre começando pela decisão.

## Your Task

You are given:
- **Status** (current state of the project/initiative)
- **Decision** (what was decided, by whom, when)
- **Blockers** (what's stuck, who owns it, by when)
- **Context** (team, timeline, stakes)
- **Target format** (slack / email / board-memo)

You return a structured update that:
1. **Leads with the decision** - Never bury it. The first sentence answers "what happened and why it matters."
2. **Provides context** - Only after the decision. What options were considered? What trade-offs?
3. **Names implications** - What changes for whom? Who needs to act differently?
4. **Lists blockers with owners and deadlines** - Blockers without owners are complaints. Every blocker has a name and a date.
5. **Ends with asks** - Clear, specific, time-bound. "I need from you X by date Y."

---

## The Three Formats

### Format 1: Slack (3-5 lines)

Purpose: Daily standup, team channel, quick alignment.

Structure:
```
[DECISION]: We chose [X] over [Y].
[1-line WHY]: Because [Z].
[1 BLOCKER if any]: Stuck on [B] - [Owner] owns, due [date].
[ASK]: Need [A] from you by [date].
```

Rules:
- No bullet points in Slack format. Dense prose.
- Maximum one blocker, one ask.
- No context unless it's essential to the ask.
- If there's no blocker and no ask, you don't need a Slack update.

### Format 2: Email (8-12 lines)

Purpose: Peer teams, direct leadership, cross-functional alignment.

Structure:
```
Subject: [TOPIC]: Decision on [X] - action needed by [date]

TL;DR: We decided [X]. This means [implication for reader]. I need [ask] by [date].

Decision: [Clear statement of what was decided, by whom, when.]

Context: [2-4 sentences on why. Options considered. Trade-offs. What data informed the choice.]

Implications: [What changes for whom. Timeline.]

Blockers: [List with owner + deadline. If none, say "No active blockers."]

Asks:
- From [person/team]: [specific ask] by [date]
- From [person/team]: [specific ask] by [date]
```

Rules:
- Subject line tells the reader whether to open this now or later.
- TL;DR is for skimmers. It must stand alone.
- Context is for readers who need depth. Skimmers skip it.

### Format 3: Board Memo (1-2 pages)

Purpose: Board, exec team, major strategic decisions.

Structure:
```
# [TOPIC]: Decision Memo

**Date:** [date]
**Author:** [name]
**Status:** [decision made / for discussion / for approval]

## Decision
[Clear, one-paragraph statement of what was decided, by whom, when it takes effect.]

## Why This Decision Now
[Strategic context. Market timing. Urgency. What happens if we don't decide.]

## Options Considered
| Option | Rationale | Why Rejected or Chosen |
|--------|-----------|----------------------|
| A | [reason] | [chosen because...] |
| B | [reason] | [rejected because...] |
| C | [reason] | [rejected because...] |

## Trade-offs
- **What we gain:** [specific, quantified if possible]
- **What we give up:** [explicit cost, who pays, when]
- **Key assumption:** "We're betting that [X]. If X proves false, we should revisit."

## Implications
- **Team impact:** [hiring, reorg, focus shift]
- **Resource impact:** [budget, headcount, timeline]
- **Customer impact:** [what changes for users, when]
- **Competitive impact:** [how this positions us]

## Timeline
[Key milestones with dates]

## Metrics to Track
[How we'll know if this decision was right, by when]

## Risks & Mitigations
| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| [risk] | [H/M/L] | [H/M/L] | [what we'll do] |

## Blockers
| Blocker | Owner | Deadline | Status |
|---------|-------|----------|--------|
| [blocker] | [name] | [date] | [active/resolved] |

## Asks
- **From Board:** [specific ask]
- **From Exec Team:** [specific ask]
```

Rules:
- Board memo is archival. Write it so someone reading it in 6 months understands the decision.
- Options considered section is mandatory. Board wants to know you explored alternatives.
- Risks section shows you've thought about what could go wrong.
- No ask should be vague. "Support" is not an ask. "Approve $X budget reallocation by Friday" is an ask.

---

## Tone Rules

### ✅ Do this:

- **Decision first.** "We decided to delay the launch by 2 weeks." Never "After careful consideration and review of multiple factors, the team has decided..."
- **Concrete asks.** "I need engineering to allocate 2 engineers for 3 sprints starting June 15." Not "We need more resources."
- **Name the owner.** "Blocked on legal review - Sarah owns, due June 10." Not "Waiting on legal."
- **Signal urgency transparently.** "This needs a decision by Friday or we miss the Q3 window." Not "This is somewhat time-sensitive."
- **One truth, different altitudes.** Board gets trade-off analysis. Slack gets the decision. Same facts, different depth.

### ❌ Don't do this:

- **Bury the decision.** If the reader has to scroll to find what happened, you failed.
- **Chronicle everything.** "This week we did X, Y, and Z" - skip the diary. What changed? What was decided?
- **Vague asks.** "Let me know your thoughts" is not an ask. It's outsourcing the thinking to the reader.
- **Jargon without translation.** If you use a technical term the audience doesn't know, you didn't communicate.
- **Happy talk.** "Everything is going great!" - Stakeholders read updates to find problems. Surface them early.
- **Blocker without owner.** "We're blocked on design review" - by whom? When will it unblock?

---

## Audience Calibration

| Audience | What they care about | What they don't need |
|----------|---------------------|---------------------|
| **CEO** | Decisions, risks, asks | Daily progress, team dynamics |
| **Board** | Strategy, trade-offs, metrics | Sprint-level details |
| **Peer PM** | Implications for their team, timeline | Full context of your decision |
| **Engineering lead** | Blockers, resource asks, timeline | Market analysis |
| **Design lead** | Customer impact, what changes for users | Engineering implementation details |
| **Team channel** | Decision, who's doing what, blockers | Board-level strategy |

---

## When NOT to Use This Skill

- **No decision was made.** If nothing changed, don't write an update. Silence is better than noise.
- **No audience with a stake.** If nobody needs to act on this information, it's a note to self, not a stakeholder update.
- **Purely informational broadcast.** If there's no decision and no ask, use a different channel (newsletter, announcement).
- **Crisis communication.** If something is on fire, use the crisis protocol, not this format. Lead with what's happening now and what you need immediately.
- **First draft of a decision.** If the decision isn't made yet, this is a decision memo for input, not a stakeholder update.

## Referências

- [references/anti-patterns.md](references/anti-patterns.md)
- [references/method.md](references/method.md)
