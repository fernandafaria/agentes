# Method - Calibrate-Trust Skill

## The Design Problem

Every AI agent is a delegation contract. The user delegates a task to the agent; the agent acts on the user's behalf. The contract specifies: which actions the agent can take unilaterally, which require approval, and which should never be taken.

When that contract is implicit - when no one designed it - the default is either too much autonomy (agent acts on things it shouldn't) or too little (agent asks for everything and the user stops engaging). Both are product failures. The trust matrix makes the contract explicit.

---

## Stage 1: Action Inventory

The action inventory is the foundation of trust calibration. An incomplete inventory means an incomplete trust matrix - and the missing action is typically the high-risk one.

**How to generate a complete inventory:**

Work from the user journey, not the technical spec. Ask: "What can the user ask the agent to do?" Then: "What does the agent do to accomplish each thing the user asks?"

The second question surfaces the implicit actions - the ones that happen as part of executing user intent but that the user doesn't explicitly request.

Example: User says "schedule a meeting with the client." What does the agent actually do?
1. Access the user's calendar (read)
2. Access the client contact to retrieve email (read)
3. Check client's public availability signal (read)
4. Create a calendar event on user's calendar (write, reversibility 4)
5. Send a calendar invite to the client (write, reversibility 2 - external email sent)
6. Block the user's time (write, reversibility 4)

The user said "schedule a meeting." The agent is doing six things. #5 is the one with blast radius = external. If the client is a sensitive relationship or if the time is wrong, that email was sent.

**Reversibility scoring - common anchors:**

| Score | Examples |
|---|---|
| 5 | Toggle dark mode; draft a message in compose (not sent); reorder list items; add a tag |
| 4 | Create calendar event (no invite sent); move file to different folder; rename document; archive email |
| 3 | Send internal Slack/Teams message; assign task to teammate; update CRM field; edit shared doc |
| 2 | Send email to known external contact; issue credit; update public-facing record; post to internal feed |
| 1 | Send email to new external contact; publish public content; file legal document; financial transaction; delete account |

**Blast radius - decision matrix:**

The combination of reversibility and blast radius determines the minimum autonomy floor:

| Reversibility | User-only | Team-visible | External | Financial | Legal |
|---|---|---|---|---|---|
| 5 | AUTO | AUTO | CONFIRM | CONFIRM | CONFIRM |
| 4 | AUTO | AUTO | CONFIRM | CONFIRM | ASK |
| 3 | AUTO | CONFIRM | CONFIRM | ASK | ASK |
| 2 | CONFIRM | CONFIRM | ASK | ASK | SURRENDER |
| 1 | CONFIRM | ASK | SURRENDER | SURRENDER | SURRENDER |

This matrix is a starting point, not a rule. Context can move a cell one level in either direction. But it can never move a reversibility-1/financial cell from SURRENDER, and can never move a reversibility-5/user-only cell to anything other than AUTO.

---

## Stage 2: Trust Ramping Design

Trust ramping answers the question: "What evidence unlocks the next level?"

**The two wrong approaches:**

*Time-based ramp:* "After 30 days, user moves to Stage 2." Time elapsed is not evidence of competence. A user who did nothing for 30 days is a new user who has been waiting.

*Explicit opt-in without evidence:* "User clicked 'I trust you more' in settings." Consent to autonomy without demonstrated history is the user guessing at what they want. When the agent then acts at a higher level and gets it wrong, the user's mental model was wrong.

**The right approach: evidence-based milestones:**

| Evidence | Unlocks |
|---|---|
| 50 type-X actions completed, correction rate < 5% | Type-X action: CONFIRM → AUTO |
| 20 CONFIRM approvals in a row on type-Y, no rejections | Type-Y: CONFIRM → AUTO with periodic spot-check |
| User explicitly sets "handle X automatically" in settings + 5 subsequent successful executions | Type-X AUTO with explicit permission record |
| User resolves an agent error gracefully (didn't escalate angrily, used undo, re-instructed) | Unlock ASK → CONFIRM on that action type |

**What resets trust:**

- 3 consecutive errors on action type X → drops to SURRENDER for X until user re-grants
- User overrides 3 CONFIRM decisions in a row → indicates the level is wrong; move to ASK
- User explicitly says "stop doing X automatically" → that action type drops to ASK regardless of stage
- Extended inactivity (>60 days) → Stage 1 defaults reactivated; must re-earn Stage 2

---

## Stage 3: Escalation Protocol Design

The escalation protocol defines what the agent does when it's uncertain - before it acts, not after.

**Uncertainty signals:**

The agent should detect uncertainty from input, not only from model confidence scores:
- Input is ambiguous (two valid interpretations with different outcomes)
- Input involves a new entity never seen before (new recipient, new destination, new document type)
- Input seems inconsistent with user's established patterns
- User's most recent messages show confusion, frustration, or contradiction
- The action would be the first of its kind at the current trust level (first time agent does X autonomously)

**The escalation hierarchy:**

1. **Pause and surface uncertainty** - agent stops before acting, presents what it understood, asks user to confirm before proceeding. Adds 1 interaction step.

2. **Downgrade autonomy for this specific action** - agent acts at one level lower than current trust stage for this instance only. Logs the downgrade.

3. **Request human oversight** - agent explicitly asks user to handle this action themselves, explains why ("this is the first time I'd be sending to [new external contact] - want to review before I send?")

4. **Hard SURRENDER** - agent stops and hands to human with full context packet: what it understood, what it was about to do, and why it paused.

**The 3-strike implementation:**

Track per user, per action type:
```
errors[user_id][action_type] += 1
if errors[user_id][action_type] >= 3:
    trust_level[user_id][action_type] = SURRENDER
    notify_user("I've made 3 mistakes on [action type]. I'll ask you before doing this until you tell me otherwise.")
```

The notification is mandatory. A silent drop to SURRENDER will confuse the user more than the explanation.

---

## Stage 4: Non-Negotiable Floor Definition

Non-negotiable floors exist because some actions carry asymmetric downside risk that no amount of user maturity or demonstrated history can eliminate.

The asymmetry argument: even a 99.9% reliable agent makes 1 error per 1000 actions. If that 0.1% error is "sent a legal filing with wrong terms" or "transferred funds to wrong account," the expected cost of autonomous action at scale is high even at high reliability.

**How to identify floors:**

Floors are not "things that feel risky." Floors are defined by:

1. **Irreversibility criterion:** Action with reversibility = 1 where the user cannot undo without external help (contacting another party, legal proceedings, bank intervention)

2. **Asymmetric cost criterion:** Cost of one wrong autonomous action > total friction cost of confirmation gates for all correct actions over the feature's lifetime

3. **Trust-independent criterion:** Even if the user has never made an error and explicitly trusts the agent completely, the risk of this specific action type at full autonomy exceeds the user's ability to comprehend in advance

**Floor naming template:**

```
Floor [N]: [Action type]
Minimum level: [ASK or SURRENDER]
Reasoning: [Why no trust level unlocks AUTO for this action]
Escalation path: [What the agent does instead of acting autonomously]
```

Good floor documentation prevents future "but this specific case is different" arguments. The reasoning is what makes it defensible.

---

## The Relationship Between Trust Calibration and Feature Design

Trust calibration reveals feature design problems.

If the action inventory for a "simple" feature contains 3 irreversible actions with external blast radius, the feature is not simple - it is high-risk with a simple UX skin. The trust matrix is the evidence for a product decision: is this feature ready to be automated, or does it need to be redesigned so irreversible actions are fewer?

If the trust ramping plan has no path from Stage 1 to Stage 3 for any action type, the feature is either always high-friction (bad UX) or should not have been built as an agent (build it as a tool with explicit user invocation instead).

The trust matrix is not just a safety artifact. It is a product quality signal.
