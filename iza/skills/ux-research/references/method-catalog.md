# UX research method catalog (reference)

> Router for `ux-research`. Pick the **smallest** set that answers the decision frame.

## How to use

1. Write research questions as decisions-in-disguise ("Do users understand X?", "Can they complete Y under stress?")
2. Match each question to **one primary method**
3. Add **at most one** triangulation method (usually behavioral analytics or a quick usability pass)
4. If more than three methods are proposed, cut - document what was deprioritized

---

## Generative (learn what problem/need is)

| Method | Best when | Weak when | Typical n | Output |
|--------|-----------|-----------|-----------|--------|
| **Discovery interview** | Unknown jobs, vocabulary, mental models | You already have a spec to validate | 5–12 | Themes, quotes, contradictions |
| **Contextual inquiry** | Workflow embedded in environment | Remote-only product with no context | 4–8 | Sequence + artifacts observed |
| **Diary / longitudinal** | Habits, frequency, triggers over days | Need answer this week | 8–15 participants, 3–7 days | Patterns over time |
| **Concept / desirability** | Test metaphor before build | No concept to react to | 6–10 | Preference + why |
| **Ethnographic light** | B2B complex domain, physical+digital | Simple CRUD app | 3–6 deep | Rich stories, not stats |

Handoff: 5+ narrative interviews with IDs → Aspasia `synthesize-jtbd-research`.

---

## Evaluative (test a solution)

| Method | Best when | Weak when | Typical n | Output |
|--------|-----------|-----------|-----------|--------|
| **Moderated usability** | New flow, high stakes, need why | Tight timeline, stable UI | 5–8 | Task success, errors, quotes |
| **Unmoderated remote** | Scale, benchmark tasks | Subtle confusion needs probe | 10–20+ | Metrics + clips |
| **Benchmark / comparison** | Competitive or A vs B | No clear tasks | 8+ per variant | Relative performance |
| **Heuristic evaluation** | Fast expert pass before users | Substituting for users on emotion/trust | 2–3 evaluators | Severity-ranked issues |
| **Accessibility review** | Compliance + real AT use | "We'll fix a11y later" | Expert + 3–5 AT users | Blockers + user blockers |

Handoff: findings on specific screens → `taste-judge` + `design-flow` updates.

---

## Attitudinal (what people say they think)

| Method | Best when | Weak when | Typical n | Output |
|--------|-----------|-----------|-----------|--------|
| **Open survey** | Segment size, quantified attitudes | Discovery of unknown problems | 100+ for segments | Distributions |
| **Closed NPS/CSAT** | Tracking over time | Explaining why | Large | Score trend only - pair with qual |
| **Intercept / popup** | In-product moment | Intrusive on critical paths | Volume-dependent | Short verbatims |

Caution: surveys **rarely** answer "what should we build?" - flag as tracking, not generative.

---

## Behavioral (what people do)

| Method | Best when | Weak when | Typical n | Output |
|--------|-----------|-----------|-----------|--------|
| **Analytics review** | Funnel drop, feature adoption | No instrumentation | Weeks of data | Hypotheses for qual |
| **Session replay** | Reproduce confusion paths | Privacy / sampling bias | Sampled sessions | Clips + hypotheses |
| **A/B test** | Clear metric + traffic | Low traffic, ethical risk | Statistical power | Decision with guardrails |
| **Search / support logs** | Recurring language, failure modes | No logging | Corpus | Top issues |

Often **triangulation only** - pair with 5 interviews or usability.

---

## Information architecture

| Method | Best when | Weak when | Typical n | Output |
|--------|-----------|-----------|-----------|--------|
| **Open card sort** | Labeling nav from user mental model | Frozen IA | 15–30 | Clusters |
| **Closed card sort** | Validate proposed groups | No draft structure | 15–30 | Fit scores |
| **Tree test** | Findability before UI polish | No tree hypothesis | 20–50 | Success by task |

Handoff: structure → `map-system` + `design-flow`.

---

## Voice of customer (VOC)

| Method | Best when | Weak when | Typical n | Output |
|--------|-----------|-----------|-----------|--------|
| **App store / reviews** | Public product sentiment | B2B niche | Sample window | Themes |
| **Support tickets** | Operational pain at scale | No taxonomy | Time-boxed corpus | Top drivers |
| **Social / forums** | Category language, hacks | Representative sample | Curated scrape | Patterns |
| **Reclame Aqui / complaints** | BR trust breakdown | Not consumer-facing | Target company | Severity themes |

---

## Competitive / market UX

| Method | Best when | Weak when | Output |
|--------|-----------|-----------|--------|
| **Competitive teardown** | Parity questions, pattern library | Copying without job fit | Screenshot + behavior notes |
| **Landscape review** | Category conventions | Substituting for user research | Pattern matrix |

Not a substitute for testing **your** users on **your** constraints.

---

## Post-AI / synthetic

| Method | Best when | Guardrails |
|--------|-----------|------------|
| **Synthetic persona interview** | Explore question banks, train moderators | Never sole evidence for ship; label synthetic |
| **AI transcript summary** | Speed after real sessions | Human codes themes; cite quote IDs |
| **LLM survey analysis** | Large open-ended at scale | Check hallucinated themes against raw |

---

## Quick decision cheatsheet

| If the team says… | Start with… |
|-------------------|-------------|
| "We don't know the problem" | Discovery interviews OR contextual |
| "Will they understand the new nav?" | Tree test + 5 usability tasks |
| "Why is checkout dropping?" | Analytics + 5 targeted interviews |
| "Is this better than competitor?" | Benchmark tasks + heuristic |
| "Should we add AI here?" | Interviews on trust + moderated prototype |
| "We need personas" | Refuse until interviews exist → then synthesize, not persona fiction |
