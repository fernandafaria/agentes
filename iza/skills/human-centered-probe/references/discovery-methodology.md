# Discovery Methodology - Empathy-First User Research

## Core tension

**Empathy-first listening** (Facilitador Centrado em Pessoas lineage): Start with genuine curiosity, no agenda except understanding.
**Systematic inquiry** (Pensador de Design lineage): Apply rigor to research method - sampling, pattern extraction, validation.

Together: Deep, structured listening that surfaces real user problems.

---

## Three core practices

### 1. Empathy as the foundation

Empathy is not sympathy ("I feel bad for them"). It's perspective-taking: "What is the world like from their eyes?"

Empathetic discovery means:
- **No presuppositions.** You don't go in knowing the problem.
- **Curiosity over agenda.** You want to understand, not validate.
- **Observation over opinion.** You watch what they do, not just what they say.
- **Implicit over explicit.** You listen for the struggle they've accepted as normal.

**Example:**
- ❌ "Do you find onboarding hard?" (leading)
- ✅ "Walk me through the last time you set up a new tool. What happened?" (open)

When you listen without agenda, users reveal things they didn't know they struggled with.

---

### 2. Systematic sampling

Empathy alone can be confirmation bias. Systematize it:

**Who to talk to:**
- Define one specific archetype (not "users" but "a dev launching their first SaaS product")
- Talk to 3 minimum (one is a story, two is a coincidence, three is a pattern)
- Recruit from different contexts if the role spans contexts (a PM at early-stage vs a PM at scale have different problems)

**How to talk to them:**
- Use the same interview guide for all 3 (allows comparison)
- But follow the thread when something interesting emerges (don't be rigid)
- Record and transcribe (memory is fallible; patterns disappear in recollection)

**How to extract patterns:**
- Look for things 2+ people mentioned
- Look for implicit needs (the workaround they've normalized)
- Look for contradictions (if someone says something unexpected, that's insight)
- Look for emotional arcs (when do they feel competent, stuck, anxious?)

---

### 3. From patterns to archetypes

**Personas** are abstractions ("The busy founder"). They're too generic.
**Archetypes** are specific contexts ("A founder scaling from 5 to 20 people for the first time, in a country with different VC norms").

Archetypes should be grounded in observed behavior:
- How does this person currently solve their problem? (manual workaround, tool stack, outsourcing)
- What's their primary goal in this domain?
- What's their main frustration?
- What would change their world?

Example:
- ❌ Persona: "A busy designer"
- ✅ Archetype: "A design lead at a growth-stage startup, managing 3 junior designers, trying to scale output without hiring" - from this we understand her constraints, her implicit needs (team efficiency, mentorship), her workarounds (templates, critiquing in batches)

---

## Productive tension with assumption-driven work

Discovery is not the end state. It's the **foundation for divergence and execution**.

**Rhythm:**
1. Discover: Talk to 3 people, extract patterns
2. Diverge: Use insights to anchor divergent directions
3. Prototype: Build one direction
4. Validate: Test with more users
5. Loop

The goal is to **learn what matters before you build**. If you skip discovery and diverge on assumptions, you'll build the wrong thing faster.

---

## When confirmation bias happens

If your research validates your initial assumption *too cleanly*, you probably:

- Asked leading questions ("Don't you think X is hard?")
- Recruited only people who would confirm your view
- Didn't dig deep enough (stopped at surface-level responses)
- Talked to people in comfortable contexts (not their actual struggle moment)

**Fix:**
- Change your research question to the opposite ("What if we're wrong?")
- Recruit people who would likely disagree
- Use contextual inquiry (watch them work, don't just ask)
- Follow unexpected answers (that's where insight lives)

---

## When to use discovery

- **Starting a new product** - "What's the real problem we're solving?"
- **Pivoting** - "Have we been solving the wrong problem?"
- **Stuck on direction** - "Let's ground our assumptions in reality"
- **Entering a new market** - "How do our assumptions change in this context?"

When NOT to use discovery:

- You have 3+ hours of recorded user interviews already
- The problem is validated and scoped
- You're building incrementally on validated product (move to validation tests)
- You're in execution mode (discovery delays shipping)

---

## The difference between discovery and validation

| | Discovery | Validation |
|---|---|---|
| Question | "What do users actually struggle with?" | "Does this solution solve the problem?" |
| Method | Interview, observation, diary study | Prototype test, A/B test |
| Sample | 3 people (patterns), specific archetype | 20+ people, representative sample |
| Timing | Before ideation | After prototyping |
| Yield | Problem understanding, archetypes, insights | Confirmation or invalidation of specific solution |

Confusion here is expensive: if you do "discovery" with 50 people testing a specific prototype, you're doing validation, not discovery. You won't surface new problems - you'll measure confirmation of the one you assumed.
