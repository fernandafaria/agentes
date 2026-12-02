# Anti-patterns: When Assumption Mapping Breaks Down

## What this skill REFUSES to do

### ❌ Accept certainty about uncertain things

**Anti-pattern:** "We know SMBs will adopt this because the market is $10B"

**Why wrong:** Market size ≠ adoption probability. You're confusing TAM with willingness.

**What we do instead:** "SMBs *might* adopt this. Market is $10B. Our thesis is that 5% of that (20-person SMBs spending $100/month) gives us $10M ARR at scale. That's a bet, not a fact. How do we test it?"

---

### ❌ Treat MVP as testing strategy

**Anti-pattern:** "We'll build MVP and see if users want it"

**Why wrong:** MVP is a delivery vehicle, not a test. You'll build the entire feature, then discover users don't want it, then sunk cost kicks in.

**What we do instead:** "Test desirability first (interviews, landing page). If desirability clears (70%+ of ICP says 'yes'), then build minimum viable feature to test viability (can we actually deliver at unit cost X). Then distribute."

---

### ❌ Assume "no competitors" means opportunity

**Anti-pattern:** "No one is doing this, so huge opportunity"

**Why wrong:** No competitors might mean market doesn't exist. Or incumbents are already solving it. Or it's genuinely hard to reach customers.

**What we do instead:** "No direct competitors we can find. Why? (a) We didn't search hard enough, (b) problem doesn't exist yet, (c) distribution is so expensive no one bothers. Which is it?"

---

### ❌ Confuse "team believes in it" with "assumption is valid"

**Anti-pattern:** "Everyone on the team is excited about this feature"

**Why wrong:** Team alignment ≠ customer signal. You can have a team of true believers building something nobody wants.

**What we do instead:** "Team is excited. Good signal for execution quality. But excitement doesn't validate desirability. Did we test whether customers are excited?"

---

### ❌ Skip walk triggers (pre-mortem theater)

**Anti-pattern:** "We'll do a pre-mortem to think about failure modes"

**Why wrong:** If you don't pre-commit to a walk trigger, pre-mortem becomes narrative building in retrospect ("we knew about this risk").

**What we do instead:** "Pre-mortem identifies 5 failure modes. We name which ones kill the bet (A, C, E) vs. which ones are setbacks (B, D). We pre-commit: If A or C happen, we walk immediately. For E, we set a threshold (e.g., 'if unit cost exceeds $X')"

---

### ❌ Do post-hoc assumption discovery

**Anti-pattern:** "After launch, we'll figure out what we learned"

**Why wrong:** You'll rationalize outcomes, not learn. Good outcome gets attributed to brilliance, bad outcome to market timing. No learning.

**What we do instead:** "Before build, map assumptions. Track them in a table. After each test, update confidence levels. 'We thought X was 60%, discovered it's 40%.' That's learning."

---

### ❌ Treat all assumptions as equal

**Anti-pattern:** "We have 15 assumptions we need to test"

**Why wrong:** You can't test 15 things. You'll test none of them.

**What we do instead:** "We have 15 assumptions. 3 are riskiest (kill the bet if wrong). We test those first. The others are secondary (nice to know)."

---

### ❌ Ignore sunk cost reasoning

**Anti-pattern:** "We've spent $300k on this feature, so we should launch it even though desirability is weak"

**Why wrong:** Sunk cost is gone. The decision is: "Does this feature have positive expected value going forward?" If no, launch is error.

**What we do instead:** "Sunk cost is sunk. Ask only: If we had never started, would we choose to start now given what we know? If no, kill it."

---

## Red flags in assumption mapping

| Red flag | What it usually means |
|---|---|
| "We're 95% confident" on something you haven't tested | You're not mapping assumptions, you're rationalizing |
| "The test is to build the MVP" | You're not testing, you're stalling |
| "All our customers say they want it" | You talked to customers who are NOT the ICP |
| "Competitors don't exist" | You didn't search |
| "No walk trigger, we'll see how it goes" | You're going to sunk-cost this |
| More than 5 riskiest assumptions | You don't know which assumption is riskiest |
| "Let's validate in market" without naming what success looks like | You'll find signal anywhere you look |

---

## When to NOT use this skill

### ❌ Early creative exploration
Don't map assumptions during ideation. At that stage, uncertainty is intentional.

**Use assumption-mapping when:** You've decided "we're going to build this specific thing and want to know if we should."

### ❌ Dependency decisions (when you have no agency)
"Should we use React or Vue?" - you're not mapping assumptions, you're choosing architecture. Use a different skill.

**Use assumption-mapping when:** "Should we enter this market?" / "Should we build a mobile app?" / "Should we hire a dedicated sales team?"

### ❌ Complex multi-variable decisions without a clear primary bet
"Should we reorg the team?" has 20 interconnected assumptions. Assumption-mapping helps, but it's not the only framework.

**Use assumption-mapping when:** There's a clear primary proposal and you can name 4-6 core assumptions.

---
