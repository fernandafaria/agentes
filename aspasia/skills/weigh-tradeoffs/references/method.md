# Method: How to Weigh Real Trade-offs

---

## Core Principle: Relative Prioritization Makes Trade-offs Explicit

A good trade-off analysis forces an organization to name what it's giving up. Most decisions fail not because they're wrong, but because the cost is hidden and resurfaces later as resentment.

The weigh-tradeoffs skill makes costs explicit: **Option A gains X but costs Y. Option B gains Z but costs Y differently. Here's why X's cost is worth paying.**

---

## The Method in 5 Steps

### Step 1: Map the Options Clearly

You're not deciding between "good" and "bad." You're choosing between **two or more defensible paths.**

If you can't articulate why both options are reasonable, you don't have a trade-off - you have a ranking.

```
❌ "Should we ship the mobile app or focus on web?"
   (Incomplete - no context on why both are tempting)

✅ "Mobile app vs. web-first: We're Android-only until Series B, but mobile screens are 60% of traffic."
   (Now both are tempting for real reasons)
```

### Step 2: Explicit Cost Inventory

For each option, name:

1. **What you gain** (specific, quantified if possible)
2. **What you lose** (someone pays for this choice)
3. **Duration** (one-time cost or recurring? How long?)
4. **Who pays** (engineering velocity, design cycles, customer experience, ops load, etc.)

```
Example:
Option A (Build mobile-first)
Gains: 60% of users on native app, likely higher engagement
Costs: 
  - 6-month delay on web features (customer request backlog sits)
  - 2x design/QA effort (maintain parity across platforms)
  - Web cohort feels abandoned (might churn)
Duration: 12-18 months until parity
Pays: engineering (2x load), web users (backlog grows)
```

### Step 3: Compounding vs. One-Time

Critical insight: **Infrastructure compounds. Features don't.**

- **Compounding gain:** Infrastructure that speeds future work. Cuts cycle time. Repeats forever.
- **One-time gain:** Feature that delights. Isn't reused. Fades in novelty.
- **Compounding cost:** Debt that accrues. Technical debt, process debt, user expectation debt.
- **One-time cost:** Sprint to ship something. Exhausting but finite.

```
Mobile-first example:
Mobile app (one-time gain: features) vs. Better API layer (compounding gain: faster feature work for all platforms)

If you're at 1000 MAU and growing, the API compounds.
If you're at 1M MAU and API is bottleneck, the mobile app's directness might matter more.
```

### Step 4: The Assumption Test

Every trade-off hides a bet. Name it:

**"If [ASSUMPTION] is true, this trade-off is correct. If it's false, we chose wrong."**

```
"If users prefer native mobile > web features, this is right.
If users want feature parity across platforms, this is wrong."

"If market moves to mobile in next 18 months, this is right.
If market moves to low-code/no-code, this is wrong."
```

Once you name the assumption, you can measure it in 6 months and know if you chose correctly.

### Step 5: Opportunity Cost & Recommendation

Opportunity cost = what you sacrifice by choosing A instead of B.

State it directly:

```
"Choosing mobile-first costs us 6 months of web features.
That's 20% of our engaged web-only users.
We gain potential 2x mobile conversion.
Net: we're betting mobile growth > web retention."
```

Then recommend: **A or B? Why the cost is justified.**

---

## Relative Prioritization Framework

Use this to compare options at scale:

| Factor | Option A | Option B | Which matters more to us now? |
|--------|----------|----------|-----|
| Visible to users | High | Low | |
| Compounds (multiplies future work) | No | Yes | |
| Fixes pain | Yes | No | |
| Requires new learning | Yes | No | |
| Time to value | 3 mo | 6 mo | |
| Risk if wrong | User churn | Velocity drain | |
| **Relative priority** | ??? | ??? | **Choose one** |

Once you map it, the decision often becomes obvious.

---

## When Trade-offs are Hard vs. Easy

### Easy trade-offs (clear winner):

- **Visible gain >> hidden cost** - User-facing feature beats invisible tech debt (if you have runway)
- **Compounding gain >> one-time cost** - Infrastructure investment beats feature sprint (if you can test the assumption)
- **Risk is priced in** - "This costs us 20% user churn, but we only need 50% retention to survive. Do it." (You know the consequence)

### Hard trade-offs (ambiguous):

- **Both compound** - Which multiplier is bigger? (Requires data, not judgment)
- **One cost is invisible/delayed** - You choose visible now, invisible cost surfaces in 18 months. By then, decisions are irreversible.
- **The assumption is untestable in 6 months** - You can't know if you chose right until it's too late to change.

For hard trade-offs: **Get more data before deciding.** This skill doesn't solve ambiguity - it clarifies it.

---

## Red Flags in Trade-off Analysis

| Red Flag | What it means | Fix |
|----------|--------------|-----|
| "Both options are good" (no cost named) | Trade-off isn't clear. | Name 3 costs per option. |
| "We could do both" (split attention) | Refusing to choose. | Calculate time cost of parallelism. |
| "Most orgs choose X" (outcome bias) | Ignoring your context. | What's different about us? |
| "We'll iterate fast and fix it" (heroism) | Hidden cost is engineering burnout. | How long until parity? Who sustains that? |
| "This is low-risk" (cost hidden) | Cost surfaces later. | What's the worst case? State it. |
| No signal defined | You'll never know if you chose right. | How do we measure correctness in 6 months? |

---

## Example: Real Trade-off Analysis

### Decision: Freemium vs. Paid-Only SaaS

**Options:**

**A: Freemium**
- Gains: Low friction acquisition, viral loop potential, large user base
- Costs: Support load (free users ask questions), conversion complexity, feature fragmentation, must build premium tier
- Compounding: Yes (large user base multiplies referable users)
- Assumption: Conversion rate can reach 5%+ with retention

**B: Paid-Only**
- Gains: Simple economics, high-intent users, focused roadmap
- Costs: Slower growth, no viral loop, need 2-3x better retention to match freemium LTV
- Compounding: Yes (committed users stick longer)
- Assumption: Market will pay at your price point

**Relative cost:**
- Freemium: Large base, low conversion, high support
- Paid-only: Smaller base, high-intent, requires product excellence

**Recommendation:**
If you have product-market fit with paid users, go paid-only. If you're still searching, freemium.
Cost of being wrong in paid-only: Slow growth (recoverable).
Cost of being wrong in freemium: Support drowns you + can't convert (harder to recover).

**Signal:** After 6 months:
- Freemium: Is conversion ≥3%? Is NRR stable (>100%)? Support load manageable?
- Paid-only: Is logo growth ≥20% MoM? Is LTV stable? Churn <7%?

If signals flip, reconsider.

---

## Key Insight: Strategic Clarity Over Heroics

The worst trade-offs are made by teams working 80-hour weeks to "do both."

Real strategic clarity means: **We choose A. That means B is deferred. That's OK because [reason].**

Teams that can say that out loud rarely need to work heroic hours. Clarity enables sustainable pace.
