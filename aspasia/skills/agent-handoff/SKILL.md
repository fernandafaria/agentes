---
name: agent-handoff
description: "Design the handoff protocol between human and agent: when the agent stops, when the human takes over, how both resume without losing state. Use for any agent workflow with human checkpoints. Not for autonomy levels per action (calibrate-trust) or tool versus agent decisions (iza handoff-tool-vs-agent)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# agent-handoff

## Quando usar

- **Use quando:** Um fluxo com agente precisa de pontos claros de passagem para a pessoa e de volta.
- **Não use quando:**
  - O foco é quanto o agente pode fazer sozinho: use [`calibrate-trust`](../calibrate-trust/SKILL.md)
  - A dúvida é se deve ser ferramenta ou agente: use [`iza/handoff-tool-vs-agent`](../../../iza/skills/handoff-tool-vs-agent/SKILL.md)
- **Entrada:** o fluxo do agente, os pontos em que um humano precisa decidir e o que pode dar errado em cada um.
- **Saída:** protocolo de handoff: gatilhos de parada, pacote de estado que passa para o humano, como retomar e o que nunca se perde.

## Core Principle

A human-agent handoff is not a feature flag. It is a designed transition - a moment where control, responsibility, and context move from one party to another. How that transition happens determines whether the agent is a capable collaborator or a source of friction and lost work.

Most handoff failures are not technical. They are design failures: the agent handed off without transferring state, the human handed back to the agent without confirming it's ready, or the transition happened at the wrong moment for the wrong reason.

The question is not "should this be an agent?" That decision is upstream. The question is: **given that this is an agent, how do humans and agents alternate - and what happens at every transition point?**

A well-designed handoff protocol answers this for every direction of transition:
- Agent → Human: when does the agent stop and give control back?
- Human → Agent: when and how does the human delegate back to the agent?
- Bidirectional (collaborative): how do both work simultaneously?

And for every transition, it answers: what state is transferred, what triggers the transition, and how does the receiving party know what happened?

---

## The 5-Stage Process

### Stage 1: Map the Handoff Points

Before designing protocols, name every moment in the user journey where a handoff could occur.

A handoff point is any moment where:
- The agent needs something from the human to proceed
- The human wants to take over or inspect what the agent is doing
- The agent has failed or is uncertain and needs human judgment
- The task is complete enough that the human should review before the agent continues

**For each handoff point, identify:**
- **Direction:** Agent → Human, Human → Agent, or Collaborative
- **Trigger:** What causes the transition? (agent uncertainty, irreversible action, user request, error, task phase completion)
- **Criticality:** What's the cost if this handoff fails? (agent continues when it shouldn't, human takes over but agent loses state, transition is jarring)

**Common handoff point types:**

*Pre-action confirmation:* Agent is about to take an action that meets a CONFIRM or ASK threshold from the trust matrix. Handoff gives the human a chance to review before the action executes.

*Error recovery:* Agent has failed on an action type (hits the 3-strike rule or confidence threshold). Handoff moves control to human, delivers context packet, and suspends agent for this action type.

*Task phase boundary:* Agent has completed a phase (research done, draft complete, data gathered) and human needs to review before the next phase begins.

*Human takeover:* User decides mid-task to handle something themselves. Agent must pause, preserve state, and be ready to resume cleanly.

*Proactive check-in:* Agent proactively pauses at a defined interval or checkpoint rather than waiting for something to go wrong.

---

### Stage 2: Design the State Transfer Protocol

Every handoff transfers state. State that's lost at handoff must be reconstructed by the receiving party - and reconstruction takes time, introduces errors, and breaks the user's experience of the agent as competent.

**Three types of state that must transfer:**

**1. Task state:** Where in the task is the agent? What has been completed? What remains? What decisions were made and why?

*Format:* Structured summary of completed work + remaining steps + decision log.
*Don't rely on:* Conversation history or chat context - those are episodic, not structured. The state packet must be explicit.

**2. Context state:** What does the agent know about the user's situation that's relevant to the handoff? What did the user say they care about? What constraints have emerged?

*Format:* User intent summary + stated constraints + any preferences observed during the session.
*Don't rely on:* The user re-explaining their context to the human operator - that's the agent's failure.

**3. Action state:** What actions has the agent taken? What are their effects? What is reversible vs. irreversible? What's pending?

*Format:* Action log with reversibility status. Especially important for irreversible actions already taken - the human needs to know what can't be undone.

**The minimum state packet for Agent → Human handoff:**
- What the user was trying to accomplish (in the user's language, not the agent's)
- What the agent has completed so far
- Why the agent is handing off (specific trigger)
- What the human needs to do next (the first decision point)
- What is irreversible and what can be undone

A handoff without this packet is an interruption, not a transition. The human arrives without context and the user's experience degrades.

---

### Stage 3: Design the Interrupt and Resume Protocol

A clean interrupt is one where the human can take over without losing the agent's work. A clean resume is one where the agent can pick up exactly where it left off without the user re-explaining anything.

**Interrupt protocol (Human takes over from Agent):**

The agent must:
1. Finish the current atomic action (not mid-action)
2. Emit the state packet (see Stage 2)
3. Explicitly signal "I have paused - here's where things stand"
4. Enter a listening mode: agent remains available but doesn't act until given a clear signal to resume

The agent must not:
- Continue acting while the human is taking over
- Drop context and wait passively with no state packet
- Ask the human "should I continue?" repeatedly (anti-pattern: pestering)

**Resume protocol (Agent picks up from Human):**

Before resuming, the agent must:
1. Read the current state (what did the human do while the agent was paused?)
2. Confirm its own understanding of the new situation
3. Get an explicit resume signal from the user (optional depending on trust stage)

The agent must not:
- Assume it knows what the human did during the pause
- Resume immediately on a stale state
- Pick up from where it was rather than from the current state

**State preservation during interrupt:**

The agent's state during interrupt must be:
- Explicit (not just conversation history)
- Stable (the state doesn't change while the agent is paused)
- Transferable (state can be handed to a human operator if needed)

---

### Stage 4: Design Failure Recovery Handoffs

Failure recovery handoffs are the highest-stakes transitions. They occur when the agent has failed, is failing, or is about to fail in a way that requires human intervention.

**Three failure modes that require handoff:**

**1. Confidence failure:** Agent's internal confidence on the current action is below threshold. The agent knows it might be wrong before acting.
*Response:* ASK before acting, surface uncertainty explicitly. Not "I think X" - "I'm uncertain whether X or Y - what should I do?"

**2. Error pattern:** Agent has made the same mistake N times (3-strike rule). The pattern indicates a systematic gap, not a one-time error.
*Response:* SURRENDER for this action type. Explicit notification to user: "I've made N mistakes on [action type]. I'll stop handling this until you re-grant permission."

**3. Scope failure:** Input is outside the agent's operating envelope. The agent receives a request it cannot handle reliably.
*Response:* SURRENDER immediately. State packet includes: what the user asked, why this is outside scope, and what the human should do instead.

**What failure recovery handoffs must include:**

- Explicit statement of what failed (not "I can't help with this" - "I failed to [specific action] because [specific reason]")
- State packet (same format as Stage 2)
- Recovery path (what can the human do next, or what can the agent attempt differently)
- Restoration plan (if the agent will resume, under what conditions and at what trust level)

**What failure recovery handoffs must not include:**

- Silent failure (agent stops acting without notification)
- False confidence ("I'll try again" without acknowledging the failure pattern)
- Blame transfer ("the system doesn't support this" when the agent is the system)

---

### Stage 5: Design the Collaborative Handoff Mode

Some tasks benefit from human and agent working simultaneously rather than sequentially. This is the most complex handoff mode because neither party has exclusive control.

**When collaborative mode is appropriate:**

- Real-time review tasks (human reviews agent drafts as they're created)
- Approval-while-doing tasks (agent executes step N while human reviews step N-1)
- Refinement tasks (human adjusts agent outputs in real-time)

**Collaborative mode requires:**

1. **Clear ownership boundaries:** Which decisions belong to the agent? Which to the human? What happens when they conflict?

2. **Version management:** When the human edits the agent's output mid-task, the agent must work from the human-edited version, not its own original.

3. **Conflict resolution protocol:** If the agent's next action would conflict with what the human just did - who wins? (Default: human wins; agent surfaces the conflict and asks)

4. **Explicit exit from collaborative mode:** Collaborative mode ends when either party explicitly exits. The agent doesn't assume collaborative mode is still active after a gap in human activity.

---

## What You Must Deliver

Given a feature spec (agent description, user journey, context), produce:

### 1. Handoff Point Map
Every moment in the user journey where a handoff could occur. Direction, trigger, criticality.

### 2. State Transfer Protocol
Format for the state packet at each handoff type. Minimum: task state, context state, action state.

### 3. Interrupt/Resume Protocol
How the human takes over cleanly. How the agent resumes without re-explaining. State preservation requirements.

### 4. Failure Recovery Protocol
Protocols for confidence failure, error pattern, and scope failure. State packet format for each. Restoration plan.

### 5. Collaboration Mode Design (if applicable)
Ownership boundaries, version management, conflict resolution, mode exit.

---

## Guardrails (Non-Negotiable)

1. **No stateless handoffs.** Every Agent → Human transition includes a state packet. A handoff without a state packet is an interruption, not a transition.
2. **No mid-action interrupts.** The agent finishes the current atomic action before transferring control. Stopping mid-action leaves the system in an undefined state.
3. **Human override is always available.** The user can always take control at any point. No handoff design should make this difficult. User veto is non-negotiable.
4. **Resume from current state, not from paused state.** Agent resumes based on what is true now, not what was true when it paused. Confirm current state before acting.
5. **Failure recovery explicitly names the failure.** "I can't help with this" is not failure recovery. The specific action that failed and the specific reason must be stated.

---

## When NOT to Use This Skill

- **Feature is not an agent** - use `calibrate-trust` to determine what agent actions need what autonomy levels; use this skill to design the transitions between those levels
- **Agent has no user-facing actions** - background processes with no user interaction don't have handoff moments
- **You need to decide if this should be an agent or a tool** - this decision is upstream; use `judge-existence` first

## Referências

- [references/anti-patterns.md](references/anti-patterns.md)
- [references/method.md](references/method.md)
