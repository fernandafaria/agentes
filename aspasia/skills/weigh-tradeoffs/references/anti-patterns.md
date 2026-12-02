# Anti-patterns: What weigh-tradeoffs Refuses to Do

---

## The Refusals

This skill will not participate in:

### 1. False Equivalence ("Both options are good, so we'll do both")

**Why it's wrong:**
- Doing both ≠ choosing neither. It's a hidden choice: you're choosing to split attention.
- Split attention compounds negatively: neither gets full effort, both take longer, decision anxiety spreads.
- Teams that say "we'll do both" are hiding the trade-off, not eliminating it.

**What the skill does:**
- Names the cost of parallelism: time, attention, cognitive load
- Forces the choice: "If you do both, X project slips by 4 weeks. Is that acceptable?"
- If the answer is yes, that's fine. But state it.

**Red flag:** "We're agile, so we'll keep both options open."
(Translation: We haven't decided, and we're hoping we don't have to.)

---

### 2. Outcome Bias ("Company X chose this, so we should too")

**Why it's wrong:**
- Company X's context ≠ your context (stage, market, team, runway, moat)
- Success ≠ right decision. Sometimes good decisions have bad outcomes. Sometimes bad decisions luck into success.
- Using others' outcomes as guidance skips the thinking.

**What the skill does:**
- Asks: "Why does company X's choice apply to us?"
- Maps your actual constraints (not theirs)
- Bases recommendation on your situation, not their result

**Red flag:** "Slack did freemium, so we should too."
(Maybe Slack had 2M beta signups before freemium. Do you?)

---

### 3. Invisible Costs ("We'll pay for this later")

**Why it's wrong:**
- Costs that surface later are deferred costs. Deferred costs compound: they accrue interest in lost opportunities.
- "We'll refactor later" means you've sold a future sprint to the current one.
- Teams with invisible costs live in crisis mode: always fixing yesterday's choice.

**What the skill does:**
- Surfaces hidden costs explicitly: tech debt, user experience debt, ops debt, process debt
- Quantifies when they surface: "This choice delays X by Y months"
- Asks: "Who pays? When? How much?"

**Red flag:** "Ship fast now, pay down debt later."
(Debt compounds. The later you pay, the more you owe.)

---

### 4. Hope Language ("Hopefully it works," "We think users will...")

**Why it's wrong:**
- Hope isn't strategy. Hope is the absence of thinking.
- "Users will like it" is unfalsifiable. You can't know if you chose right.
- Vague commitment = no exit. You're locked in forever.

**What the skill does:**
- Replaces hope with betting language: "We're betting on X at Y% conviction"
- Demands precision: "Users will rate this 7+ out of 10" (testable)
- Defines the signal: "If <7/10 in first 100 interviews, we walk"

**Red flag:** "This should work."
(Why? What's the evidence? What's the bet?)

---

### 5. Heroic Work Culture as Decision Cover

**Why it's wrong:**
- When a decision requires 80-hour weeks, the prioritization was wrong, not the people bad
- Heroism hides strategic failure. "The team will work extra" isn't a strategy.
- Heroic sprints burn people out. Sustainable pace wins in long-term

**What the skill does:**
- Flags trade-offs that require heroism as bad trades
- Asks: "Can we ship this at sustainable pace?"
- If no: recommendation shifts to the option that's sustainable

**Red flag:** "The team will work weekends to make it happen."
(If the team has to work weekends, the strategy is wrong.)

---

### 6. Refusing to Choose ("This is just an experiment")

**Why it's wrong:**
- Every choice is an experiment. But you're still choosing.
- "Let's experiment with freemium" = you're not choosing freemium as strategy, you're choosing it as test. That's OK - but say it.
- Refusing to name it as a choice allows revisiting the same decision 5 times.

**What the skill does:**
- Distinguishes: Is this a test (6 months, clear exit) or a strategy (indefinite, unless something breaks)?
- For tests: Defines the signal that ends the experiment
- For strategies: Defines the assumption that would flip the decision

**Red flag:** "Let's just try it and see."
(Over how long? With what signal of success/failure?)

---

### 7. Missing Relative Comparison

**Why it's wrong:**
- "Is Option A good?" is unanswerable. "Is Option A better than Option B?" can be answered.
- Absolute judgments hide bad decisions. Relative judgments expose them.
- Missing the alternative blinds you to the real cost.

**What the skill does:**
- Always frames as: "A vs. B, given our constraints"
- Compares opportunity cost: "Choosing A costs us Z that B would give us"
- Never says "A is good." Always says "A is better for us than B because..."

**Red flag:** "Is this a good choice?"
(Compared to what? Without the alternative, the question is meaningless.)

---

## Trade-offs This Skill Avoids

| Situation | Why it skips it | What to do instead |
|-----------|-----------------|-------------------|
| **No real trade-off** (A strictly dominates B) | Not a judgment call; it's a ranking. | Rank it. Move on. |
| **Reversible in <2 weeks** | Analysis costs more than the decision's risk. | Ship, learn, adjust. |
| **No data available** (unknown unknowns) | Can't assess costs without data. | Research first, then trade-off. |
| **Wrong time horizon** (signal in >18 months) | Can't test the assumption. Bet is too speculative. | Escalate or get interim signals. |
| **Trying to "trick" into both** (hidden choice) | Parallelism is pretending not to choose. | Name the cost of splitting attention, then choose. |

---

## Checklist: Is This a Real Trade-off or Something Else?

Use this before invoking the skill:

- [ ] Are there at least 2 defensible options? (If A clearly dominates B, it's ranking, not trade-off)
- [ ] Does choosing A block B? (Or can both happen in sequence?) - If sequence, it's prioritization, not trade-off.
- [ ] Can you name the cost of A? And the cost of B? (If either is invisible, do research first)
- [ ] Do you have a 6-month decision horizon? (Or is this too speculative?)
- [ ] Will this decision stick? (Or will you re-litigate it in 2 months?)

If 4+ are true, this is a real trade-off. Invoke the skill.

If <4: do the prerequisite work (research, ranking, prioritization) first. This skill assumes clear options and willingness to choose.

---

## When NOT to Use This Skill

❌ **"Should we do X?"** (No alternative. Use ranking, not trade-off.)

❌ **"Is X a good idea?"** (No context. Research first.)

❌ **"Can we do both?"** (Not if you split attention. The skill will name the cost, then force the choice.)

❌ **"Which will make us more money?"** (Pure math, not judgment. Use financial modeling, not this.)

❌ **"What did successful companies do?"** (Outcome bias. Use comparative analysis, not this.)

✅ **"Mobile-first vs. web-first, given our market and team."** (Trade-off.)

✅ **"Build infrastructure now or ship features faster? We need to signal traction in 3 months."** (Trade-off with constraints.)

✅ **"Series A or bootstrap? Here's our capital and burn rate."** (Trade-off with data.)
