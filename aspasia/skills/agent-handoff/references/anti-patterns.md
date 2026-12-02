# Anti-Patterns - Agent-Handoff Skill

---

## Anti-Pattern 1: Stateless Handoff ("Contact Support")

**What it looks like:**
Agent says "I can't help with this. Please contact support."

**Why it fails:**
The agent had all the context: what the user was trying to accomplish, what it attempted, what failed. It discarded all of it at the handoff boundary. The human operator receives an escalation with nothing. The user has to start over.

This is the most common and most damaging handoff failure. It turns the agent from a useful collaborator into an obstacle that forces users to repeat work.

**The tell:**
Escalation message has no context. "Contact support" with no state packet. Human operator can't see what the agent tried.

**The fix:**
State packet is mandatory at every Agent → Human handoff. At minimum: USER_INTENT, COMPLETED, TRIGGER, NEXT_DECISION. The human operator starts from the agent's context, not from scratch.

---

## Anti-Pattern 2: Mid-Action Interrupt

**What it looks like:**
Agent is mid-way through sending an email (constructing recipients, composing body, preparing to send). User interrupts. Agent stops. Email half-sent - or context lost entirely.

**Why it fails:**
Stopping mid-action leaves the system in an indeterminate state. If the action was partially executed (some recipients received the email, others didn't), the failure mode is worse than either completing or aborting cleanly. If context is lost, the user can't tell whether the action happened or not.

**The tell:**
Interrupt protocol doesn't specify when the agent stops vs. completes the current action. No distinction between atomic actions (complete before stopping) and multi-step operations (checkpoint between steps).

**The fix:**
Agent finishes the current atomic action before transferring control. If the atomic action is irreversible and short (< 2 seconds): complete it and flag it. If the atomic action is long: abort, emit incomplete state, flag the partial execution explicitly. Never stop mid-atomic-action.

---

## Anti-Pattern 3: Resume from Paused State (Not Current State)

**What it looks like:**
Agent paused at step 3 of 7. Human took over, completed step 3 differently, moved to step 4. Agent resumes: "Continuing from step 3 where I left off..." - overwrites the human's step 3 work.

**Why it fails:**
The agent resumes from its own internal state at the time of pause rather than from the current state of the task. The human's work is erased or ignored. This is the "dumb agent" experience - agent acts as if the human didn't exist during the pause.

**The tell:**
Resume protocol says "agent continues from where it paused." No step to read current state before resuming. No reconciliation with what changed during the pause.

**The fix:**
Before resuming, agent reads current state. If state has changed from paused state, agent acknowledges the change explicitly: "I see you've [changed X]. I'll continue from [current state]." Resume is from the current state, not the paused state.

---

## Anti-Pattern 4: Pestering at Pause

**What it looks like:**
Agent pauses for approval. Human hasn't responded in 30 seconds. Agent: "Are you still there? Do you want me to continue?" 30 seconds later: "Just checking - should I proceed?" 30 seconds later: "I'm ready when you are!"

**Why it fails:**
The human is busy. Repeated check-ins interrupt focus and create a negative experience with the agent. The agent is treating silence as a problem rather than as the human's prerogative. An agent that demands constant attention will be disabled.

**The tell:**
No defined wait behavior in the pause state. Agent sends periodic reminders or check-ins. No logic distinguishing "human is thinking" from "human has abandoned the task."

**The fix:**
Define explicit wait behavior: agent pauses and waits silently. One optional reminder after a defined threshold (e.g., 10 minutes for an async task). After that: agent stays paused indefinitely until the human acts. If the human abandons the task, the session ends and state is preserved for when they return.

---

## Anti-Pattern 5: Collaborative Mode Without Ownership Assignment

**What it looks like:**
"User and agent will work together on the document." Both start making changes. Agent updates the introduction. User updates the introduction. Agent overwrites the user's version. User gets frustrated.

**Why it fails:**
Collaborative mode without exclusive ownership assignment is a merge conflict factory. Two parties editing the same artifact without a protocol for resolving conflicts creates a worse experience than either party working alone.

**The tell:**
Collaborative mode enabled without defining who owns which parts of the task. No conflict detection. No conflict resolution protocol.

**The fix:**
Before entering collaborative mode, divide ownership: "I'll draft sections 1, 3, 5 - you handle 2, 4, 6" or "I draft each section, you approve before I move on." If ownership can't be cleanly divided, don't use collaborative mode. Use sequential mode instead: agent produces, human reviews, agent revises.

---

## Anti-Pattern 6: Silent Failure Recovery

**What it looks like:**
Agent fails to complete an action. Instead of escalating, it silently moves to the next step. User discovers the failure later when the missing action creates a problem downstream.

**Why it fails:**
Silent failure is the worst form of agent error because it's invisible. The user trusts that the agent did what it was supposed to do. When the failure surface shows up (missing data, skipped task, incorrect downstream result), the root cause is hard to trace.

**The tell:**
No failure recovery protocol. Agent error handling is "retry silently" or "skip and continue." No notification to user when an action fails.

**The fix:**
Every action failure is surfaced explicitly. Not generically ("there was an error") but specifically ("I was unable to [send the calendar invite to external_contact@company.com] because [reason]. The invite was not sent. You'll need to [action]."). Silent failure is prohibited.

---

## Anti-Pattern 7: Veto-Proof Autonomy

**What it looks like:**
"The agent will complete the task to completion for efficiency. If you want to review, you can look at the results afterward."

**Why it fails:**
An agent that can't be interrupted mid-task doesn't have a handoff design - it has a one-way door. The human can inspect after completion but cannot influence during execution. If the agent makes an error early in a multi-step task, all subsequent steps may be invalidated. The human's only recovery option is to undo everything and start over.

**The tell:**
No interrupt mechanism described. Handoff protocol only covers the beginning and end of the task. No mid-task takeover path.

**The fix:**
Human override is always available. At any point during execution, the human can issue an interrupt signal and the agent pauses cleanly. This is a non-negotiable design requirement. Any agent that removes this capability is removing the user's ability to course-correct.

---

## Anti-Pattern 8: One-Way Handoff (No Re-delegation Path)

**What it looks like:**
Agent escalates to human. Human resolves the issue. There's no mechanism for the human to hand back to the agent. Human must complete the rest of the task manually.

**Why it fails:**
The value of an agent is that it can resume work after a human intervention. If every human intervention permanently removes the agent from the task, the escalation cost is too high - teams will avoid escalating even when they should, to preserve agent efficiency.

**The tell:**
No Human-Active → Agent-Active transition designed. Handoff only goes in one direction: agent → human.

**The fix:**
Design the re-delegation path explicitly. After human handles the escalated action, there's a clear signal (explicit: "continue" or "you can take it from here"; or implicit: user returns focus to the agent interface). Agent reads current state, confirms it understands the updated situation, and resumes. Re-delegation should be as low-friction as the initial delegation.
