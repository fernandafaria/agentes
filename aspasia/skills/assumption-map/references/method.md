# Method: Assumption Mapping for Decision Clarity

## Core Principle

Every decision under uncertainty can be decomposed into **assumptions + confidence levels + tests**.

The goal is not to eliminate uncertainty, but to be **strategic** about which uncertainties matter most and which you can afford to test cheaply before committing resources.

## Three Categories of Assumptions

### 1. Desirability
**"Do users/buyers actually want this?"**

- Does the target customer segment view this as solving a real problem?
- Is the problem painful enough to pay for?
- Is this framed as solving the problem *they* care about, or the one *we* think they should care about?

**Red flag:** "We're 95% confident users want this" based on 5 user interviews. That's betting, not knowing.

**Test cheaply:** 10 customer interviews (ICP only, not convenience samples). Score: "Would you pay for this?" / "How much?" / "When?"

### 2. Viability
**"Can we actually build and sustain this?"**

- Technical: Can our stack/team/time frame deliver it?
- Operational: Can we support, iterate, monetize?
- Unit economics: Does it make financial sense at scale?

**Red flag:** "We can definitely build this" without talking to engineering. "Margins are fine" without modeling at scale.

**Test cheaply:** Quick architecture review (2 eng hours). Back-of-envelope unit economics. "What breaks at 10x our target volume?"

### 3. Feasibility
**"Can we reach customers with it?"**

- Distribution: How do they find out about this?
- Market timing: Is this a trend or a flash?
- Competitive: If this works, who copies it and how fast?

**Red flag:** "Users will find this" without a distribution plan. "No competitors" when really "we didn't look."

**Test cheaply:** Google Trends for the keyword (6 month trend). Competitive landscape scan (2 hours on Crunchbase/SparkToro). Talk to 3 customers about discovery behavior.

## Confidence Levels (0-100%)

Not "high/medium/low" - assign a number. Precision reveals thinking.

| Range | Meaning | Example |
|-------|---------|---------|
| 80-100% | Verified by market fact or user behavior | "50% of ICP said they'd pay for this" |
| 60-79% | Educated guess, backed by some evidence | "3 customers mentioned this problem unprompted" |
| 40-59% | Hypothesis, plausible but untested | "Industry report says SMBs care about compliance" |
| 20-39% | Bet with conviction | "Bet this is a trend based on VC interest" |
| 0-19% | Pure speculation | "Maybe it's a big market" |

**Discipline:** If you're below 50% on a core assumption, you need a test before committing resources.

## Riskiest-First Prioritization

**Method:** Ask "If this assumption is wrong, does the entire bet collapse?"

- **Assumption A (desirability):** "Buyers want less compliance complexity"
  - If wrong: Could pivot to "lower cost" positioning
  - **Not riskiest** (recoverable)

- **Assumption B (desirability):** "Buyers will switch from incumbents"
  - If wrong: Entire market is captive, no TAM
  - **RISKIEST** (breaks everything)

- **Assumption C (viability):** "We can build compliance logic in 4 months"
  - If wrong: Feature ships later, but still ships
  - **Not riskiest** (schedule slip, not business collapse)

**Single riskiest assumption:** Name ONE. If you name three, you're being imprecise.

## Expected Value Calculation

**Rough math for decision clarity:**

```
EV = (Probability Success × Upside) + (Probability Fail × Downside)
```

**Example:**
- Proposal: Build B2B compliance tool
- Upside if it works: $2M/year revenue
- Downside if it fails: -$300k sunk cost
- Confidence (based on assumption mapping): 50%
- EV = (0.5 × $2M) + (0.5 × -$0.3M) = $1M - $0.15M = $0.85M

**Use this to:** Decide bet size. If EV is positive but low, test cheap first. If EV is negative, don't bet.

## Walk Triggers (Pre-Decision)

**Before you build, agree: What would make us kill this?**

- "If 7 out of 10 target customers say 'not interested', we walk"
- "If technical spike shows feature would take 8 months, we pivot"
- "If pricing research shows we'd need to charge $50/user and customer survey says max willingness is $20, we kill it"

**Why?** Prevents sunk cost reasoning. You've pre-committed to exit.

## Anti-patterns This Method Fights

| Anti-pattern | What we do instead |
|---|---|
| "Users definitely want this" (no confidence %) | "We're 65% confident based on 8 interviews with ICP" |
| "Build MVP and learn" (activity, not strategy) | "Test desirability with interviews, then spec feature on win" |
| "We think X will work" (hope language) | "We're betting on X with Y% conviction; here's how we'll know if we're wrong" |
| "Lots of potential" (vague upside) | "$5M TAM if adoption is 20%; $500k if adoption is 2%" |
| "Keep going" (sunk cost) | "We agreed to walk if this metric fell below 30%. It's 28%. We walk." |
