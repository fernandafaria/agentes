# Method - Agent-Handoff Skill

## The Design Problem

A handoff is a moment of shared risk. The party losing control hopes the receiving party has enough context. The receiving party hopes the state they've received is accurate. When context is lost or state is wrong, neither party can work effectively.

Human-agent handoffs fail more often than human-human handoffs because there's an implicit assumption that the agent "remembers everything" - and so explicit state transfer feels redundant. It isn't. The agent's internal state is not the same as the explicit, structured summary a human needs to take over effectively.

---

## The Four Handoff States

Every agent feature can be modeled as a state machine with four states:

**Agent-Active:** The agent is in control. It is executing tasks, making decisions within its autonomy level, and notifying the user of progress. Human can interrupt at any time.

**Agent-Paused:** The agent has stopped executing. It is waiting for a human action before resuming. State is preserved. The agent has emitted a state packet.

**Human-Active:** The human has control. The agent is observing but not acting. Agent is available for queries and ready to resume.

**Collaborative:** Both agent and human are acting simultaneously. Agent acts on tasks it owns; human acts on tasks they've claimed. Conflicts resolved explicitly.

Transitions between states are the handoff moments. The protocol for each transition defines the handoff design.

---

## Transition Protocols

### Agent-Active → Agent-Paused

**Triggers:**
- Pre-action check: action meets CONFIRM/ASK threshold and agent is requesting approval
- Confidence threshold: agent confidence on upcoming action is below X%
- Phase completion: agent has finished a defined phase and human review is required
- Proactive check-in: defined interval has passed (e.g., after every 5 autonomous actions)
- Error pattern: agent has hit 3-strike rule on an action type

**What the agent must do:**
1. Finish the current atomic action (never interrupt mid-action)
2. Emit the state packet (see State Packet section below)
3. Explicitly signal: "I have paused at [point]. Here's where things stand: [state packet]. What I need from you: [specific decision or approval]."
4. Enter listening mode - respond to queries, do not act autonomously

**What the agent must not do:**
- Ask "should I continue?" repeatedly without providing new information (pestering)
- Drop state and just say "I'm ready for your input"
- Act before receiving a clear resume signal if in CONFIRM/ASK mode

### Agent-Paused → Human-Active

**Trigger:** Human indicates they want to take over, not just approve/reject an action.

**What happens:**
1. Agent confirms takeover: "I'll step back. Here's a summary of what I've done: [state packet]."
2. Agent clarifies what is and isn't reversible from the actions already taken
3. Agent makes clear it will not act until re-delegated

**Human experience:** Clear handoff moment. Human knows exactly where the agent stopped and why. Human can continue the work without re-reading conversation history.

### Human-Active → Agent-Active (Re-delegation)

**This is the most often poorly-designed transition.**

Before the agent resumes, it must:
1. Read what has changed since it paused (what did the human do?)
2. Construct the current state from the human's actions + its own prior state
3. Confirm understanding with the user if the state is materially different from when it paused
4. Get a resume signal (explicit: "you can continue" or implicit: clear user action that indicates delegation)

**What the agent must not do:**
- Resume immediately on the old state as if nothing happened
- Assume the human's changes are consistent with the agent's prior plan
- Ask the human to re-explain what they just did if the agent can read it from context

**The critical mistake:** Agent resumes from its paused state rather than the current state. Human has made changes. Agent overwrites or ignores them. Work is lost and human experience is that the agent is "dumb."

### Agent-Active → Human-Active (Emergency Takeover)

**Trigger:** Human explicitly takes over mid-task, often mid-action. This is the interrupt with highest risk of state loss.

**Required behavior:**
1. Agent finishes the current atomic action if < 2 seconds. If longer: abort and emit incomplete state.
2. Emit emergency state packet: "I was mid-task. Here's what I completed, what I started but didn't finish, and what was next."
3. Flag any side effects from the incomplete action explicitly

**The abort/emit decision:** If the in-progress action is irreversible (e.g., sending an email), the agent must complete it and flag it - aborting mid-send creates a worse state than completing and noting it. If the in-progress action is fully reversible (e.g., drafting), abort and note the draft.

---

## The State Packet

The state packet is the most important artifact in any handoff. It is the structured summary that allows the receiving party to understand where they are and act effectively.

**Minimum state packet fields:**

```
USER_INTENT: [What the user was trying to accomplish, in their own framing]
COMPLETED: [What the agent has finished, with outcomes]
IN_PROGRESS: [What the agent started but didn't finish, with current status]
PENDING: [What the agent was about to do next]
TRIGGER: [Why the handoff is occurring now]
IRREVERSIBLE: [Actions already taken that cannot be undone]
REVERSIBLE: [Actions taken that can be undone, with how to undo them]
NEXT_DECISION: [The specific thing the human needs to decide or do]
```

**The most important fields:** USER_INTENT, TRIGGER, IRREVERSIBLE, NEXT_DECISION.

A state packet that leaves out USER_INTENT makes the human reconstruct the user's goal from scratch. A state packet that omits IRREVERSIBLE creates risk of the human making decisions based on a false assumption that something can be undone.

**The state packet is not:**
- A chat history summary ("so far we've talked about...")
- A status update ("the agent has made good progress")
- A description of the agent's internal state ("my confidence is 0.7")

It is a structured briefing for someone who is about to take over a task mid-stream.

---

## Failure Recovery Handoff Design

Failure recovery handoffs require an additional element: the failure explanation.

The failure explanation must answer three questions:
1. What specific action failed? (not "I couldn't help" - the specific action and what went wrong)
2. What should the human do instead? (recovery path)
3. Will the agent try this again? (restoration plan)

**Restoration plan options:**
- **Immediate re-grant:** Agent can attempt again immediately if human confirms
- **Modified re-grant:** Agent can attempt a modified version of the action if human approves the modification
- **Permanent SURRENDER:** This action type is outside the agent's reliable operating range; human should handle it going forward
- **Deferred re-grant:** Agent will be ready to try again after human has handled the current instance

The restoration plan prevents the pattern of agents that repeatedly fail silently. Every failure recovery handoff either resolves the failure or explicitly assigns permanent ownership to the human.

---

## Collaborative Mode Design

Collaborative mode is the most complex and riskiest handoff design. Both parties are acting simultaneously, which creates the possibility of conflicting changes.

**Prerequisite: Exclusive ownership assignment**

Before entering collaborative mode, divide the task into sections where ownership is clear:
- "I will handle [X, Y, Z]; you handle [A, B, C]."
- "I will draft each section; you approve before I move to the next."

Collaborative mode without ownership assignment degrades into confusion about who is responsible for what.

**Version conflict protocol:**

When the human edits something the agent created or is working on:
1. Agent detects the change (requires change detection in the product layer)
2. Agent forks its internal state to incorporate the human's edit
3. If the human's edit is inconsistent with the agent's next planned action: agent surfaces the conflict explicitly and asks how to resolve it

The default resolution: human's edit wins. Agent's plan adjusts. Agent states explicitly: "I see you changed [X]. I'll adjust my plan for [Y] accordingly."

**Collaborative mode exit:**

Collaborative mode exits when:
- One party explicitly exits ("I'm done - continue on your own")
- A defined period of inactivity by the human passes (agent returns to Agent-Active)
- The task phase ends and a new phase requires re-establishing ownership

The exit is always explicit. The agent never assumes it has exclusive control again just because the human stopped making changes.
