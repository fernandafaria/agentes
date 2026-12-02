# Prototyping Methodology - Learning Through Making

## Core tension

**Fidelity fetishism** (perfect before testing): waste time polishing unknowns.
**Reckless exploration** (build anything fast): waste time learning nothing.

Together: build fast enough to test, rough enough to iterate, specific enough to learn something new.

---

## Three core practices

### 1. Hypothesis over exploration

Prototyping is NOT exploration. Exploration is divergence - generate many directions.

Prototyping is **learning**: narrow to one direction, test one specific assumption, iterate.

Hypothesis: "If we show example-driven onboarding, 80% of users will find the dashboard navigation without help."

Not: "Let's prototype the onboarding experience."

---

### 2. Constraint as design tool

Real prototypes have constraints:
- Budget: $0, 1 person, 3 days
- Tools: No fancy software, use what exists
- Data: Fake/hardcoded is fine if it tests behavior
- Quality: Rough is good; rough teaches faster than polished

Constraints force prioritization. With infinite time/money, you can test anything. With 3 days and 1 person, you learn what matters most.

---

### 3. Learning > validation

Prototypes are not demos. They're not near-ready code. They're research.

Goal: "What are we wrong about? What didn't we think of? What constraint does this surface?"

Not: "Does this work?" (it probably won't at 3 days)
But: "What do we learn by trying?"

---

## Productive tension with divergence/convergence

**Divergence → Prototyping → Convergence loop:**

1. Divergence: Generate 3–5 directions (no commitment)
2. Prototype: Test each direction's riskiest assumption (cheap learning)
3. Convergence: Pick direction based on learning; go deeper or reject

Prototyping is the bridge. Without it, divergence is infinite speculation. Convergence without prototyping is guesswork.

---

## When prototyping reveals hidden constraints

Most valuable prototypes surface things research can't:

- **Interaction friction** - "It looks easy in Figma, but users keep clicking the wrong thing"
- **Data latency** - "The API is too slow; mental model breaks"
- **Workflow impossibility** - "Users expect to edit inline; architecture doesn't support it"
- **Unmet mental model** - "Users think 'save' exists; it doesn't"

Building = thinking with your hands. Hands surface constraints that eyes miss.

---

## When prototyping fails

❌ **Prototype took 2 months** - you're building, not learning
❌ **All feedback was positive** - you probably didn't show users something rough enough to critique
❌ **No clear hypothesis** - you were just exploring; that's divergence
❌ **Can't articulate what's next** - prototyping didn't change direction
❌ **Tried to test 5 things at once** - you have 5 hypotheses, not 1 prototype

---

## Prototyping vs. other methods

| | Prototype | MVP | Production |
|---|----------|-----|-----------|
| Goal | Learn one thing | Validate demand | Serve users |
| Time | 3–5 days | 4–8 weeks | Ongoing |
| Fidelity | Rough | Functional | Polished |
| Data | Fake/hardcoded | Real or close | Real |
| Users | 3–5 in lab | 50+ in wild | Millions |
| Question | "Is this assumption right?" | "Do users want this?" | "Does it work at scale?" |

Confusion here is expensive: prototyping as if it were MVP (too polished, too long) wastes time. MVP as if it were prototype (too rough, too risky) ships half-broken.

---

## Speed as a feature

Constraint breeds creativity. A 3-day prototype forces:
- Pick one core assumption (not five)
- Use existing tools (not custom infrastructure)
- Fake the data (don't build backend)
- Rough the visuals (don't polish)
- Watch 3 users (don't survey 100)

Each constraint amplifies what you learn. "Why did this work with 3 days and rough design?" teaches more than "what would users want if we had infinite resources?"

---

## How this feeds the loop

Prototype-to-learn is the **validation engine** between divergence and craft:

1. `human-centered-probe` surfaces the real problem
2. `diverge-options` generates 3–5 directions
3. **`prototype-to-learn`** tests the riskiest assumption per direction (cheap)
4. Convergence: the taste-filter (`taste-judge`, `protect-restraint`) cuts directions
5. `craft-integrated-product` / `craft-component` build the survivor

Without this step, the taste-filter operates on speculation. Prototyping gives the
filter real evidence: "this direction failed when 3 users tried it" beats "this
direction feels wrong."
