# Method: 5-Stage PMF Measurement Process

> A rigorous, repeatable system to measure product-market fit by segment - combining qualitative necessity signals (Engenheiro de PMF's very disappointed survey) with quantitative retention signals (Analista de Retenção' cohort analysis). This method applies to Seed through Series B+ companies.

---

## Overview

Product-market fit (PMF) is not a feeling or a milestone. It is a **measurable state** defined by:

1. **Necessity signal:** ≥40% of users in a segment would be "very disappointed" without the product
2. **Behavioral signal:** Retention curves by cohort flatten (users return repeatedly)
3. **Segment clarity:** Both signals are specific to a market segment, not averaged across

This method establishes a 4-week cycle that any team can execute, regardless of stage. The output is a **PMF scorecard** by segment, which then informs product roadmap and go-to-market priorities.

---

## Stage 1: Define Your Segments and Key Action

**Goal:** Establish the breakdown of your user base and the action that signals value.

**Duration:** 1 week

### 1.1 Segment Definition

Identify meaningful ways your market divides. Do NOT segment by vanity metrics (company size, revenue, geography alone). Segment by **behavioral cohort** or **strategic intent**:

- **By persona:** SaaS B2B (enterprise CFO vs. SMB bookkeeper), consumer apps (power user vs. casual), horizontal tools (by use case)
- **By geography:** US vs. EU vs. APAC (regulatory, language, GTM differences)
- **By use case:** Superhuman = email power users vs. email managers; Grubhub = frequent order + occasional; Slack = all-day worker vs. async-only
- **By buying dynamic:** Self-serve vs. sales-assisted; free vs. paid
- **By adoption stage:** Early adopters vs. mainstream (cohort by signup month)

**Example segmentation for a B2B SaaS product:**
- Segment A: Enterprise (100+ employees), buying via procurement, direct email use
- Segment B: Mid-market (20–100), department head buying, email + tool integration
- Segment C: SMB (< 20), self-serve, email as secondary tool
- Segment D: Free tier, exploring, converting in <30 days

**Why this matters:** A product might have 40%+ "very disappointed" in Segment A (enterprise = PMF) but 15% in Segment C (SMB = no fit). Averaging masks the real signal. Each segment gets measured independently.

### 1.2 Key Action Definition

Identify the **single action** per product that proves the user derived value. This is NOT feature adoption. It is the action that, when repeated, signals the customer is getting the core benefit.

- **Pinterest:** Save a pin (primary key action); create a board (secondary)
- **Superhuman:** Send an email using a command (shortcuts, reminders, AI, etc.) - not just opening the app
- **Grubhub:** Place an order (repeat)
- **Slack:** Send a message in a channel (repeat)
- **Notion:** Create a database or write a document that stays (not just open, but *create*)

**Criteria for a good key action:**
1. Clear and measurable (can log it in analytics)
2. Causal to revenue or engagement (user got value from this action)
3. Repeatable (users do it more than once; retention is about recurrence)
4. Segmentable (might differ by persona: enterprise = integration sync, SMB = send message)

**Do NOT use:**
- Page views, session counts (vanity)
- Feature clicks without outcome (opened a modal, but didn't do anything with it)
- Signup (one-time, not repeat)
- NPS score submission (not value-driven)

**How to identify:** Ask early power users, "What was the moment you realized this product was valuable?" Look for the specific action they mention. Run it by 3–5 users across segments to validate.

### 1.3 Output

Document:
```yaml
segments:
  - name: "Enterprise"
    definition: "100+ employees, procurement-led buying"
    target_users: 50
    key_action: "Integration configured + message sent via tool"
  - name: "Mid-market"
    definition: "20–100 employees, department-level adoption"
    target_users: 200
    key_action: "Message sent via tool daily"
  - name: "SMB"
    definition: "<20 employees, self-serve"
    target_users: 500
    key_action: "Message sent via tool weekly"
```

---

## Stage 2: Design and Deploy Survey (Track 1 - Necessity)

**Goal:** Measure what % of users in each segment would be "very disappointed" if the product disappeared.

**Duration:** 2 weeks (design 1 week, collect responses 1 week)

### 2.1 Survey Design

**The core question:**

> "How would you feel if you could no longer use [product name]?"
>
> - Very disappointed
> - Somewhat disappointed
> - Not disappointed

**Why this wording:** "Disappointed" triggers necessity, not satisfaction. You can be satisfied with many alternatives but truly *need* only one. "Very" separates strong need from mild preference.

**Scoring:**
- **Very disappointed** = 100 pts (PMF signal)
- **Somewhat disappointed** = 0 pts (product has value but is replaceable)
- **Not disappointed** = 0 pts (no fit)

Calculate: `% very disappointed = (very disappointed responses / total responses) × 100`

- **≥40% = PMF achieved** in this segment
- **30–39% = approaching PMF** (double-down with messaging or product fixes)
- **< 30% = no PMF signal** (need to pivot, retarget, or reinvent)

### 2.2 Survey Administration

**Who to survey:**
- Only **active users** in each segment (users who performed the key action in the past 30/60/90 days, depending on your product cycle)
- Minimum 30 responses per segment (50+ is better for confidence)
- Sample across cohorts (early users + recent cohorts) to detect differences

**How to distribute:**
- **In-app modal:** Highest response rate (5–15%)
- **Email:** Medium rate (2–5%)
- **Slack / community:** If applicable
- **Sales calls:** Useful for enterprise, qualitative follow-up

**Cadence:**
- **Seed stage:** Monthly (market is volatile)
- **Series A:** Quarterly + monthly for segments approaching 40%
- **Series B+:** Quarterly + monthly post-launch

### 2.3 Segment the Responses

After collecting responses, break down by segment:

```
Enterprise (n=42):
  Very disappointed: 17 (40.5%) ✅ PMF
  Somewhat: 15 (35.7%)
  Not: 10 (23.8%)

Mid-market (n=67):
  Very disappointed: 20 (29.9%) ⚠️ Approaching
  Somewhat: 28 (41.8%)
  Not: 19 (28.4%)

SMB (n=145):
  Very disappointed: 15 (10.3%) ❌ No fit
  Somewhat: 68 (46.9%)
  Not: 62 (42.8%)
```

### 2.4 Identify Why (Qualitative Follow-up)

For respondents who said **"somewhat"** or **"not disappointed,"** ask:

> "What would need to change for you to say 'very disappointed'?"

Cluster answers:

- **Missing feature X** (actionable, roadmap signal)
- **Better onboarding / education** (GTM fix, not product)
- **Integration with [tool]** (product extension)
- **Price too high / feature-poor for our use case** (segment/product mismatch)
- **We're not using it for the core use case** (targeting/messaging fix)

This drives product and GTM decisions.

### 2.5 Output

Document per segment:

```yaml
segment: "Enterprise"
survey_period: "2026-04-01 to 2026-04-30"
responses: 42
very_disappointed_count: 17
very_disappointed_percent: 40.5
status: "PMF achieved"
trend_vs_previous_month: "+2.1% (was 38.4% in March)"
top_reasons_somewhat: ["Missing Slack integration", "Onboarding time > 1 hour"]
next_action: "Scale GTM to enterprise"
```

---

## Stage 3: Instrument Retention and Build Cohort Curves (Track 2 - Behavior)

**Goal:** Measure whether users repeat the key action and whether retention curves flatten (signal of PMF).

**Duration:** Ongoing (start now, analyze after 90+ days of data)

### 3.1 Define Cohort Periods

A cohort = users who took the key action for the **first time** in a specific time window.

- **Daily cohorts** (if high volume): users who first performed key action on 2026-04-01, 2026-04-02, etc.
- **Weekly cohorts** (if medium volume): all users first doing key action week of 2026-03-31
- **Monthly cohorts** (if low volume): all users first doing key action in April 2026

**Why cohort by first action, not signup:** Signup is when they download the app. First key action is when they realized value. We want to measure stickiness from the moment of *engagement*, not download.

### 3.2 Track Retention at Fixed Intervals

For each cohort, measure the % who **repeated the key action** at:

- **Day 1** (same day)
- **Day 7** (within 7 days of first action)
- **Day 30** (within 30 days)
- **Day 60** (within 60 days)
- **Day 90** (within 90 days)
- **Day 180** (within 180 days)

Example query (SQL, for cohort = 2026-04-01):

```sql
SELECT
  DATE(first_key_action_date) AS cohort_date,
  COUNT(DISTINCT user_id) AS cohort_size,
  COUNT(DISTINCT CASE WHEN DATEDIFF(day, first_key_action_date, MAX(key_action_date)) >= 0 AND DATEDIFF(day, first_key_action_date, MAX(key_action_date)) <= 1 THEN user_id END) * 100.0 / COUNT(DISTINCT user_id) AS day_1_retention,
  COUNT(DISTINCT CASE WHEN DATEDIFF(day, first_key_action_date, MAX(key_action_date)) <= 7 THEN user_id END) * 100.0 / COUNT(DISTINCT user_id) AS day_7_retention,
  COUNT(DISTINCT CASE WHEN DATEDIFF(day, first_key_action_date, MAX(key_action_date)) <= 30 THEN user_id END) * 100.0 / COUNT(DISTINCT user_id) AS day_30_retention,
  COUNT(DISTINCT CASE WHEN DATEDIFF(day, first_key_action_date, MAX(key_action_date)) <= 90 THEN user_id END) * 100.0 / COUNT(DISTINCT user_id) AS day_90_retention
FROM events
WHERE event = 'key_action'
  AND first_key_action_date >= '2026-04-01'
  AND first_key_action_date < '2026-04-08'
GROUP BY DATE(first_key_action_date);
```

### 3.3 Plot Cohort Retention Curves (Segment-Specific)

For each segment, plot all cohorts on a single graph:

```
Retention % by Day (Enterprise Segment)

100 |●
 90 |
 80 |  ●
 70 |    ●
 60 |      ●
 50 |        ●
 40 |          ●  ← Flattening = PMF signal
 30 |            ●
 20 |              ●──────●──────● (flat)
 10 |
  0 |________________________________
    Day 1  7   30   60   90  180
```

**Flattening** = the curve becomes horizontal (slope near zero). Interpretation: after Day 30–60, users who made it to that point keep coming back. These are your power users with necessity.

**Continued decline** = curve keeps dropping (slope negative throughout). Interpretation: users try once, don't see value, or find a better alternative. No PMF signal.

### 3.4 Benchmark Against Category

Compare your retention curve to published benchmarks:

| Category | D7 Retention | D30 Retention | D90 Retention | Flattening Point |
|----------|--------------|---------------|---------------|------------------|
| SaaS B2B (Enterprise) | 70–80% | 60–70% | 50–65% | Day 30–60 |
| SaaS B2B (SMB) | 50–65% | 40–55% | 30–50% | Day 30–90 |
| SaaS B2C (productivity) | 40–55% | 20–40% | 15–30% | Day 7–30 |
| Marketplace (high-touch) | 50–70% | 35–60% | 25–50% | Day 30–60 |
| Marketplace (casual) | 20–40% | 10–25% | 5–15% | Day 1–7 or no flattening |

**Your curve vs. benchmark:**
- **Above benchmark:** Strong retention; PMF likely in this segment
- **At benchmark:** Competitive; monitor for improvement
- **Below benchmark:** Weak retention; product-market mismatch

### 3.5 Output

Document per segment:

```yaml
segment: "Enterprise"
cohorts_analyzed: 12 (2026-04-01 to 2026-06-01)
average_cohort_size: 35
day_7_retention: 72%
day_30_retention: 65%
day_90_retention: 58%
benchmark_d30: 65%
status: "At benchmark; likely PMF"
flattening_point: "Day 30"
trend: "Stable (±3% month-over-month)"
next_action: "Monitor for increase to >65% D30 as sign of stronger fit"
```

---

## Stage 4: Synthesize Both Tracks (Survey + Retention)

**Goal:** Combine "very disappointed" signal with retention curves to assess PMF confidence.

**Duration:** 1 week after collecting both signals

### 4.1 Decision Matrix

| Survey % | Retention Curve | Interpretation | Action |
|----------|-----------------|-----------------|--------|
| ≥40% | Flattening | **Confidence: HIGH** | Scale with conviction. Validate with GTM. |
| ≥40% | Unclear / flat so far | **Confidence: MEDIUM** | Early stage + strong signal. Keep measuring retention; move to GTM validation. |
| 30–39% | Flattening | **Confidence: MEDIUM** | Strong behavior, weak necessity claim. Messaging + onboarding may unlock survey %. Double-down on product for approaching segment. |
| 30–39% | Declining | **Confidence: LOW** | Both weak. Needs investigation: wrong persona, wrong problem, onboarding broken? Consider re-targeting or pivot. |
| <30% | Flattening | **Confidence: LOW** | Curious case: one cohort stays, but new users don't see need. May be selection bias (early adopter bias). Check if recent cohorts trend higher. |
| <30% | Declining | **Confidence: NONE** | No PMF in this segment. Abandon or pivot. |

### 4.2 Segment Prioritization

Rank segments by PMF confidence:

1. **Tier 1 (Scale):** Survey ≥40% AND retention flattening → go-to-market investment + enterprise sales if B2B
2. **Tier 2 (Double-down):** Survey 30–39% OR retention flattening → product + messaging focus; roadmap time to move this segment to Tier 1
3. **Tier 3 (Monitor):** Survey <30% AND retention declining → exploratory; avoid heavy investment
4. **Tier 4 (Abandon/Pivot):** Both weak → cut losses or fundamental re-think

### 4.3 Output Synthesis Document

```yaml
analysis_date: "2026-05-01"
segments:
  enterprise:
    survey: 40.5%
    d30_retention: 65%
    benchmark_d30: 65%
    tier: 1
    recommendation: "Scale GTM. Enterprise has PMF."
    
  mid_market:
    survey: 29.9%
    d30_retention: 48%
    benchmark_d30: 52%
    tier: 2
    recommendation: "Product focus: messaging clarity + integration roadmap. Expected to reach 40% by Q3."
    
  smb:
    survey: 10.3%
    d30_retention: 22%
    benchmark_d30: 30%
    tier: 3
    recommendation: "Pause GTM. Investigate product-market mismatch; consider smaller price point or repositioning."
```

---

## Stage 5: Act on PMF Signals (Product + GTM)

**Goal:** Update roadmap, prioritization, and go-to-market strategy based on PMF scorecard.

**Duration:** 1 week for planning, ongoing execution

### 5.1 Product Roadmap Updates

**Filter roadmap ideas by PMF signal:**

- **Feature X increases "very disappointed" in segment approaching 40%?** → Add to roadmap (high priority)
- **Feature Y improves retention curve slope?** → Add to roadmap (high priority)
- **Feature Z improves D30 retention from 48% → 52%, moving closer to benchmark?** → Add to roadmap (medium priority)
- **Feature W "sounds cool" but doesn't correlate with either signal?** → Kill it or deprioritize (low priority)

Example decision:

```
Roadmap Candidate: "Slack integration"
Survey signal: "28% of mid-market said 'missing Slack integration' explains their lack of disappointment"
Retention signal: D30 retention in mid-market is 48% (below 52% benchmark); Slack integrators show 55% D30
Decision: HIGH PRIORITY. Build Slack integration.
Expected impact: +2–3% in "very disappointed" survey (to ~32%), +3–5% in D30 retention (to 51–53%)
```

### 5.2 Go-to-Market Prioritization

Allocate marketing spend and sales effort by Tier:

| Tier | GTM Investment | Typical Budget | Sales Model |
|------|----------------|-----------------|-------------|
| 1 (PMF achieved) | SCALE | 60–70% of budget | Direct sales (B2B) or paid ads (B2C) |
| 2 (approaching) | DOUBLE-DOWN | 20–30% of budget | Sales + partnerships + content marketing |
| 3 (monitoring) | MINIMAL | 5–10% of budget | Organic + retention (don't acquire more until product improves) |
| 4 (abandon) | ZERO | 0% | Shut down GTM; focus on profitable retention or pivot. |

### 5.3 Monthly/Quarterly Review Cadence

**Monthly (if Seed or Series A):**
- Run survey (30 min analysis)
- Check retention curves vs. last month (update dashboard)
- Identify Tier movement (any segment moved between tiers?)
- Update decision log

**Quarterly (all stages):**
- Full analysis (survey + retention)
- Update product roadmap based on top 3 signals
- Rebalance go-to-market budget
- Update board/leadership with "PMF % by segment" + "key changes this quarter"

### 5.4 Kill Decisions

**Use PMF metrics to eliminate ideas:**

- CEO wants feature X because "it's cool"
  - Question: "Does feature X move 'very disappointed' signal in any segment?"
  - If no: Kill it or deprioritize (6–12 month backlog)
- "We should target SMB vertical"
  - Question: "What % of SMB users would be 'very disappointed' if we disappeared?"
  - If <25%: Don't launch GTM yet; fix product first

### 5.5 Output

Document per quarter:

```yaml
quarter: "Q3 2026"
pmf_scorecard:
  enterprise: "PMF achieved (40.5% very disappointed, retention flattening)"
  mid_market: "Approaching (29.9% very disappointed, retention at 48%)"
  smb: "No signal (10.3%, retention 22%)"

roadmap_informed_by_pmf:
  - "Slack integration → expected +3% very disappointed (mid-market) + 2% retention"
  - "Onboarding redesign → expected +5% very disappointed (mid-market, SMB)"
  - "Enterprise SSO → protect PMF in enterprise, expected +2% retention"

gtm_reallocation:
  enterprise: "Increase to 65% budget (from 50%); hire enterprise AE"
  mid_market: "Maintain 25% budget; content marketing to educate on Slack integration"
  smb: "Reduce to 10% (from 25%); pause paid ads until product improves"

quarter_end_review:
  survey_delta: "Enterprise: +0.5%, Mid-market: +2.1%, SMB: +1.2%"
  retention_delta: "Enterprise flat, Mid-market +3%, SMB +2%"
  conclusion: "Mid-market is moving in right direction; enterprise stable; SMB slow improvement = product fix working"
```

---

## Guardrails and Anti-Patterns

### DO

- ✅ Survey the **same users** monthly (don't rotate cohorts; track individuals)
- ✅ Segment by **behavioral intent**, not just size
- ✅ Benchmark retention against **your category**, not all software
- ✅ Track **trend over time** (40% Feb → 45% April → 48% June = momentum)
- ✅ Ask "Why not very disappointed?" to non-responders (qualitative signal)
- ✅ Define key action **before** building product feature (not after)
- ✅ Recalibrate key action as product evolves (month 1 ≠ month 12)
- ✅ **Name specific segments** that have/don't have PMF (clarity)
- ✅ Use PMF metrics to **kill features** and focus team

### DON'T

- ❌ Report "average PMF across market" (always segment)
- ❌ Confuse NPS (satisfaction) with PMF (necessity)
- ❌ Skip survey because "we have retention data" (survey reveals *why*)
- ❌ Use "somewhat disappointed" as a PMF signal (only "very disappointed" counts)
- ❌ Claim PMF without showing data (share the %, the curve, the segment clarity)
- ❌ Wait for "perfect data" before acting (imperfect signal > no signal)
- ❌ Change key action mid-quarter (muddles trend analysis; document changes)
- ❌ Launch GTM in a segment with <25% "very disappointed" (will churn)
- ❌ Assume retention curves look the same for all segments (they won't)

---

## Checklist: Executing the Method

**Week 1:**
- [ ] Define 3–4 meaningful segments
- [ ] Define key action per product/segment
- [ ] Design survey language
- [ ] Set up analytics to track cohorts and key actions

**Week 2–3:**
- [ ] Deploy survey (in-app + email)
- [ ] Collect 30+ responses per segment
- [ ] Analyze "very disappointed %" by segment
- [ ] Interview "somewhat" / "not disappointed" users

**Week 4–8:**
- [ ] Collect retention data (cohort curves)
- [ ] Plot curves per segment
- [ ] Compare to published benchmarks
- [ ] Synthesize survey + retention signals

**Week 9–12:**
- [ ] Update product roadmap based on top 3 PMF signals
- [ ] Rebalance go-to-market budget by Tier
- [ ] Kill 1–2 features that don't move signals
- [ ] Plan next quarter with PMF as north star

---

## References
