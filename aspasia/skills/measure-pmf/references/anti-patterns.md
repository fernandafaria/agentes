# Anti-Patterns: 15 Common PMF Measurement Mistakes

> A catalog of PMF measurement failures observed in real companies. Each mistake explains what happens, why it's tempting, and how to fix it.

---

## Anti-Pattern 1: Averaging PMF Across the Market

**The mistake:**

```
"Our product has 38% very disappointed users, so we're approaching PMF."
```

**Why it happens:**

Easy to compute. Your analytics dashboard rolls up a single number. Board asks "do we have PMF?" and expects one answer.

**What goes wrong:**

- Enterprise segment: 55% very disappointed (PMF achieved, scale here)
- Mid-market: 32% (approaching, needs work)
- SMB: 8% (no fit, stop burning GTM money here)
- **Average: 38%** (meaningless)

You're leaving enterprise on the table while chasing SMB. You'll allocate GTM budget evenly, wasting 1/3 on a segment that will never convert.

Real example: Superhuman had 22% "very disappointed" overall, 58% in early adopter segment. Moving from 22% to 58% = zero product changes, 100% repositioning (targeting).

**The fix:**

- Segment **always**. Persona, geography, use case, buying model, or cohort - pick 2–3 meaningful dimensions
- Report PMF % per segment, never average
- Surface segment winners prominently (Enterprise: 55% ✅ PMF)
- Identify "why not" for underperforming segments

---

## Anti-Pattern 2: Confusing NPS with PMF

**The mistake:**

```
"Our NPS is 67, so we have strong product-market fit."
```

**Why it happens:**

NPS (Net Promoter Score) is easy to run as a survey, and "67 is great" feels like a win. NPS is ubiquitous in product orgs.

**What goes wrong:**

- NPS measures **satisfaction + willingness to recommend**
- PMF measures **necessity + repeat use**
- High NPS ≠ customers coming back
- High NPS ≠ customers pay for you specifically

Scenario: A competitor launches 3 months later with better pricing. Your NPS-67 users migrate because they were *satisfied*, not *dependent*. Your churn spikes from 2% to 15%. NPS never warned you.

Counter-example: Early Slack had middling NPS (50s) but 90%+ "very disappointed" + flattened retention curves = PMF despite moderate satisfaction.

**The fix:**

- **Never** use NPS as a PMF proxy
- Use the specific question: "How would you feel if you could no longer use [product]?"
- Measure necessity, not satisfaction
- Pair with retention curves (behavior beats declarations)

---

## Anti-Pattern 3: Not Segmenting the Survey

**The mistake:**

```
Survey says: "What % would be very disappointed?"
Response: 47% overall
Conclusion: "PMF achieved, let's scale."
```

But the breakdown:
- Power users (using daily): 72% very disappointed
- Regular users (using 2–3x/week): 38% very disappointed
- Casual users (using 1x/week): 12% very disappointed

**Why it happens:**

Analyzing segments requires extra work. Sending survey is easy; breaking it down is harder. You're in a hurry to go-to-market.

**What goes wrong:**

- You recruit based on the 47% average
- Your acquisition targets "anyone" instead of power users
- CAC balloons because you're acquiring casuals (who churn)
- LTV suffers because casual segment has low "very disappointed" signal (won't stick)

**The fix:**

- Segment the survey response **by intention** - how are users using the product?
  - By frequency of key action (daily, weekly, monthly)
  - By use case (primary, secondary)
  - By role (buying decision maker, end user, influencer)
  - By buying model (self-serve vs. sales)
- Report % very disappointed per segment
- Identify the segment with highest % (your PMF segment)
- Target GTM there first

---

## Anti-Pattern 4: Interpreting "Somewhat Disappointed" as a Signal

**The mistake:**

```
Survey results:
- Very disappointed: 25%
- Somewhat disappointed: 50%
- Not disappointed: 25%

"75% of users said they'd miss us, so we have PMF."
```

**Why it happens:**

Wanting to see a positive signal. "Somewhat disappointed" sounds like it counts. 50% + 25% = 75% is almost there, right?

**What goes wrong:**

"Somewhat disappointed" means "the product has value, but I can replace it." That's market risk. In 6 months, competitor launches; your "somewhat" users are gone.

Only "very disappointed" signals **necessity** - the user can't easily replace you.

Real case: A project management tool hit 65% "somewhat disappointed" but only 18% "very disappointed." They scaled GTM on the 65% number. 12 months later, Asana and Monday.com gained market share; "somewhat" users switched. Revenue stalled.

**The fix:**

- Count **only "very disappointed"** as PMF signal
- Treat "somewhat" as a "we're in the game but replaceable" signal
- For "somewhat" respondents, investigate: what would move them to "very"?
- Use that data for product roadmap (not PMF claim)

---

## Anti-Pattern 5: One-Time Survey Without Trend

**The mistake:**

```
"We ran a survey in April and got 42% very disappointed. We have PMF."
```

12 months later: "Why is churn accelerating?"

**Why it happens:**

Survey is a one-off project. You ran it, got a number, declared victory. No systems for repetition.

**What goes wrong:**

- You miss **momentum**. Did it move from 38% → 42% (healthy) or 48% → 42% (declining)?
- You miss **segment drift**. "Very disappointed" may be falling in one cohort while rising in another
- You miss **competitive shifts**. Competitor launches; your % drops unnoticed until churn data lags 2–3 months
- You miss **onboarding changes**. You tweaked onboarding; survey % changed; you didn't notice

**The fix:**

- Survey **every month** (Seed/Series A) or **every quarter** (Series B+)
- Same question, same segmentation, every cycle
- Track the trend: 38% (Jan) → 40% (Feb) → 42% (March) → 40% (April)
- When % dips, investigate immediately: Did product change? Targeting change? Market shift?
- Use trend to assess product velocity toward PMF

Example: Mid-market segment was stuck at 30% for 4 months. Onboarding was painful. Redesign it. Next month: 32%. Still work to do, but trending up. Keep iterating.

---

## Anti-Pattern 6: Measuring "Very Satisfied" Instead of "Very Disappointed"

**The mistake:**

```
Survey question: "How satisfied are you with [product]?"
- Very satisfied: 58%
- Satisfied: 30%
- Unsatisfied: 12%

"We have 58% very satisfied, approaching PMF."
```

**Why it happens:**

Your NPS surveys already ask about satisfaction. Copy-paste the question. Avoid writing new surveys.

**What goes wrong:**

- "Very satisfied" ≠ "very disappointed" without product
- User might be "very satisfied" for 3 months, then find a cheaper alternative and leave
- Satisfaction is emotional; necessity is behavioral
- You miss the distinction between "I like this" and "I need this"

**The fix:**

- Use **only** this question: "How would you feel if you could no longer use [product]?"
  - Very disappointed
  - Somewhat disappointed
  - Not disappointed
- If you must ask satisfaction, do it **separately** (different question), not as a PMF proxy
- Pair the disappointment survey with retention curves (behavior confirms need)

---

## Anti-Pattern 7: Measuring Retention Without Defining a Key Action

**The mistake:**

```
Analytics dashboard: "Day 30 retention: 45%"
What counts as "returning"? Opens the app? Views anything? Unclear.
```

**Why it happens:**

You have "daily active users" or "monthly active users" already. Assume retention means "came back."

**What goes wrong:**

- User opens the app, checks a notification, closes it (0 value, but counts as retention)
- User views an old feature but never uses your new core feature (inflates retention)
- Retention looks good, but nobody's doing the *valuable action* (false positive)
- You don't know if you're measuring engagement or business-critical activity

Real example: A photo app had 60% "monthly active" retention, but only 12% of users actually *edited and saved* a photo (the key action). Marketing scaled based on 60%; product delivered 12% of expected LTV.

**The fix:**

- Define **one** action per product that signals value: send a message, save a document, place an order, execute a trade
- Measure retention of **that action**, not generic "opens" or "page views"
- Verify with users: "What was the moment you realized this product was valuable?" → their answer is your key action
- Segment the key action if it varies by user type (sales rep: make a call; analyst: run a report)

---

## Anti-Pattern 8: Benchmarking Against the Wrong Category

**The mistake:**

```
"Our D30 retention is 45%. Industry benchmark for SaaS is 60%, so we're underperforming."
Except: you're in consumer-casual space, not enterprise SaaS.
Consumer-casual benchmark: 15–25% D30 retention.
Actually: you're 45% vs. 25% = STRONG.
```

**Why it happens:**

You find a benchmark article, apply it universally. Benchmarks look scientific, so you assume they apply.

**What goes wrong:**

- You set wrong goals (targeting impossible benchmarks)
- You misjudge your product's health (think you're failing when you're winning)
- You allocate roadmap wrong (chasing retention improvements that don't matter)
- You launch GTM too early or too late (based on wrong category benchmark)

Real scenario: A marketplace (high-touch, low-frequency ordering) benchmarked against fast-food delivery (high frequency). Delivery benchmark: 50% D30. Marketplace benchmark: 35% D30. Marketplace was at 37%, considered it weak, over-invested in product. Should have focused on GTM.

**The fix:**

- Identify **your actual category**:
  - B2B SaaS (enterprise vs. SMB - different benchmarks)
  - B2C productivity (high-engagement vs. occasional use)
  - Marketplace (frequency of transactions, selection bias)
  - Social (network effects, FOMO decay)
  - Games (launch content, mechanics)
- Find benchmarks **specific to your category**, not generic "SaaS"
- Source: Analista de Retenção' articles, Lenny's Newsletter, Reforge, analyst reports (Forrester, Gartner)
- Benchmark your cohort retention against peers in the **same vertical**, not all software

---

## Anti-Pattern 9: Changing the Key Action Definition Mid-Quarter

**The mistake:**

```
Month 1: Key action = "user sends a message"
  → D30 retention: 35%

Month 2: "Actually, we care more about 'user attends a meeting'"
  → D30 retention: 52%
  → "Wow, retention improved!"
```

**Why it happens:**

You realize mid-quarter that the action you chose isn't the real value signal. Product team wants to change focus. Or you're trying to show improvement.

**What goes wrong:**

- Trend analysis breaks (can't compare Feb retention to March if the metric changed)
- You fool yourself (pick a metric that looks good, not one that's truthful)
- Investors and board get whiplash ("Wait, your retention was 35% last month?")
- You can't diagnose what actually improved (was it the product change or the metric change?)

**The fix:**

- Define key action **once**, in Stage 1 of measurement
- Lock it for at least 90 days (one full cohort cycle)
- Document the definition in writing: "Key action = user sends a message + receives a response in same session"
- If you discover you got the definition wrong, document the change in the next reporting period:
  - "We realized in March that D30 retention of 'send message' (35%) wasn't the right signal for enterprise segment. Switching to 'send message + attend 1 meeting' (52%) starting April. April D30: 45%. March comparison N/A due to definition change."
- Use data from the old definition to understand why (product change? targeting change? measurement change?)

---

## Anti-Pattern 10: Surveying Without Acting on Responses

**The mistake:**

```
Survey runs monthly. Results:
- 40% very disappointed (PMF ✅)
- For the 60% not very disappointed:
  - "Why not?" → Top reason: "Missing integration with [competitor]"
  
Next month: Same survey, same 40%, same complaint.
Six months later: Still the same complaint, still not built.
```

**Why it happens:**

Survey is seen as a measurement exercise, not a decision tool. Results go into a spreadsheet. No follow-up.

**What goes wrong:**

- Customers feel heard but not heard-from ("We told them what we needed 6 months ago, still not here?")
- You're leaving PMF signal on the table (the integration might move 5% of users from "somewhat" to "very")
- You lose credibility; surveys feel like theater
- Churn accelerates because users see a better alternative and don't feel stickiness increasing

**The fix:**

- After every survey, create an action memo:
  - "Top 3 reasons 'not very disappointed' in [segment]"
  - "Which reason(s) could be addressed by product? By GTM/onboarding? By partnerships?"
  - "If we fix reason #1, expected impact on 'very disappointed' % = +2–3%. Timeline = 4 weeks."
- Assign ownership (Product for feature, GTM for messaging, Partnerships for integrations)
- Track in quarterly roadmap
- Report back next month: "We heard feedback on [integration]. Building in Q3. Expected to move Mid-market from 32% to 35% very disappointed."

**Measurement without action = cynicism.**

---

## Anti-Pattern 11: Using Early Adopter Retention for Later-Stage Decisions

**The mistake:**

```
Cohort 1 (early users, power users): D30 retention 72%
Cohort 10 (recent users): D30 retention 18%

"Our retention is 72% (using Cohort 1), so we're ready to scale."
```

**Why it happens:**

Early users are often 10x more engaged (founder-referred, selected by community, power users). You're proud of their retention. Assume it's representative.

**What goes wrong:**

- You scale GTM based on early-adopter LTV
- Recent cohorts have 4x lower retention
- Your CAC is high relative to LTV (burn rate balloons)
- You discover the mismatch 6–12 months later when unit economics break

Real case: A B2B SaaS founder raised Series A on early-customer LTV. "Our customers stay 3+ years." But the cohorts from 6 months prior had only 18-month lives. Series B, they discovered the difference. CAC payback was 18+ months, not 12.

**The fix:**

- Measure retention **by cohort**, not aggregate
- Plot **all recent cohorts** (last 6–12 months)
- Assess the **trend**: Do cohorts get stickier (slope improving) or weaker (slope declining)?
- Use **median or latest cohorts** for business planning, not early adopters
- Early adopter retention is a research signal ("What do best customers value?"), not a go-to-market signal

---

## Anti-Pattern 12: Not Defining Segments Before Go-to-Market

**The mistake:**

```
Product is built. PMF measurement runs.
Results: "We have 42% very disappointed users."
Marketing scales globally / across all segments.
6 months later: CAC is $1500, LTV is $900 (unit econ broken).

Root cause: The 42% was Enterprise (where LTV is $3k).
But spend was allocated to SMB (where LTV is $600, "very disappointed" only 18%).
```

**Why it happens:**

You define segments for measurement, but GTM team is impatient. They want to start acquiring "users" before segmentation is clear.

**What goes wrong:**

- Acquisition targets the wrong persona (wrong LTV, wrong fit, wrong churn curve)
- You burn capital acquiring users who won't stick
- Your unit economics break
- PMF signal gets diluted (overall "very disappointed" drops as SMB cohorts join)

**The fix:**

- Segment **before** you start significant GTM spend
- Measure PMF in each segment separately
- Rank segments by PMF confidence + LTV
- Launch GTM **first** in highest-confidence, highest-LTV segment
- Only expand to lower-tier segments once Tier 1 is mature

Example:
- Enterprise: 55% very disappointed, LTV $3k → Launch sales-led GTM here
- Mid-market: 32% very disappointed, LTV $800 → Launch content + self-serve when product improves
- SMB: 18% very disappointed, LTV $200 → No GTM until "very disappointed" reaches 30%

---

## Anti-Pattern 13: Claiming PMF Without Showing the Data

**The mistake:**

```
Founder tells investors: "We have product-market fit."
Investor asks: "Can you show me the data?"
Founder: "Well, our NPS is 62, and we're growing 20% month-over-month."
Investor realizes: No "very disappointed" survey. No retention curves. No segment breakdown.
```

**Why it happens:**

PMF is a loaded term. Claiming it sounds mature and de-risks the company. Data is messy and takes effort to present.

**What goes wrong:**

- Investors don't believe you (rightfully)
- You get marked down in valuation or terms because of missing evidence
- Later, if metrics slip, you lose credibility
- Team doesn't actually know if you have PMF (moving without a compass)

**The fix:**

- Show **three pieces of evidence**:
  1. "X% of [segment] would be very disappointed without us" (survey data)
  2. "Cohort retention flattens at Day Y" (retention curve)
  3. "This signal is specific to [segment], not [other segment]" (segment clarity)
- Present it simply:
  ```
  PMF Status
  ── Enterprise: 42% very disappointed + D30 retention 68% (flattening) = PMF achieved ✅
  ── Mid-market: 31% very disappointed + D30 retention 48% = approaching
  ── SMB: 16% very disappointed + D30 retention 22% = no signal
  → Focus: Enterprise at scale; mid-market roadmap work; SMB research-only
  ```
- Include trend: "Enterprise was 38% in Jan, now 42% in May = +4% momentum"

---

## Anti-Pattern 14: Not Recalibrating Key Action as Product Evolves

**The mistake:**

```
Month 1 (MVP): Key action = "user creates account + sets up profile"
  → D30 retention 22%

Month 12 (mature product): Still measuring "creates account + sets up profile"
  → D30 retention 20%
  
Missing signal: The actual valuable action evolved to "runs automated report" or "invites team member"
```

**Why it happens:**

You define key action in Month 1 when product is simple. Over time, the product evolves but the metric doesn't.

**What goes wrong:**

- You're measuring retention of the wrong action
- You miss product improvements (new feature is the real value driver, but you're tracking old action)
- Retention trends become uninterpretable (is decline real or just wrong metric?)
- You optimize product for the wrong behavior

**The fix:**

- **Quarterly**, ask: "Is the key action still the action that signals value?"
  - Run interviews with power users in each segment: "What's the action you do repeatedly that makes us valuable to you?"
  - Compare answer to your tracked key action
  - If different, update the definition and document it
- Document the evolution:
  ```
  Evolution of Key Action (Enterprise Segment)
  ─ Q1 2025: "Send email via tool" (D30 retention 45%)
  ─ Q2 2025: "Send email + use template" (D30 retention 52%) ← templates launched
  ─ Q3 2025: "Use automation + send" (D30 retention 58%) ← automation launched, shifting value
  
  Action definition evolves with product. Monitor trend within comparable definitions.
  ```

---

## Anti-Pattern 15: Mixing Retention Curves Across Different Time Windows

**The mistake:**

```
Cohort 1 (2026-04): D7: 70%, D30: 45%
Cohort 2 (2026-05): D7: 65%, D30: 48%

"D30 retention is improving!"

Except: Cohort 2 includes a recent holiday; D30 may be artificially boosted.
Actual comparison: D7 is the comparable window; it's declining 70% → 65%.
```

**Why it happens:**

You pick different retention windows in different months, or mix cohorts with different timelines.

**What goes wrong:**

- False positive / false negative (improvement that's not real, or decline you miss)
- You make product decisions based on noise, not signal
- Trend line is uninterpretable

**The fix:**

- Pick **consistent windows**: always D7, D30, D90 (never change)
- Track **the same cohort definition**: weekly cohorts (all users first doing key action in week of X)
- Plot curves **separately per cohort** so you see the shape
- Track one window (e.g., always D30) as your "main metric" for trend

Example:
```
Retention Trend (Main Metric: D30)
─ April cohort: 45%
─ May cohort: 48%
─ June cohort: 47% (holiday week, expected dip)
─ July cohort: 50% (baseline recovery)
→ Trend: +2–3% over 4 months (real improvement)
```

---

## Checklist: Avoiding Anti-Patterns

- [ ] I segment PMF measurement (never report average)
- [ ] I measure "very disappointed," not satisfaction
- [ ] I break survey responses by segment
- [ ] I survey monthly (Seed/Series A) or quarterly (Series B+)
- [ ] I use **only** "How would you feel if you could no longer use...?" for PMF
- [ ] I measure retention of a **specific key action**, not generic "opens" or "page views"
- [ ] I benchmark against my **category**, not all software
- [ ] I lock the key action definition for 90 days minimum
- [ ] I act on survey feedback (top reasons not "very disappointed" drive product roadmap)
- [ ] I track retention **by cohort**, comparing recent cohorts to benchmark, not early adopters
- [ ] I segment GTM spend **before** scaling (don't acquire from all segments equally)
- [ ] I present PMF evidence publicly (survey %, retention curve, segment clarity)
- [ ] I recalibrate key action quarterly based on user interviews
- [ ] I maintain consistent retention windows (always D7, D30, D90)
- [ ] I document metric changes transparently when they occur
