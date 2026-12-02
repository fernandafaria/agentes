# Interaction as Relationship - Methodology

## The Relationship Model

Interface design defaults to transaction thinking: user sends command → system executes → done. Relationship thinking is different: user acts → system responds with presence, memory, and consistency.

Three axes:

**Presence** - the interface is always in conversation. Silence is a message (usually: "I didn't hear you" or "I don't care"). Every action deserves acknowledgment proportional to its importance.

**Memory** - relationships require continuity. A partner who forgets what you told them yesterday is not a partner. Interfaces that force users to re-enter preferences, re-configure filters, or restart interrupted flows treat each session as the first meeting.

**Voice** - personality should not split under pressure. A product that is warm and helpful when things go well, but mechanical and cold when things break, has two personalities. Users trust consistent characters.

## Feedback Taxonomy

Not all feedback is equal. Match intensity to action importance:

| Action category | Feedback type | Example |
|---|---|---|
| Destructive (delete, cancel) | Explicit confirmation + result | "Deleted. Undo available for 5s." |
| Irreversible | Warning before + confirmation after | "This can't be undone. - Confirmed and locked." |
| Saving/persisting | Subtle acknowledgment | Autosave indicator, checkmark |
| Async operations | Progress + completion | Spinner → percentage → "Done" |
| Navigation | Spatial orientation | Breadcrumbs, selected state, back label |
| Micro-interactions | Immediate tactile | Button fill, hover state, focus ring |

Missing feedback = the interface treating the user's action as if it didn't happen.

## Memory Hierarchy

What to remember, by priority:

1. **Work in progress** - draft states, multi-step form progress, unsaved configurations
2. **User preferences** - layout choices, filter settings, display density, language
3. **Spatial position** - scroll position in lists, last visited item, open/closed panels
4. **Contextual state** - what they were looking for, recent actions, previous searches
5. **Session context** - where they came from, why they likely arrived

Each forgotten item is friction that scales with user frequency. A daily user who re-filters a table every session will eventually leave.

## Voice Consistency Framework

Map your product's voice across four states:

**Success:** How does the interface celebrate or confirm? (Warm or neutral? Effusive or quiet?)
**Waiting:** How does it communicate patience? (Friendly or robotic? Specific or vague?)
**Error:** How does it communicate failure? (Helpful or accusatory? Specific or generic?)
**Empty:** How does it invite first use? (Encouraging or clinical? Contextual or generic?)

Consistent voice means the character is recognizable across all four. A product that says "Great job! ✨" on success and "Error: operation failed" on failure has unresolved identity.

## Recovery Principles

Recovery is not error messaging. It is the path back to flow.

A recovery path has three components:
1. **What happened** (honest, specific - not vague "something went wrong")
2. **Why it matters** (does the user need to act, or did the system handle it?)
3. **What to do next** (specific next action - not "contact support" as the first option)

The trust test: can a user recover from this failure without leaving the product? If they need to open email or call support to continue, the recovery path failed.

## Anticipation Threshold

Proactive help is powerful when it matches moment and intent. It is noise when it guesses wrong.

Before anticipating, check:
- **Signal strength** - is there enough evidence this user needs this now?
- **Reversibility** - can the user easily dismiss or ignore?
- **Timing** - is this the right moment in the flow, or does it interrupt?
- **Frequency** - does this trigger repeatedly (trains the user to ignore it)?

Examples of strong anticipation:
- Autofilling a field based on previously entered data
- Pre-selecting the filter the user used in their last 5 sessions
- Surfacing a draft the user left 3 days ago when they return to the same page
- Warning about destructive action before confirmation

Examples of anticipation that becomes noise:
- "Did you mean to do that?" on every delete
- Weekly onboarding tips to power users
- Suggestions during focused editing
