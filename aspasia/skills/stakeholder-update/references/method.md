# Method: How to Write Stakeholder Updates with Executive Clarity

---

## Core Principle: Decision-First Communication

Stakeholders read updates to answer one question: **"What do I need to know, and what do I need to do?"**

Every other sentence in your update either serves that question or wastes their attention. The method forces you to answer that question before anything else.

---

## The Method in 5 Steps

### Step 1: Identify the Decision

Before writing anything, answer:

1. **What was decided?** (One sentence, no context yet)
2. **Who decided it?** (Name the person or group)
3. **When does it take effect?** (Date or condition)

```
❌ "We spent the week evaluating pricing models and had productive discussions."
   (No decision - this isn't an update, it's a diary entry.)

✅ "The exec team decided to move from monthly to annual-only billing, effective Q3."
   (Decision is crystal clear. Reader knows exactly what changed.)
```

If there was no decision, ask yourself: does this audience actually need an update this week? Silence is better than noise.

### Step 2: Calibrate Altitude to Audience

Different audiences need different abstractions of the same truth. The method scales:

| Format | Audience | Lead | Context depth | Ask detail |
|--------|----------|------|---------------|------------|
| **Slack** | Team, daily standup | Decision + 1-line why | None | 1 ask max |
| **Email** | Peer teams, direct leadership | Decision + TL;DR | 2-4 sentences | 2-3 asks with dates |
| **Board memo** | Board, exec team | Decision + strategic frame | Full trade-off analysis | Explicit asks with deadlines |

**The calibration rule:** Write for the busiest person in your audience. If the CEO reads your update between meetings, does it work?

### Step 3: Write Decision-First, Then Context

Structure locks in clarity:

```
1. DECISION (what, who, when)
2. CONTEXT (why, options considered, trade-offs)
3. IMPLICATIONS (what changes for whom)
4. BLOCKERS (what's stuck, who owns, by when)
5. ASKS (what you need, from whom, by when)
```

The order is non-negotiable. The reader can stop at any point. If they stop after the decision, they got the most important thing. If they need more, context follows. If they need to act, blockers and asks are at the end.

```
❌ "As we discussed last month, our pricing strategy has been under review, and after
   extensive analysis of competitor benchmarks and customer interviews, alongside
   evaluating the impact on our revenue model and growth trajectory, we have reached
   the conclusion that..." (Decision buried in paragraph 4.)

✅ "We're moving to annual-only billing. Here's why. Here's what it means for you.
   Here's what I need." (Decision in sentence one.)
```

### Step 4: Make Asks Actionable

Every ask must answer:

1. **What** specific action is needed?
2. **From whom** exactly? (Name the person or role)
3. **By when** is the deadline?
4. **Why** does this matter? (1-line consequence)

```
❌ "We need more engineering support on this."
   (What kind of support? From which team? For how long? By when?)

✅ "Need 2 backend engineers from Platform team for 3 sprints starting June 15.
   If we don't get them by June 10, the Q3 launch slips to Q4."
   (Crystal clear. The reader can say yes or no without asking follow-ups.)
```

### Step 5: Surface Blockers Early and With Owners

A blocker without an owner is a complaint. A blocker with an owner, deadline, and status is project management.

```
❌ "We're waiting on legal review."
   (Who owns it? Since when? When will it resolve?)

✅ "Legal review on pricing terms - Sarah Chen owns, filed June 1, due June 8.
   Sarah confirms she has what she needs."
   (Owner, deadline, status. If it slips, we know who to escalate to.)
```

Blockers should be in every update format except Slack (where only critical blockers surface). If you have zero blockers, say "No active blockers" - silence on blockers makes readers assume you're hiding them.

---

## Format-Specific Guidance

### Slack: Maximum Signal Density

The Slack format is brutal on purpose. If you can't say it in 5 lines, it's not ready for team consumption.

Rules:
- No bullet points (forces prose discipline)
- One decision per Slack update
- One blocker max, one ask max
- Context only if the ask doesn't make sense without it
- Default: public channel. DM updates don't scale.

```
Good Slack update:
"Decided to push the mobile launch from June 15 to July 1 - QA found 3 critical
bugs in payment flow. Engineering estimates fix by June 28 with 2 extra engineers.
Stuck on: iOS certificate renewal (David owns, due June 10). Need: QA to prioritize
payment regression testing this sprint."
```

### Email: The Skimmable Update

Email format serves two types of readers:
1. **Skimmers** - read subject + TL;DR, move on (80% of readers)
2. **Deep readers** - read full context, implications, asks (20% of readers)

Write the TL;DR so it stands alone. If the skimmer gets everything they need from the TL;DR, you succeeded.

Rules:
- Subject line is a decision: "[TOPIC]: We decided X - action needed by DATE"
- TL;DR is self-contained: decision + implication + ask
- Context section is for deep readers only
- No more than 3 asks per email

### Board Memo: The Archival Document

Board memo survives the meeting. Someone will reference it in 6 months to understand why a decision was made. Write with that reader in mind.

Rules:
- Options considered section is mandatory. Board needs to know you didn't jump to conclusion.
- Risks section is mandatory. Shows you've stress-tested the decision.
- Every metric has a target and a timeline.
- Asks to board are explicit: "Approve X" not "Discuss X."
- If the memo is for discussion (not decision), the status line makes that clear.

---

## Key Insight: One Truth, Different Altitudes

The same decision generates three documents:

1. **Slack to team:** "We're delaying launch by 2 weeks. QA found critical bugs. David owns iOS cert (June 10). Need QA to prioritize regression testing."

2. **Email to peer leads:** "Delaying mobile launch from June 15 to July 1 - 3 critical payment bugs found. This impacts your team because [X]. I need QA from your team for regression testing starting June 5."

3. **Board memo:** Full analysis of why the delay, what options were considered (ship with bugs vs. delay), risk assessment, timeline with milestones, metrics to track, explicit ask for board patience on Q3 revenue target.

Same truth. Different depth. The consistency across all three is non-negotiable - if the Slack says "Q3" and the board memo says "July 1," you have a trust problem.

---

## Red Flags in Stakeholder Updates

| Red Flag | What it means | Fix |
|----------|--------------|-----|
| Decision buried in paragraph 3 | Writer doesn't know what matters | Move decision to sentence 1 |
| "This week we did X, Y, Z" | Diary, not update | What changed? What was decided? |
| "We need more resources" | Vague ask, no owner | Specify what, from whom, by when, why |
| "Waiting on legal" | Blocker without owner or deadline | Add owner, date filed, due date |
| TL;DR longer than email body | TL;DR isn't a summary | Cut to decision + implication + ask |
| No blockers listed (but there are some) | Hiding problems from stakeholders | Surface them - stakeholders can help |
| Subject line "Update for this week" | Zero signal | Make it a decision: "Decided X - need Y by Z" |
| Board memo without options considered | Jumped to conclusion | Show what alternatives were evaluated |
| Different facts in Slack vs. email | Trust erosion | One truth, different altitudes |
| "Everything is going great" | Hiding bad news or not paying attention | Surface what's actually hard |
