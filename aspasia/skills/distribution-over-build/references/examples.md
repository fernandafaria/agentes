# Exemplos anotados - distribution-over-build

> Aplicações completas da skill em casos representativos.

---

## Exemplo 1 - BUILD_LOOP (no loop, all channel)

### Input

> Team describes: "We're a B2B AI tool for sales teams ($800/seat/mo, ACV around $30k for typical 30-seat deal). Launched 8 months ago. Have 12 paying customers. Doing $200k/month in ad spend (LinkedIn + Google), running 2 webinars/month, 3 SDRs cold-emailing. Inbound is dead. Outbound is converting at 0.8%. Free trial converts at 1.2%. We need to grow but we're burning $200k/month with no loop."
>
> Question: "How should we be doing distribution?"

### Output

```
DISTRIBUTION VERDICT: BUILD_LOOP

CURRENT DISTRIBUTION STATE
You're spending ~$200k/month on paid acquisition (LinkedIn + Google ads + 3 SDRs) and running 2 webinars/month. None of these compound. Each month resets to zero. Inbound dead, outbound at 0.8%, free trial at 1.2% - every funnel is leaking, but the question isn't "fix the funnel". The question is "what loop are we building?".

LOOP DIAGNOSIS
- Loop type: none
- Loop strength: absent
- Where it breaks: there is no loop. The product produces value for 12 customers; nothing inside the product creates demand for new customers.

MOTION FIT
- Recommended: hybrid (PLS for $30k-tier, sales-led for enterprise tier)
- Why: ACV $30k justifies sales injection; sales team only viable if PQA criteria filter the leads. Going pure PLG ignores the deal complexity (30-seat sales team product); pure sales-led at this stage burns AE salaries on accounts that should self-serve.

CHANNEL ALLOCATION
1. Build a referral loop in-product: when a sales team uses the product to send X emails, surface "share with another team in your org" with one-click invitation | measure: % of signups whose first session originates from an in-product invite (target 15%+ in 6 months)
2. Define PQA criteria + outbound only to PQAs: workspace activated + 5+ team members + key feature touched in week 1 | measure: PQA → demo → close rate (current cold-outbound 0.8% → target PQA-outbound 12%+)
3. Replace generic SEO with use-case pages indexed for LLMs: "how do I [specific sales task]" pages with concrete walkthroughs | measure: organic traffic to use-case pages + signup rate (compounds permanently, unlike ad spend)
4. Convert webinars into ungated content + library: each webinar becomes a permanent asset that earns SEO + LLM citation | measure: traffic to library + 90-day retention of library traffic

WHAT TO STOP
- Stop $200k/month ad spend until the loop exists. Ads without loop = pure operating cost, not investment. Reduce to $30k/month for testing what feeds the loop you're building, freeing $170k/month for product engineering on the loop itself.
- Stop 3 SDRs cold-emailing. 0.8% conversion + no fit signal = burning $40k/month in salaries for outbound that won't compound. Pause SDRs, redeploy budget into PQA outbound (1 senior AE on PQAs converts 10x more than 3 SDRs on cold).

EXPANSION TRIGGER
"Second team in same parent org signs up" - observable in product analytics via email domain matching. CS triggers expansion conversation within 7 days. Don't wait for QBR.
```

### O que essa execução fez bem

- ✅ **BUILD_LOOP verdict é o duro mas correto.** Time gastando $200k/mo sem loop = a recomendação não é "spend better"; é "stop spending until loop exists".
- ✅ **Motion fit fundamentado** - não dogma. ACV $30k + deal complexity → hybrid. Razão concreta.
- ✅ **WHAT TO STOP nomeia números específicos** ($200k/mo, $40k/mo SDRs) - ação, não generic.
- ✅ **Expansion trigger é product event** - "second team in same domain", observável em analytics. Não "QBR cycle".
- ✅ **AI-era awareness:** "use-case pages indexed for LLMs" - não recomenda 2018 SEO.

---

## Exemplo 2 - RIDE_LOOP (loop weak, fix the breaking point)

### Input

> Team describes: "We're a design tool. Free tier for individuals, paid tier ($15/seat) for teams. 50k MAU on free, 800 paid teams averaging 5 seats each. Conversion free→paid is 1.4%, slowly declining. Users create design files; some are shared on Twitter and we see traffic from those shares. We don't know how much. CEO wants to 'add more channels'. Currently spending $40k/month on Twitter ads + Discord community."

### Output

```
DISTRIBUTION VERDICT: RIDE_LOOP

CURRENT DISTRIBUTION STATE
You have a working content/UGC loop (users create design files, share on Twitter, traffic returns) but it's not instrumented and it's not amplified. Your $40k/month spend is Twitter ads + Discord community - neither directly amplifies the existing UGC loop.

LOOP DIAGNOSIS
- Loop type: content/UGC
- Loop strength: weak (existing but un-instrumented and not amplified)
- Where it breaks: (1) shares are not branded by default - when a user posts a design file on Twitter, there's no embedded "made with [Product]" attribution that pulls non-users; (2) you cannot quantify the loop because you don't track shared-file → new-signup conversion

MOTION FIT
- Recommended: PLG (free → paid for teams)
- Why: $15/seat is too low for sales-led; user is the buyer (designer self-onboards); product evaluation in <5 minutes is plausible. Stay PLG. The 1.4% conversion is the problem to solve, not motion change.

CHANNEL ALLOCATION
1. Add default attribution to shared files: "Made with [Product]" badge on every shared file (with toggle to remove for paid users) | measure: % of shared file views that result in product visits, then signup rate from those visits
2. Build a public template gallery: top community files visible to non-users via SEO-indexed pages | measure: organic traffic to gallery + gallery → signup conversion
3. Identify the 5% of users whose files drive 80% of the inbound traffic (Pareto) and amplify their work explicitly: feature in newsletter, pay them small affiliate, surface in onboarding | measure: traffic share from "amplified creators" vs. tail
4. Tie free→paid trigger to specific moment in the loop: when a user's shared file gets 10+ visitors, surface upgrade prompt focused on "expand this design with team collaboration" | measure: conversion rate at this trigger vs. generic upgrade prompts

WHAT TO STOP
- Stop $40k/month Twitter ads. Your UGC loop already runs on Twitter organically. Ads compete with organic traffic for the same audience and don't amplify the loop - they bypass it. Cut to $0; redeploy half ($20k) into the template gallery infrastructure.
- Stop "adding more channels" as a strategy. The CEO's instinct is wrong. You don't have a channel problem; you have a loop instrumentation problem. Adding channels before instrumenting will obscure what's working.

EXPANSION TRIGGER
N/A - single tier (free + paid). Free→paid conversion is the trigger; no further expansion in current pricing model. Consider adding a Team tier with more seats/features once the basic loop is amplified - that's the next pricing question.
```

### O que essa execução fez bem

- ✅ **Loop type é nomeado (content/UGC), strength é weak, breaking point é específico** (no default attribution + can't quantify).
- ✅ **Motion fit é defendido**, não dogma. PLG porque ACV justifica, não "PLG is modern".
- ✅ **WHAT TO STOP é counter-intuitive** - Twitter ads pareciam alimentar o loop, mas competem. CEO's "add more channels" também é callout direto.
- ✅ **Channel allocation amplifica o loop existente**, não introduz canais paralelos.
- ✅ **Expansion trigger marcado N/A** quando produto é single-tier - honesto, não força.

---

## Exemplo 3 - NO_LOOP_NEEDED (sales-led legítimo)

### Input

> Team describes: "We sell compliance software to Fortune 500 banks. ACV $500k-$2M. Goal: 30 logos in 3 years. Currently have 4 logos, 18 months in. Buying committee: CISO + CCO + Head of IT + Head of Procurement + sometimes the General Counsel. Sales cycle 9-14 months. Each deal has security review, 50+ legal redlines, custom SLA. We have 6 enterprise AEs, 4 SEs, 2 CCOs. CMO is asking 'should we add PLG to accelerate growth?'"

### Output

```
DISTRIBUTION VERDICT: NO_LOOP_NEEDED

CURRENT DISTRIBUTION STATE
Sales-led motion targeting 30 logos. 4 closed in 18 months - that's actually on pace for the 3-year goal. Buying committee of 5+, ACV $500k-$2M, custom SLAs and security reviews per deal. Your CMO is asking the wrong question.

LOOP DIAGNOSIS
- Loop type: not applicable (and not needed for this goal)
- Loop strength: N/A
- Where it breaks: nowhere - you don't have a loop because you don't need one. 30 logos in 3 years = 10/year = ~1/month. Sales-led handles that pace by design.

MOTION FIT
- Recommended: sales-led (correctly chosen)
- Why: ACV $500k-$2M, buying committee 5+, 9-14 month sales cycle, custom contracts per deal. Adding PLG to this would: (a) require a self-serve flow that proves value in <5 minutes, which a compliance product cannot offer (security review alone is multi-week); (b) bring in lookers who can never become buyers (no Fortune 500 buys compliance via free trial); (c) distract sales by creating noisy lead pool. Stay sales-led. Don't apologize.

CHANNEL ALLOCATION
1. Account-based marketing on the 200 named accounts that fit ICP: dedicated content per account (custom one-pagers, peer-reference customer stories, ROI calculators specific to their org size) | measure: meetings booked / accounts engaged within 90 days
2. Industry conference presence (RSA, FS-ISAC, Money 20/20): not for booth, for the side meetings sales books in advance | measure: meetings → opp creation rate
3. Customer reference program: turn each of the 4 logos into 5+ references that close future deals 2x faster | measure: time-to-close for deals with vs. without reference call (target: 40% reduction)
4. Analyst relations (Gartner, Forrester compliance MQ): being in the right quadrant accelerates Fortune 500 procurement by 6+ months | measure: deals where analyst position is cited as decision factor
5. Product signals to sales (lightweight PLS-style instrumentation): even in sales-led, when a prospect's CISO logs into a security review portal you provide, that's a signal - sales should know within 24h | measure: signal → next-touch time

WHAT TO STOP
- Stop CMO discussion of PLG. The wrong question is being asked. PLG would drag the company toward a goal it isn't trying to reach (millions of users) at the expense of the goal it is trying to reach (30 high-trust logos). Have the conversation explicitly with CMO: "PLG is correct for many companies; for our goal of 30 Fortune 500 logos, sales-led is the design choice, not the limitation."
- Don't add an SDR team. With 6 AEs and 9-14 month cycle, SDR work is the AE's first 90 days of relationship-building. SDRs would shortcut that and lose the trust premium that closes Fortune 500.

EXPANSION TRIGGER
For sales-led $500k-$2M deals, expansion happens via "land and expand" rather than usage triggers. The product event that signals expansion-ready: when the second business unit at a customer requests integration with your platform. CS triggers expansion conversation within 30 days of that request. Don't wait for the contract co-term.
```

### O que essa execução fez bem

- ✅ **NO_LOOP_NEEDED with confidence.** Não apologetic. Sales-led é o design, não a limitação.
- ✅ **Calls out the CMO's wrong question** - não soft-lands "well, PLG could be considered". É frontal.
- ✅ **Channel allocation é sales-led-native** (ABM, conferences, references, analyst, product signals to sales) - não tenta encaixar PLG mechanics.
- ✅ **Expansion trigger é específico mesmo em sales-led** - "second business unit requests integration" é product event, observável.
- ✅ **WHAT TO STOP nomeia conversas internas** - não só táticas, mas a conversa errada que está acontecendo.

---

## Exemplo 4 - Recusa por estágio (pre-PMF)

### Input

> Team describes: "We have a new productivity app. 80 users so far. 30-day retention is 8%. We've raised seed and want to invest in distribution. What channels should we use?"

### Output

```
DISTRIBUTION VERDICT: not yet diagnosed.

Your retention is 8% at 30 days. That's pre-PMF. Investing in distribution now amplifies churn - every dollar of acquisition burns 92% before any return. The result is faster runway depletion with the same product problem unresolved.

WHAT TO DO INSTEAD

1. Validate PMF first via `aspasia/measure-pmf` and `aspasia/judge-existence`. The test is whether your product passes the disappearance question - if you turned off tomorrow, would users be stuck or annoyed? If 92% of them drift away within 30 days, the answer is "they'd be neither".

2. Find the segment within your 80 users where retention is meaningfully higher (40%+). If you can isolate a sub-segment with strong retention, distribution becomes "find more like that segment". If you can't find such a segment, the work is `aspasia/shape-problem` - the problem hasn't been narrow enough yet.

3. Return for distribution diagnosis once 30-day retention is 30%+ for a defined segment. At that point we can talk about loops, motion, and channel allocation. Until then, distribution recommendations would be malpractice.

WHAT NOT TO DO
Don't follow the seed-stage temptation to "spend a bit on growth to test channels". Channels test acquisition; channels do not test retention. You'd learn that you can buy 80 more users (or 200, or 500) - none of which would meaningfully change the 8% retention number.
```

### O que essa execução fez bem

- ✅ **Recusa explícita** - não inventa diagnóstico onde não cabe.
- ✅ **Encaminhamento concreto** pra outras skills (`measure-pmf`, `judge-existence`, `shape-problem`).
- ✅ **Threshold de retorno marcado** ("once 30-day retention is 30%+ for a defined segment") - time sabe quando voltar.
- ✅ **Calls out the seed-stage temptation** - esse é o erro comum que time pre-PMF comete; explicitar reduce risk.
