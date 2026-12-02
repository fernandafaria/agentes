# Anti-Patterns - Calibrate-Trust Skill

---

## Anti-Pattern 1: Binary Autonomy Design

**What it looks like:**
"The agent does everything automatically. If the user wants more control, they can turn on 'approval mode' in settings."

**Why it fails:**
Binary autonomy treats a spectrum as a switch. The spectrum from auto-complete to silent execution has dozens of meaningful points. An agent that is either "fully autonomous" or "asks for everything" will either cause incidents or frustrate users into abandoning the feature.

The "turn on approval mode" escape hatch means: in production, most users will leave it off (friction cost), and the one user who needed it for a specific action will discover this after the agent has already acted.

**The tell:**
Trust matrix has only two states. No per-action calibration. Approval as an all-or-nothing mode.

**The fix:**
Per-action autonomy levels. The gradient is the design, not a setting. Every action gets an explicit level: AUTO, CONFIRM, ASK, SURRENDER. Different actions get different levels.

---

## Anti-Pattern 2: Time-Based Trust Ramp

**What it looks like:**
"After 30 days of use, users unlock advanced mode with higher automation."

**Why it fails:**
Time elapsed is not evidence of competence. A user who signed up 30 days ago and used the feature once is not a trusted user - they're a new user who hasn't returned. Time-based trust ramps promote users based on enrollment date, not demonstrated understanding.

When this user then receives elevated autonomy and the agent acts on something irreversible, the user's mental model was calibrated for Stage 1 behavior. The error surprises them in a way that evidence-based trust ramp would not.

**The tell:**
Trust stage upgrade is triggered by time ("30 days," "3 months") rather than by behavioral evidence (N successful actions, low correction rate, explicit delegation).

**The fix:**
Evidence-based milestones. Trust unlocks when usage data shows: N completions of type X, correction rate < threshold, explicit user permission + subsequent successful executions. Time may correlate with evidence but is never the trigger.

---

## Anti-Pattern 3: Missing Action in Inventory

**What it looks like:**
Trust matrix documents "reply to emails" as AUTO but doesn't separately document "forward to new external contact," "BCC additional recipients," "send with attachment."

**Why it fails:**
"Reply to emails" bundles multiple actions with different risk profiles. Forwarding to a new external contact has reversibility = 1 (the email is sent, damage potentially done). BCC'ing someone unexpected has blast radius = external. These cannot be collapsed into "reply."

The action that causes an incident is almost always the one that wasn't separately documented. Not because it was intentionally ignored - because it was assumed to be covered by a higher-level category.

**The tell:**
Action inventory uses categories ("manage emails," "schedule meetings," "update records") rather than specific verb + object actions. No consideration of sub-actions within each category.

**The fix:**
Decompose to the level of specific actions. For each category, ask: "What specific operations does this category include? What is the reversibility and blast radius of each?" Every action that could be autonomous must be explicitly listed.

---

## Anti-Pattern 4: No 3-Strike Rule or Equivalent Degradation

**What it looks like:**
"The agent will try again if it makes a mistake. Users can always undo."

**Why it fails:**
An agent that makes the same mistake three times on the same action type without degrading its autonomy is an agent that will make it a fourth time, and a fifth. "Users can always undo" is only true for reversible actions. For irreversible actions, undo is not available. For reversible actions, requiring users to repeatedly undo the same mistake is poor UX and breaks trust in the agent permanently.

The failure mode is progressive trust erosion: agent makes mistake, user undoes it, agent makes same mistake again, user undoes it again, user stops using the agent entirely.

**The tell:**
No mechanism to degrade autonomy after repeated errors. Error recovery is "user undoes and re-instructs." No state tracking of error patterns per action type.

**The fix:**
Track errors per user per action type. After 3 consecutive errors of the same type, downgrade that action type to SURRENDER and notify user explicitly. Require user to actively re-grant permission before reverting to previous level. This preserves trust on other action types while containing the failure mode.

---

## Anti-Pattern 5: Vague Non-Negotiable Floors

**What it looks like:**
"High-risk actions require confirmation. We'll use judgment to determine which actions are high-risk."

**Why it fails:**
"Use judgment" is not a floor - it's a process. Floors must be explicit and named to be enforceable. When a specific case arrives where someone argues "this particular action is fine to automate," a vague floor provides no resistance. The argument will be "this isn't really high-risk" and the floor erodes.

The pattern is well-documented: teams that start with "use judgment" on safety-critical decisions tend to drift toward "it's worked fine so far" as the justification for removing friction. This is fine until it isn't.

**The tell:**
Non-negotiable floors are described with adjectives ("high-risk," "sensitive," "important") without named action types and explicit rationale per category.

**The fix:**
Name each floor explicitly: `Floor 1: First email to new external contact - minimum SURRENDER. Reasoning: [...]`. The reasoning is what makes it defensible. "Because the email is irreversible and the user cannot assess impact in advance" is reasoning. "Because it feels risky" is not.

---

## Anti-Pattern 6: Trust Reset Not Triggered by Extended Inactivity

**What it looks like:**
"Users who return after months away retain their Stage 3 trust level. It's inconvenient to make them re-earn it."

**Why it fails:**
A user who was inactive for 90 days has changed context. They may have changed roles, the feature may have changed behavior, their understanding of what the agent does may be stale. Their Stage 3 status reflects a past version of their relationship with the agent.

When this user returns and the agent acts at Stage 3 autonomy on something the user now has a different expectation about, the mismatch is jarring. Trust is contextual, not permanent.

**The tell:**
No inactivity threshold in trust ramp design. Users can accumulate Stage 3 status and retain it indefinitely regardless of usage gap.

**The fix:**
Define an inactivity threshold (e.g., 60 days) after which trust stage resets to Stage 1. On re-engagement, fast-track path to rebuild trust (requires fewer evidence data points because user has prior history), but always with one Stage 1 session where the agent is more conservative.

---

## Anti-Pattern 7: Designing Trust Calibration Post-Launch

**What it looks like:**
"We'll ship the agent with basic autonomy and refine the trust levels based on user feedback after launch."

**Why it fails:**
Post-launch trust calibration means users experience the miscalibrated version first. For irreversible actions, the first experience is the lasting one. A user whose agent made an irreversible mistake in week one will have a different relationship with that agent than one whose agent was appropriately conservative first.

The data you need to "refine trust levels" - error rates, correction rates, override rates - is exactly the data you collect when the agent is already acting. You're using production users as your calibration dataset.

**The tell:**
No trust matrix in the pre-ship spec. "We'll monitor and adjust" as the trust calibration plan. No non-negotiable floors committed in writing before launch.

**The fix:**
Trust calibration is a pre-ship deliverable, not a post-ship optimization. Commit the trust matrix before launch. Floors are defined before seeing production data. The post-launch phase refines trust ramping speed, not the floor definitions.

---

## Anti-Pattern 8: Escalation to Human That Loses Context

**What it looks like:**
"When the agent can't handle something, it says 'I can't help with this. Please contact support.'"

**Why it fails:**
The handoff to human without context is not a graceful escalation - it is an abandonment. The user now has to re-explain everything to a human operator who knows nothing about the conversation. The agent had the context and threw it away.

This anti-pattern is most common in support agents where the fallback is "contact support" without any state transfer. The human agent receives an escalation with no context and the user has to start from scratch.

**The tell:**
Escalation protocol doesn't specify what context the agent packages and hands to the human. No state transfer in the handoff design. Escalation ends the agent session without preserving relevant history.

**The fix:**
When the agent escalates to SURRENDER, it packages: (1) what the user was trying to accomplish, (2) what the agent understood and attempted, (3) why the agent is escalating, (4) relevant context for human to continue. This package is non-optional. A SURRENDER without a context packet is the wrong kind of escalation.
