# Method - benchmark-competitive

## 5-Stage Competitive Intelligence Process

This skill applies a structured methodology to research alternatives and competitive landscapes, grounding analysis in evidence and avoiding invented market data.

---

## Stage 1 - Map the Competitive Set

**Goal:** Identify all meaningful alternatives (direct, indirect, status quo, informal).

**Process:**

1. From the product context, identify **categories of alternatives**:
   - Direct competitors (named products solving same problem)
   - Indirect competitors (different approach to same outcome)
   - Status quo alternatives (doing nothing, manual workaround)
   - Informal alternatives (bico, freelance, DIY)

2. For each category, list **2-4 examples** (not exhaustive; representative).

3. **Breadth rule:** Include at least one of each type (direct, indirect, status quo, informal) unless context makes it implausible.

**Output:** Alternative set of 4-6 categories with 2-4 products per category.

---

## Stage 2 - Gather Evidence by Tier

**Goal:** Research each alternative and classify claims by evidence strength.

**Evidence tiers:**

- **Verified**: Product webpage, pricing page, public announcement, news article with named source, S-1 filing, analyst report with methodology.
- **Reported**: Secondary source (blog post, review site, Twitter, Gartner MQ) citing a named source.
- **Hypothesis**: Plausible inference from public data ("based on web traffic trends", "inferred from customer interviews", "educated guess").
- **UNVERIFIED**: Used when source is missing and tier is uncertain.

**Research strategy:**

1. For each alternative, search for: pricing, positioning, target segment, maturity (funded/bootstrapped/acquired), and any recent moves (funding, feature launches, shutdowns).
2. Build an **evidence table**: claim | source URL | tier.
3. **Never invent**: If you don't have a source, mark UNVERIFIED or omit the claim.
4. **Preference for primary sources**: Public website > news > analyst > Twitter > rumor.

**Output:** Evidence table with ≥3 claims per alternative, each tiered and sourced.

---

## Stage 3 - Segment the Buyer and Identify Gaps

**Goal:** Understand which segments each alternative serves and what research is still needed.

**Process:**

1. From context, identify **buyer segment**: role (CMO, Head of Insights), geography (BR, Global), company size (startup, PME, enterprise), intent (cost, quality, speed).

2. For each alternative, ask: "Does this solution fit this buyer segment?"
   - Yes → note positioning and evidence of traction in that segment.
   - No → note why it doesn't fit.
   - Unknown → mark as **research gap**.

3. Identify **thematic gaps**: Are there alternatives you'd expect to exist but didn't find? (e.g., "no B2B-only player in survey tools for PMEs in BR").

**Output:** Segment-alternative matrix and list of 3-5 WebSearch / Firecrawl queries to fill gaps.

---

## Stage 4 - Extract Positioning Implications

**Goal:** Translate competitive evidence into specific product/GTM recommendations.

**Process:**

1. For each alternative category, ask: "What is this alternative's positioning and why does it win or lose?"
   - Example: "Traditional institutes (IBOPE, Kantar) position on reliability and sample size. They lose on speed and cost."

2. Ask: "What does our product do **differently** that matters to the buyer segment?"
   - Example: "We're fast (1 week vs 4 weeks) and cost-effective (R$5k vs R$50k), but we sacrifice statistical power."

3. Synthesize into **3 positioning bullets** that the `craft-positioning` skill can use:
   - vs. traditional institutes: speed + cost
   - vs. in-house qual: scalability + repeatability
   - vs. status quo (no research): risk reduction + confidence

**Output:** 3 bullets, each comparing against a specific category and naming the tradeoff Aspasia's product makes.

---

## Stage 5 - Synthesize Into Actionable Findings

**Goal:** Translate evidence into a decision memo for positioning and GTM strategy.

**Process:**

1. **Summarize the landscape**: "This buyer faces X alternatives spanning Y dimensions. Market is [crowded / niche / nascent]."

2. **Name the positioning tension**: "The tradeoff for this product is [speed vs accuracy] / [cost vs credibility] / [breadth vs depth]."

3. **Recommend positioning vector**: "Position as [fastest] to [CMOs in startups] who need [decisions in weeks, not months]" vs. "Position as [most credible] to [enterprises] who need [statistical rigor]."

4. **Flag what to test**: "Test if buyers care more about [X] or [Y]. Run customer interview with 5 target buyers asking: 'Would you choose us over [named competitor]? Why?'"

**Output:** 1-2 paragraph synthesis + list of positioning hypotheses to validate.

---

## Rules of Evidence

1. **Zero invented data**: No pricing if not public. No market share if not published. No feature details if not in product docs.
2. **UNVERIFIED is a valid tier**: Better to say "UNVERIFIED: competitor claims 10M users" than to omit or invent.
3. **Recency matters**: If a competitor pivoted, shut down, or was acquired in the last 12 months, note the date.
4. **No battlecards without sources**: Every competitive claim must have a source URL or explicit UNVERIFIED mark.
5. **Segment first, then benchmark**: Never average across segments. A product may dominate in one segment and fail in another.

---

## Common Failure Modes

- **Trap 1:** Researching only direct competitors, missing status quo and informal alternatives.
- **Trap 2:** Assembling evidence without tiers - mixing verified facts with rumors as if they're equal.
- **Trap 3:** Inventing market share or pricing because the real number is "obvious" - it's not.
- **Trap 4:** Generic implications ("we differentiate on quality") that don't connect to specific alternatives.
- **Trap 5:** Skipping the gaps - leaving research holes that undermine positioning later.

---

## How Downstream Skills Use This Output

- **craft-positioning** uses the evidence table and implications to anchor positioning in real competitive facts.
- **judge-existence** uses the alternative set to test: "Is the differentiation real?" (would a buyer genuinely choose our product over these alternatives?)
- **narrative-strategy** uses the positioning vector to structure the founding story.
