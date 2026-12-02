# Anti-Patterns - benchmark-competitive

## 10 Failure Modes in Competitive Analysis (and How to Avoid Them)

---

## 1. Researching Only Direct Competitors

**The trap:** List 4 SaaS tools that "do the same thing" and call it done. Miss status quo, informal, indirect.

**Why it fails:** Buyers don't compare SaaS products in isolation. They compare against: doing nothing, hiring a person, using freelancers, piecing together 3 tools, building in-house. Miss those → miss the real competitive set.

**Example (golden-dataset case 2):** Fresh delivery app. If you only compare iFood marketplace vs. Rappi, you miss:
- **Indirect:** Visiting the farmer's market in person
- **Status quo:** Buying at the supermarket the day before + planning meals
- **Informal:** Asking a friend with a car to buy from the wholesaler

Positioning against a farmer's market is totally different from positioning against Rappi.

**Fix:** Before writing the alternative set, ask: "How does my target buyer currently solve this problem?" That's your status quo baseline. Then add 1-2 in each category (direct, indirect, status quo, informal).

---

## 2. Mixing Evidence Tiers Without Declaring Them

**The trap:** Write "Competitor X has 50M users and costs $100/month" without noting whether that's public pricing (Verified), a press release (Reported), or an educated guess (Hypothesis).

**Why it fails:** Reader can't assess confidence. "50M users" sounds like fact but might be 18-month-old growth projection. Later, when positioning, you anchor to numbers you don't actually believe.

**Example (inverted):** "Zenklub has 500k therapists on platform" (true if from press release, UNVERIFIED if from Crunchbase estimate).

**Fix:** Every claim gets a tier in parentheses or table row:
- "Zenklub has 500k active therapists (Reported: Tech in Asia, 2024)" ✅
- "Competing directly on price means 40% margin erosion (Hypothesis: based on B2C SaaS benchmarks)" ✅
- "Vittude prices at R$100/session (Verified: pricing page, visited 2026-06-01)" ✅

Never omit the source or confidence level.

---

## 3. Inventing Market Size or Pricing When It's Not Public

**The trap:** "There are ~2M MEIs in Brazil who need this" (you guessed from IBGE headcount) and "they'll pay R$100/month average" (plausible but never validated).

**Why it fails:** Numbers sound concrete. Investors, PMs, later versions of yourself treat them as fact. Then you build GTM around invented TAM and crash into reality.

**Example (golden-dataset case 4):** MEI digital bank. If you invent "15M MEIs × R$50/month average = R$7.5B TAM", you've just hallucinated revenue potential. Better: "IBGE: 15M MEIs (Verified). Cora: 300k users (Reported: TechCrunch). Estimated penetration: 2% (Hypothesis). TAM unknowable until we run customer interviews."

**Fix:** Separate "what's public" from "what we're inferring":
- **Public facts:** "15M MEIs exist in Brazil (Verified: IBGE 2023)"
- **Inference:** "If 5% convert to digital banking (Hypothesis) and 50% adopt our product (guess), addressable is ~375k" ✅
- **Unknown:** "Average LTV, churn, or willingness to pay (Research gap: run 10 user interviews in Q3)"

Never bundle guesses into market share numbers.

---

## 4. Extracting Weak Positioning Implications

**The trap:** "Traditional institutes (IBOPE, Kantar) position on reliability. We'll be faster and cheaper." → Generic. Doesn't anchor to research.

**Why it fails:** Every startup says "faster cheaper better." Positioning only lands if you name **what we're giving up** to be faster/cheaper, and **why that trade-off matters to our buyer.**

**Example (golden-dataset case 1):** Executive AI counsel vs. traditional consultancy.
- ❌ "We're AI-native, so we're faster."
- ✅ "Traditional institutes spend 4 weeks sampling and analysis. We deliver in 1 week via synthetic population. Trade-off: we sacrifice statistical rigor for speed. Buyer: CMOs in startups who need decision in weeks, not months, and can live with 80% confidence vs. 95%."

The second one gives KIRA and downstream skills something real to build on.

**Fix:** For each alternative category, answer:
1. "What is this alternative's positioning and why does it win?" (e.g., "institutes win on credibility")
2. "What do we do **differently**?" (e.g., "we're 1 week vs. 4 weeks")
3. "What's the trade-off we're making?" (e.g., "speed vs. rigor")
4. "Who cares about that trade-off?" (e.g., "startups on tight timelines")

Output: 3 bullets, each naming the alternative category, the dimension we win on, the dimension we lose on, and the target buyer.

---

## 5. Skipping Research Gaps

**The trap:** Identify 5 alternatives, write evidence for each, call it done. Never ask: "What am I missing?"

**Why it fails:** Competitive landscape evolves. New players emerge, old ones pivot. If you don't document gaps, you'll make positioning bets on incomplete data. Later, ELENA or positioning workshops surface a critical competitor you never researched.

**Example (golden-dataset case 3):** Code review tool. You find CodeRabbit, Copilot, manual review. But gaps:
- "No B2B-only code review tool for enterprise DevOps teams" → research query
- "No solution that integrates security scanning + code quality + performance review in one pass" → research query
- "No tool with async code-review-by-AI + human-reviewer-in-the-loop" → research query

Each gap is a **testable hypothesis** about market structure.

**Fix:** After mapping alternatives, list 3-5 gaps as explicit WebSearch / Firecrawl queries:
- "code review tool enterprise async" → find players you missed
- "GitHub copilot alternative coding assistant" → check newer entrants
- "security scanning + code quality unified tool" → test if consolidated solutions exist

Gaps aren't failure. They're where to dig next.

---

## 6. Using Competitive Data for Averaging Across Segments

**The trap:** "The median price of code review tools is $150/month, so we'll charge $130."

**Why it fails:** Code review tools serve solo developers (free) AND enterprises (custom pricing). Averaging kills both segments. You'll be too expensive for solopreneurs, too cheap for enterprises.

**Example (golden-dataset case 7):** Product analytics. Mixpanel serves mid-market ($1k+/month). PostHog serves startups ($99/month). Google Analytics is free. There's no "median"-there are 3 different buyer segments with 3 different pricing strategies.

**Fix:** Always segment first, then benchmark within segment.

```
| Segment | Product | Pricing | Target | Positioning |
|---------|---------|---------|--------|---|
| Solopreneur | PostHog | $99/mo | Devs | Open-source, affordable |
| Startup | Amplitude | $500/mo | PMs | Feature-rich, support |
| Enterprise | Mixpanel | Custom | Orgs | Integrations, SLAs |
```

Then position *within* your target segment, not against all three.

---

## 8. Confusing "Competitor" with "Alternative"

**The trap:** Assume "Mixpanel is a competitor to PostHog" → they must be equivalent.

**Why it fails:** Mixpanel and PostHog serve different buyers at different stages. Mixpanel is for Product teams at growth-stage companies. PostHog is for engineers at early-stage startups. They're not interchangeable. A buyer choosing between them is usually *expanding* analytics, not *replacing*.

**Fix:** Distinguish between:
- **True competitors:** Products that solve the same problem for the same buyer. (PostHog and Amplitude for an early-stage startup PM)
- **Alternatives:** Solutions that solve the same underlying need but with different approaches or segments. (GA for solopreneur devs vs. Mixpanel for enterprise)
- **Complements:** Tools that work together. (Segment + Mixpanel; Figma + Framer)

In golden-dataset case 7, the real competition is *within segment*, not across segments.

---

## 9. Forgetting Recency; Treating Pivoted Products as Frozen

**The trap:** "Spotify acquired Gimme Shelter (music discovery) in 2021. Still a strong competitor to us."

**Why it fails:** Acquired product. Gimme Shelter ≠ standalone competitor anymore. Need to know: still live? Still independent roadmap? Folded into Spotify? Shut down?

**Example (real):** If a company pivoted or was acquired in the last 12 months, the competitive landscape *shifted*. Ignore recency → build positioning against a ghost competitor.

**Fix:** For any alternative, note:
- **Status:** Active / Acquired / Shut down / Pivoted
- **Date:** When status changed
- **Impact:** Does it still compete, or is it absorbed?

Example:
- "CodeRabbit (Active, Series A 2025, independent roadmap) vs."
- "GitHub Copilot (Active, Microsoft subsidiary, integrated into IDE) vs."
- "Kite IDE (Shut down 2024, product sunset but some users migrated to Copilot)"

---

## 10. Missing the Informal Alternative

**The trap:** For a workplace-wellness app, you list enterprise wellness vendors. You forget the informal baseline: "employees ignore it."

**Why it fails:** Your competitor might not be another app. It might be *nothing*-the status quo of not addressing wellness, or solving it via Slack conversations + gym partnerships + random YouTube fitness channels.

**Example (golden-dataset case 8):** Marketplace for repairs. Formal competitors: GetNinjas, Habitissimo. Informal: asking neighbors for recommendations, searching "encanador sp" in WhatsApp groups, posting in apartment building group chat.

If 60% of repairs happen via informal channels, your positioning ("trusted platform with verified pros") has to *displace* that informal network, not just undercut GetNinjas' prices.

**Fix:** Always include at least one informal alternative in your set. Ask: "How do non-customers solve this problem today?" That's your real baseline.

---

## 11. Positioning Without Testing Against Alternatives

**The trap:** Synthesize 3 positioning bullets, write them into messaging, never ask: "Would a buyer actually choose us over these named alternatives?"

**Why it fails:** You've analyzed the market but haven't **closed the loop**. You don't know if the position you extracted actually matters to real buyers.

**Example:** You say "We're the fastest, so we win." But interviews reveal: buyers care about credibility + repeatability, not speed. Your entire positioning is built on the wrong dimension.

**Fix:** After extracting implications (Stage 4), design a validation question for each positioning bullet:

| Positioning Bullet | Validation Question |
|---|---|
| "We're 1 week vs. 4 weeks" | "If speed dropped to 2 weeks, would you still choose us over [institute]?" |
| "We sacrifice rigor for speed" | "What confidence level do you actually need?" (Not: "Do you like our product?") |
| "For startups on tight timelines" | "Are you willing to rebuild the study if the first results are wrong?" |

This becomes Stage 5 output: "Test if buyers care more about X or Y."

---

## 12. Inventing Expertise About a Segment You Don't Know

**The trap:** "MEIs will pay R$50/month because..." and you've never talked to a MEI.

**Why it fails:** You're guessing segment behavior based on public data or founder intuition. Downstream: spec, pricing, GTM all miss reality.

**Example:** Golden-dataset case 4 (MEI bank). If you assume "MEIs want the simplest app possible" but don't interview them, you might over-simplify and lose features that solve real workflow. Or assume "they're price-sensitive" and under-price, then discover they'll pay for convenience.

**Fix:** Mark segment knowledge gaps explicitly:
- **Verified:** What you've learned from customer interviews (5+ MEIs interviewed)
- **Reported:** What public sources say (SEBRAE reports, news)
- **Hypothesis:** What you're inferring

Then design research to move Hypothesis → Verified.

---

## 13. Building the Alternative Set Based on What's Easy to Research, Not What's Real

**The trap:** List Figma, Galileo AI, Uizard (all have public pricing and good press), but miss the real competitor: a freelance designer hired for $2k/project.

**Why it fails:** You researched what was convenient (VC-backed SaaS with press coverage) and ignored what was real (informal, low-friction alternatives).

**Fix:** Start with buyer behavior, not with Crunchbase. Ask: "How is my buyer currently getting this job done?" Then trace *that* alternative back to a named product or pattern.

Reverse order of research:
1. **Interview / survey** 3-5 target buyers: "How do you currently _____?"
2. **Map their answers** to alternatives (direct, indirect, status quo, informal)
3. **Then research** each alternative's positioning, pricing, etc.

Not: "What products exist? Let me research them." Rather: "How do buyers solve this? What are they comparing against?"

---

## 14. Claiming Evidence When You've Only Read Summaries

**The trap:** "Mixpanel focuses on product teams (Verified: Gartner MQ)" - but you read a summary of the MQ, not the MQ itself.

**Why it fails:** Summaries compress. You've introduced error by proxy. Example: Gartner MQ leader ≠ "best for product teams." It means "strong in current capability + execution," which is different.

**Fix:** When citing a source, ensure you've read the primary source, not a summary.
- ✅ "Mixpanel is in Gartner MQ's Leaders quadrant (Verified: Gartner Magic Quadrant for Product Analytics, 2026)" - you read the MQ
- ❌ "Mixpanel leads the market (Verified: Gartner MQ)" - you read a headline

If you can't access the source: mark it UNVERIFIED and note why. Don't pretend you verified something you didn't.

---

## 15. Forgetting That Positioning Changes By Buyer Journey Stage

**The trap:** Benchmark a product's positioning based on their homepage. Ignore how their sales team actually sells to enterprises.

**Why it fails:** Homepage says "Fast & intuitive." Sales call says "Integrates with your existing Salesforce stack." They're different positioning for different buyers at different moments.

**Example (golden-dataset case 5):** Identity verification API. Public positioning: "Verify identities in <1 second." Sales positioning to fintech: "Compliance with BC resolution + auditability." These are different value props.

**Fix:** When researching a competitor, separate:
- **Brand positioning** (website, ads, investor materials) - what they want to be known for
- **Sales positioning** (conversations with your ICP) - what they actually emphasize to win deals
- **Product positioning** (feature set + roadmap) - what they're building toward

Understand all three. Your competitor's public angle ≠ your threat. Their sales angle is.

---

## How to Use This File

- **Before launching research:** Review traps 1-5. They're process-level; catch them early.
- **While compiling evidence:** Review traps 6-10. They're evidence hygiene.
- **After extracting implications:** Review traps 11-15. They're the final checkpoint before positioning ships.
- **When uncertain:** Default to trap 3 (invented data) and trap 7 (sources). Those two rules catch 80% of competitive analysis rot.
