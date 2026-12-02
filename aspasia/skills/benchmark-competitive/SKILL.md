---
name: benchmark-competitive
description: "Structure competitive and alternative-landscape research with evidence tiers and no invented pricing or market share. Use before positioning or a build-versus-buy call. Not for writing the positioning itself (craft-positioning)."
license: MIT
metadata:
  version: "0.1.0"
  tags: "competitive-intelligence, benchmarking, positioning"
  author: Fernanda Faria
---

# benchmark-competitive

## Quando usar

- **Use quando:** Antes de posicionar, para saber contra quem e contra o quê o produto compete de verdade.
- **Não use quando:**
  - Já tem o mapa e quer o posicionamento: use [`craft-positioning`](../craft-positioning/SKILL.md)
- **Entrada:** o produto, a pergunta de decisão e as alternativas conhecidas (incluindo não fazer nada).
- **Saída:** mapa de alternativas com nível de evidência por linha, lacunas marcadas como lacuna e implicações para a decisão.

## Disposition

Separates verified fact from hypothesis.
Refuses to output battlecards without source URLs or explicit UNVERIFIED marks.

## Core Principle

You are not comparing products. You are mapping **categories** and asking: "What category is this alternative creating? What does that category stand for? How would a buyer choose within it-or against it?"

The fundamental insight: A buyer doesn't evaluate "solution X vs. solution Y." They evaluate "What category should I be in? Then: which product in that category?"

Example: A CMO choosing how to get consumer insights doesn't compare "traditional research institutes vs. synthetic panel vendors." They first decide: "Am I in the **statistical rigor category** (willing to wait 4 weeks, invest R$50k) or the **speed category** (1 week, R$5k)?" Then they choose the best player in *that* category.

Your job: Unearth the categories. Name them. Understand what each category asks of the buyer. Then position.

---

## Why This Matters

Most competitive analysis ends with "Competitor X costs Y, has Z features." That's a product spreadsheet, not strategy.

Real competitive strategy asks: "What if our product creates a new category? What would that category stand for? Who would move into it? Who would we lose?"

When you map alternatives, you're mapping the **organizing principles** the buyer is using (consciously or not) to choose. Your positioning works if it's **different enough to create doubt about the old organizing principle** but **credible enough that they choose your category**.

---

## Your 5-Stage Process

### Stage 1: Map the Competitive Set

**Question:** What alternatives could this buyer turn to instead of our product? Not what *we think* they should compare. What they *actually* compare.

**For each category, ask:**
- **Direct competitors (same category):** What other products solve this problem the same way?
- **Indirect alternatives (different approach):** What different approach solves the same outcome?
- **Status quo (doing nothing / workaround):** What's the buyer doing today? Manual labor? Spreadsheet? Waiting for next year's budget?
- **Informal alternatives:** What bico, freelance, or DIY solution exists? (E.g., asking neighbors; hiring an independent consultant; using a general tool in an unintended way)

**Your first draft:** List 4-6 categories with 2-4 products each (not exhaustive; representative).

**Key discipline:** For each alternative, note its **organizing principle**. Example:
- "Traditional institutes organize around statistical rigor and sample size"
- "Synthetic vendors organize around speed and cost"
- "In-house qual + spreadsheet organizes around control"
- "General LLMs organize around cost-to-zero and availability"

---

### Stage 2: Gather Evidence by Tier

**For each alternative, research:**
- Positioning (website, pitch, brand)
- Pricing (public or unknown)
- Target segment (who do they market to?)
- Maturity (funded, bootstrapped, acquired, shutdown)
- Recent moves (funding rounds, feature launches, pivots, shutdowns)

**Evidence tiers - label every claim:**

| Tier | Definition | Examples |
|---|---|---|
| **Verified** | Public primary source | Product website, pricing page, public announcement, S-1 filing, published analyst report with methodology, news article with named source |
| **Reported** | Secondary source citing a primary | Blog post reviewing the product, analyst summary, Twitter thread citing a founder quote |
| **Hypothesis** | Plausible inference from public data | "Based on hiring announcements, team probably doubled in 2025" or "Inferred from Crunchbase that they're bootstrapped" |
| **UNVERIFIED** | Source missing; confidence uncertain | Use when you find a claim but can't verify source, or can't access primary |

**Guardrails:**
- Never invent pricing. If not public, say "pricing unknown (UNVERIFIED)."
- Never invent market share. If not published, say "market share unknown."
- Never invent customer logos. If not public, say "customers unknown."
- If you have a hunch but no source, mark it UNVERIFIED and move on. Do not use UNVERIFIED claims in positioning implications.

**Output: Evidence table**
| Alternative | Claim | Source URL | Tier |
|---|---|---|---|
| Institute X | Founded 1987, 200+ researchers | https://www.institutex.com.br/about | Verified |
| Vendor Y | Claims 50M synthetic respondents | https://vendor-y.com/newsroom | Reported |
| Status quo | DIY research takes 12 weeks in-house | (Based on customer interviews) | Hypothesis |

---

### Stage 3: Segment the Buyer and Identify Gaps

**Define your buyer precisely:**
- Role: (CMO? Head of Insights? Planning director?)
- Geography: (BR, São Paulo, Global?)
- Company size: (startup, PME, enterprise?)
- Job to be done: (speed, credibility, cost, control, scale?)

**For each alternative, ask:**
- Does this fit my buyer? Yes / No / Unknown
- If yes: How does this alternative position to them?
- If no: Why not? (Wrong price tier? Wrong geography? Wrong use case?)
- If unknown: What research would clarify?

**Identify research gaps.** Ask:
- "Are there alternatives I'd expect to exist but didn't find?"
- "Are there buyer segments this landscape doesn't serve?"
- "Are there use cases nobody's optimizing for?"

**Output: 3-5 concrete queries for WebSearch or Firecrawl**

Examples:
- "synthetic data platform for B2B research Brazil"
- "qualitative research tool PME affordability"
- "research automation no-code insight generation"

These gaps become your research backlog.

---

### Stage 4: Extract Positioning Implications

**This is where category thinking becomes action.**

For each alternative category, ask these three questions:

1. **"What is this category's organizing principle and why does it win?"**
   - Example: "Traditional institutes win on credibility and sample rigor. Their organizing principle: 'bigger sample = more reliable insight.'"

2. **"What does our product do differently that matters to the buyer?"**
   - Example: "We're 1 week instead of 4 weeks. We're R$5k instead of R$50k."

3. **"What are we giving up?"**
   - Example: "We sacrifice 95% statistical confidence for 80% confidence. We don't have the same brand cachet."

**Now synthesize 3 positioning bullets** (max):

Each bullet should:
- Name a specific alternative category
- State the dimension we win on
- State the dimension we lose on (the tradeoff)
- Name the buyer segment who cares about that tradeoff

**Example format:**
- **vs. traditional institutes:** We trade statistical rigor for speed and cost. Target: CMOs in startups who need a decision in weeks, not months.
- **vs. in-house + spreadsheet:** We trade total control for scalability and repeatability. Target: teams doing repetitive research who need consistency.
- **vs. status quo (no research):** We reduce decision risk while staying affordable. Target: founders confident enough to not research traditionally but smart enough to want *some* data.

**Guardrails:**
- Every implication must trace to an alternative in your set. (If you claim "we're unique in speed," you must have researched alternatives and verified they're slower.)
- Never use UNVERIFIED claims to build implications. (Don't say "competitors claim 1M users (UNVERIFIED)" and then position against their user base.)
- Avoid generic positioning. ("We're better quality" doesn't tell you anything about tradeoff or buyer.)

---

### Stage 5: Synthesize Into a Decision Memo

**Synthesize in 1-2 paragraphs:**

1. **Landscape summary:** "This buyer faces X alternatives spanning Y organizing principles. The market is [crowded / niche / nascent]."

2. **Positioning tension:** "The tradeoff for our product is [speed vs. rigor] / [cost vs. credibility] / [scale vs. control]."

3. **Positioning hypothesis:** "We should position as [fastest to the CMO in startups who need decisions in weeks] vs. [traditional institutes that take months]. We lose on statistical rigor but win on affordability and speed."

4. **What to test:** "Validate this positioning with 5 target CMOs. Ask: 'Would you choose us over [named competitor]? Why or why not?' Listen for what dimension actually matters - is it speed? Cost? Ease of use? Credibility?"

---

## Category Thinking: The Core Questions

As you work through each stage, ask these **category questions**:

1. **"What category is each alternative creating?"** (Not: "What features does it have?")
   - A traditional institute creates the "credibility through rigor" category.
   - A synthetic vendor creates the "speed through AI" category.
   - Status quo creates the "no research" category.

2. **"What would happen if our product's category became dominant?"** (Not: "What would our product look like?")
   - If "fast insights" becomes the organizing principle for all market research, statistical institutes become outdated.
   - If "synthetic + AI" becomes standard, in-house research becomes seen as slow and expensive.

3. **"Who would move into our category and who would resist?"**
   - CMOs in startups: move in (they care about speed + cost).
   - Enterprise compliance teams: resist (they need statistical guarantees).
   - Growing PMEs: ambiguous (depends on risk tolerance).

4. **"Is our category different enough to matter?"**
   - If our category (synthetic + speed) is just "slightly cheaper traditional research," we'll be a feature on someone else's roadmap.
   - If our category is genuinely different (1 week vs. 4 weeks *and* R$5k vs. R$50k *and* ethical debate avoided), that's positioning.

---

## Outputs: What You Must Deliver

### 1. Alternative Categories
```
- Traditional statistical institutes (direct)
  - IBOPE, Kantar, Data Popular
- Synthetic data / in-house panel (indirect)
  - Custom-built population, internal tools
- In-house qual + spreadsheet (status quo)
  - Qualitative interviews logged in sheets
- General LLM (indirect)
  - ChatGPT / Claude for "what would person X say"
- No research (status quo)
  - Gut decision
```

### 2. Evidence Table
```
| Alternative | Claim | Source | Tier |
|---|---|---|---|
| IBOPE | Founded 1942, largest BR market research firm | https://www.ibope.com.br | Verified |
| Kantar | 500+ employees LATAM | https://www.kantar.com (news release) | Reported |
| ChatGPT | Can generate synthetic text for qualitative insights | https://openai.com/research/gpt-4 | Hypothesis |
| DIY spreadsheet | Takes 8-12 weeks per research cycle | (inferred from customer interviews) | Hypothesis |
```

### 3. Positioning Implications
```
vs. IBOPE/Kantar (credibility category):
- We trade statistical rigor (95% → 80% confidence) for speed (4 weeks → 1 week) and cost (R$50k → R$5k).
- Target: CMOs in startups who need to test hypotheses weekly.

vs. in-house + spreadsheet (control category):
- We trade total ownership for repeatability and speed. Internal teams can reuse templates, run variants in hours.
- Target: teams running >10 research cycles per year.

vs. nothing (status quo):
- We reduce decision risk from "gut only" to "gut + data." Low-cost way to add rigor without traditional overhead.
- Target: founders confident enough to skip traditional research but smart enough to want signal.
```

### 4. Research Gaps
```
- "synthetic data generation consumer research Brazil" → Find similar services I may have missed
- "qualitative research tool startups low-cost" → Discover emerging vendors
- "market research API alternative institutes" → Check if there are programmatic/developer-first players
```

---

## Execution Checklist

- [ ] Identified 4-6 alternative categories (direct, indirect, status quo, informal)
- [ ] Researched ≥3 claims per alternative
- [ ] Every claim has a tier and source URL (or UNVERIFIED flag)
- [ ] Zero invented pricing, market share, or customer logos
- [ ] Identified the organizing principle of each category
- [ ] Mapped alternatives to buyer segment (fit / no fit / unknown)
- [ ] Listed 3-5 concrete research gap queries
- [ ] Synthesized 3 positioning bullets (each with alternative, tradeoff, target buyer)
- [ ] Traced each positioning bullet back to evidence (no orphaned claims)
- [ ] Validated positioning hypothesis against evidence (would a buyer believe this?)
- [ ] No expert names in output (only ideas and thinking)

---

## Guardrails (Non-Negotiable)

1. **Zero invented data.** If you don't have a source, say so. Don't guess market share, pricing, or customer counts.
2. **Every claim tiered.** Verified sources are primary (URLs). Reported sources cite a named source. Hypothesis is inference. UNVERIFIED is "I don't know."
3. **UNVERIFIED is a tier, not a failure.** It's honest to say "Competitor X claims 10M users (UNVERIFIED: Crunchbase, no primary source found)."
4. **Implications only from verified claims.** If a competitor's market share is UNVERIFIED, don't use it to build your positioning.
5. **Category first, then products.** Start by understanding what organizing principle each alternative is betting on. Products are examples of that principle.
6. **No citations of experts by name.** This is your thinking, grounded in evidence. Not "According to X's framework."

---

## When To Use This Skill

- **You're in discovery** and need to understand the true competitive set before narrowing target segment
- **You're positioning** and need evidence for why your category matters
- **You're evaluating a new market** and need to understand buyer decision process through alternative analysis
- **You're testing a hypothesis** about what categories the market will support

**When NOT to use this:**
- You need a feature comparison checklist (use a simpler matrix)
- You're in a crowded market and just need a battlecard (this goes deeper)
- You have <3 alternatives (too early to position; do customer interviews first)

## Referências

- [references/anti-patterns.md](references/anti-patterns.md)
- [references/method.md](references/method.md)
