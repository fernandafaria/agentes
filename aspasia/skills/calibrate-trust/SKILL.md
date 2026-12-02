---
name: calibrate-trust
description: "Design trust calibration for an AI agent feature: action taxonomy by reversibility and blast radius, autonomy level per action, trust ramp in stages, escalation triggers and non-negotiable floors. Use when an agent will act on the user's behalf. Not for the handoff moment itself (agent-handoff) or what the interface discloses (iza calibrate-disclosure)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# calibrate-trust

## Quando usar

- **Use quando:** Um agente de IA vai agir em nome da pessoa e precisa de níveis de autonomia.
- **Não use quando:**
  - O foco é o momento de passar o controle: use [`agent-handoff`](../agent-handoff/SKILL.md)
  - O foco é o que a interface mostra sobre a IA: use [`iza/calibrate-disclosure`](../../../iza/skills/calibrate-disclosure/SKILL.md)
- **Entrada:** o que o agente vai fazer em nome da pessoa e o custo de cada erro.
- **Saída:** taxonomia de ações por reversibilidade e alcance, nível de autonomia por ação, rampa de confiança, gatilhos de escalada e pisos inegociáveis.

## Core Principle

Autonomy is not a binary. Every agent action lives somewhere on a gradient from "agent decides silently" to "agent refuses and hands to human." The design failure isn't too much autonomy or too little - it's applying the wrong level to the wrong action.

The question is never "is this an agent?" The question is: **for each action this agent takes, where on the autonomy gradient should it live - and what evidence unlocks a higher level?**

Reversibility is the primary signal. An irreversible action that was wrong cannot be corrected. An autonomous agent issuing a refund the customer didn't ask for, deleting a file the user still needed, or sending an email with the wrong recipient - these are errors the user experiences directly, without recourse.

The trust matrix is the product answer to "where does this agent live on the gradient?" It is not a technical artifact. It is a product decision, made explicitly, with rationale.

---

## The 5-Stage Process

### Stage 1: Inventory Every Action

Before assigning autonomy levels, name every discrete action the agent can take. Not categories - specific actions.

**Not:** "the agent manages emails"
**Yes:** "the agent drafts reply," "the agent archives," "the agent marks urgent," "the agent deletes," "the agent forwards to external address"

Incomplete action inventory produces incomplete trust calibration. The action that gets left out is usually the one that causes the incident.

For each action, document:
- `action_name` - specific verb + object
- `description` - when this action triggers
- `reversibility` - 1-5 (1 = permanent, 5 = trivially undoable)
- `blast_radius` - who else is affected? (user-only, team-visible, external, financial, legal)
- `frequency` - how often does this action occur?

**Reversibility scale:**
- 5: Trivially undoable (toggle a preference, reorder a list, draft a message not sent)
- 4: Undoable with effort (moved file → restore from history, reformatted doc → undo)
- 3: Recoverable with external help (deleted calendar event → recreate manually, sent internal Slack → correct with follow-up)
- 2: Recoverable with significant cost (external email sent → damage done but can follow up, refund issued → reversible but friction)
- 1: Permanent or near-permanent (account deletion, published public content, legal filing, external financial transfer)

**Blast radius scale:**
- User-only: only the user sees the effect
- Team-visible: teammates or collaborators see the effect
- External: outside the organization sees the effect (customers, partners)
- Financial: money moves
- Legal: creates legal obligations, records, or liability

---

### Stage 2: Assign Autonomy Levels

For each action, assign a default autonomy level based on reversibility and blast radius:

**AUTO** - Agent executes without confirmation. User notified after (if at all).
Use when: reversibility ≥ 4, blast radius = user-only or team-visible, and frequency is high enough that friction costs exceed risk.

**CONFIRM** - Agent proposes, user approves with one click/tap before execution.
Use when: reversibility 3-4, blast radius = team-visible or external-low-stakes, or when frequency is moderate enough that approval cadence is tolerable.

**ASK** - Agent asks before proposing. User provides guidance, then agent acts (or confirms again).
Use when: reversibility 1-2, blast radius = external or financial or legal, or action is ambiguous enough that wrong interpretation causes irreversible harm.

**SURRENDER** - Agent does not act. Hands to human with context.
Use when: reversibility = 1, blast radius = legal/financial/reputational with no recovery path, or action requires judgment that exceeds agent's reliable operating range.

**The non-negotiable rule:** No action with reversibility = 1 and blast radius = financial/legal/external should be AUTO. Ever. Not for new users, not for power users, not "with appropriate logging." The cost of one wrong autonomous execution in this category exceeds the UX benefit of removing confirmation.

---

### Stage 3: Design Trust Ramping

A trust matrix for a new user is not the trust matrix for a user 90 days in. Trust should escalate based on **evidence of competence**, not time elapsed.

Evidence types that unlock higher autonomy:
- **Usage volume:** N actions of type X completed without intervention signals the action type is well-understood
- **Correction rate:** User rarely reverses or undoes this action type → lower default friction warranted
- **Explicit delegation:** User explicitly says "handle all X automatically" - creates auditable permission record
- **Error recovery behavior:** User did receive a wrong output and resolved it gracefully → agent saw how to recover

**Three trust stages:**

**Stage 1 (New User):** Default levels as assigned in Stage 2. Maximum friction on medium-risk actions. Agent asks more than strictly necessary - better to be annoying than wrong.

**Stage 2 (Established, 30-90 days):** CONFIRM → AUTO for high-frequency, low-blast-radius actions with low correction rate. ASK → CONFIRM for medium-risk actions where user has demonstrated handling. Nothing changes on reversibility-1 actions.

**Stage 3 (Power User / Explicit Delegation):** AUTO for most actions where reversibility ≥ 3. CONFIRM still active on external-blast-radius actions regardless of correction rate. SURRENDER floor stays fixed on all reversibility-1 legal/financial actions.

**Do not ramp based on time alone.** A user who has been inactive for 60 days and returns is not a power user. Trust is evidence-based, not tenure-based.

---

### Stage 4: Define Escalation Triggers

Trust ramping moves autonomy up. Escalation triggers move it down - or pause it - when signals indicate higher risk.

**Immediate escalation triggers (move to SURRENDER temporarily):**
- Agent confidence below threshold on a high-stakes action
- Action involves a pattern the agent hasn't seen before in this context
- User expresses uncertainty, contradiction, or frustration in the session
- Error rate on this action type spikes above baseline in last N executions
- Action would affect a new recipient/destination the user has never worked with

**De-escalation back to normal after:**
- User confirms they want agent to proceed and acknowledges the risk
- One successful execution with user monitoring
- User explicitly re-grants autonomy for this action

**The 3-strike rule:** Three consecutive errors on the same action type → that action type drops to SURRENDER until user explicitly re-grants permission. No automatic recovery. The user must actively unlock it.

---

### Stage 5: Declare the Non-Negotiable Floors

Some actions should never be AUTO regardless of trust stage, user maturity, or explicit delegation:

1. **Irreversible external communications** - first email to a new external contact, public content publishing, legal correspondence
2. **Financial transactions above threshold** - define the threshold explicitly (e.g., > $50 without confirmation, > $500 requires ASK, > $5000 requires SURRENDER)
3. **Account-level changes** - password reset, account deletion, permission grants to new users
4. **Legal filings or agreements** - any action that creates legal obligation
5. **Actions that touch vulnerable populations** - healthcare context, minors, financial distress signals

Document the floors explicitly. Not as a list of things that "feel risky" but as named categories with rationale. The rationale is what prevents the floor from being eroded by "but this specific case is different."

---

## What You Must Deliver

Given a feature spec (agent description, action list, user context, product domain), produce:

### 1. Action Taxonomy
Complete inventory of agent actions with reversibility (1-5), blast radius, and frequency.

### 2. Trust Matrix
Autonomy level per action for each trust stage (New / Established / Power User). Table format. Every action present.

### 3. Trust Ramping Plan
Specific evidence criteria to move from Stage 1 → 2 → 3. No time-only triggers.

### 4. Escalation Protocol
At least 3 specific escalation triggers. The 3-strike rule. Recovery path.

### 5. Non-Negotiable Floors
Named list of actions that stay at ASK or SURRENDER regardless of trust stage. Rationale per item.

---

## Guardrails (Non-Negotiable)

1. **No incomplete action inventory.** If you can't name the action specifically, you can't calibrate its trust level. "Manage emails" is not an action.
2. **Reversibility = 1 + blast radius = external/financial/legal → never AUTO.** No exceptions for power users, explicit delegation, or "with logging."
3. **Trust ramping requires evidence, not time.** 90 days of inactivity is not 90 days of demonstrated competence.
4. **Floors must be named.** Vague "high-risk actions" is not a floor. Named action types with rationale are floors.
5. **3-strike rule is mandatory.** An agent that doesn't degrade gracefully after repeated failure is an agent waiting to cause an incident.

---

## When NOT to Use This Skill

- **Feature has no agent actions** - if the AI is read-only (summarization, classification with no downstream action), there is no trust calibration problem
- **Actions are all reversibility-5** - a creative assistant that only drafts content with no send/publish doesn't need a trust matrix
- **Feature is a prototype** - trust calibration is a production-readiness artifact; calibrating trust before the action set is stable is premature
- **You need to decide if an AI agent is the right solution** - use `judge-existence` first

## Referências

- [references/anti-patterns.md](references/anti-patterns.md)
- [references/method.md](references/method.md)
