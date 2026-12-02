# shape-problem - Examples

Three annotated examples covering the three verdicts. All examples are synthetic - they illustrate the method on plausible product scenarios without referencing real customers.

---

## Example 1 - WELL_SHAPED

### Input

> A founder reports: "I run a small consulting firm with 8 people. Last quarter, after we landed two enterprise clients, our weekly project reviews ballooned from 60 to 130 minutes. Last Friday, we ran 20 minutes over and I had to skip my standing one-on-one with my second-in-command - first time in two years. I spent that weekend trying three different tools - Notion templates, Linear's project view, and a custom spreadsheet - to figure out a faster way to surface what needed my attention without losing the team's voice. None of them worked. I'm here because someone in a Slack community said your tool might be different."

### Skill output

**Part 1 - The pressure points**

The input contains a specific person (founder of an 8-person consulting firm) in a specific moment (last Friday's review ran over, breaking a two-year ritual). The push is named directly: weekly reviews grew from 60 to 130 minutes after enterprise clients were added. The energy signal is explicit: the founder tried three alternatives over a weekend before finding the product.

No supply-side contamination detected. Vocabulary is person-shaped throughout - "standing one-on-one", "the team's voice", "first time in two years". No mention of features or technology.

**Part 2 - The four forces**

```
PUSH:    Weekly reviews crossed a duration threshold (60 → 130 min) that
         displaced an existing ritual (one-on-one with #2). The trigger
         was the two new enterprise clients, which doubled review volume.
         STATUS: EVIDENCED

PULL:    Wants to surface what needs founder attention without losing the
         team's voice - implies wanting both compression and signal
         preservation, which most "summarization" tools don't deliver.
         STATUS: EVIDENCED

ANXIETY: Switching to yet another tool after three failures over a
         weekend - fear of wasted weekend #2. Also: the team has built
         habits around the current review format; changing tools means
         retraining them.
         STATUS: HYPOTHESIS

HABIT:   Standing one-on-one with #2 (two years uninterrupted) signals
         high emotional weight on rituals. The Friday review format
         likely has similar rhythm and meaning beyond its operational
         function.
         STATUS: HYPOTHESIS

ENERGY: high - tried three named alternatives over a measurable
         timeframe (one weekend) before finding the product.
```

**Part 3 - The verdict**

```
VERDICT: WELL_SHAPED

REASONING:
The framing names a person in a situation, a specific moment in time,
an evidenced push tied to a circumstantial shift (enterprise clients →
review duration), and high energy spent looking. Pull is evidenced.
Anxiety and habit are hypothesizable from context. The team has
enough to feed into assumption-map or craft-positioning.

SHARPENED FRAMING:
A founder of a small consulting firm whose weekly project reviews crossed
a duration threshold after the business added enterprise clients, breaking
established team rituals. She is looking for a way to compress review time
while preserving the team voice that makes the format valuable. She has
already invested a full weekend trying three alternatives that didn't work.

NEXT INVESTIGATION STEP:
Find 3 other founders of services firms (5-15 people) who recently added
enterprise clients. Reconstruct their first month after the new client:
what rituals broke, what tools they tried, what they're still doing
manually. This validates whether the "added enterprise client → ritual
breakdown" pattern holds beyond this single founder, and surfaces other
forces (anxiety, habit) we hypothesized.
```

---

## Example 2 - RESHAPE

### Input

> "Our PMs say users want a faster way to share dashboards with stakeholders. We've heard this from three customers in the last quarter. We're thinking we should build a one-click export-to-PDF feature with auto-formatted titles and date stamps."

### Skill output

**Part 1 - The pressure points**

The original framing: "users want a faster way to share dashboards with stakeholders" - followed by "we should build a one-click export-to-PDF feature."

Supply-side contamination: the input jumps from a vague want ("users want a faster way") to a specific solution ("one-click export-to-PDF feature") without ever locating the moment any of the three customers experienced. We have a feature spec; we don't have a problem.

The substance that's there: three customers raised this. That's signal - three is enough to be more than coincidence. But "faster way to share" doesn't say what stopped working, with whom, or when. It could be a problem about board prep, about Slack sharing friction, about stakeholders not opening links, about email attachment policies - five different problems with five different right solutions.

Energy signal: unknowable from input. Did these three customers try to share their dashboards and fail? Did they ask for the feature unprompted? Did the PM raise it as a hypothesis? Material difference for whether this is real demand.

**Part 2 - The four forces**

```
PUSH:    Three customers mentioned sharing friction. The actual moment
         is unknown - what specifically failed when one of them tried to
         share a dashboard? Most likely: stakeholders not opening links,
         email policy blocking attachments, or context loss between
         dashboard and Slack message.
         STATUS: HYPOTHESIS

PULL:    "Faster sharing" - too vague to be useful as pull. The real pull
         is probably "I want my stakeholder to actually see the chart
         and act on it" - that's a different problem than "I want to
         share faster."
         STATUS: MISSING (input doesn't differentiate)

ANXIETY: MISSING (no information)
HABIT:   What are these three customers doing today? Screenshotting?
         Copy-pasting into Slack? Building a separate slide? Habit force
         entirely absent from input - and habit is where adoption
         resistance lives.
         STATUS: MISSING

ENERGY: unknowable - input doesn't describe behavior.
```

**Part 3 - The verdict**

```
VERDICT: RESHAPE

REASONING:
There is real signal here - three customers in a quarter mentioned this
domain. But the input is structured backwards: it leaps from a vague want
to a specific feature without locating the customer moment. The proposed
solution (one-click PDF export) might be the right answer, but you can't
know that without knowing what specifically failed when one of these
customers tried to share a dashboard. The reshape pulls back into the
problem layer.

RESHAPED PROBLEM:
Three of our customers, over the last quarter, mentioned friction in
getting a dashboard in front of someone who needs to act on it. We don't
yet know what failed for them at the moment of sharing - whether
stakeholders weren't opening links, whether attachments were blocked,
whether the dashboard lost context between their tool and the
stakeholder's tool, or whether the issue was timing (dashboard updated
but no notification). The job we'd be helping with is "get a chart in
front of someone who needs to act, in the form they'll actually use" -
which is a different problem than "export to PDF faster".

GAPS TO FILL:
- We don't have the moment-of-failure narrated for any of the three
  customers. PDF export is a hypothesis about the right solution shape,
  not an evidenced one.
- We don't know what each of them is doing today (habit), which means we
  don't know what behavior our feature would have to displace.
- We don't know how much energy they spent solving this themselves
  before raising it.

NEXT INVESTIGATION STEP:
Call those three customers. One question: "Walk me through the last time
you needed a stakeholder to see a dashboard. What happened?" Listen for
the moment, the failure, what they tried, what they're doing instead.
Come back with three reconstructed moments; then decide if PDF export
is the right shape of solution or if it's something else entirely.
```

---

## Example 3 - NO_PROBLEM_YET

### Input

> "AI coding assistants are the future. We should build an AI-powered code review tool that uses our proprietary model to detect bugs before they ship. The TAM is massive - every dev team needs this. We're targeting mid-market SaaS companies between 50-500 engineers."

### Skill output

**Part 1 - The pressure points**

Mirroring the input: "AI coding assistants are the future. We should build an AI-powered code review tool... TAM is massive... every dev team needs this... targeting mid-market SaaS 50-500 engineers."

This input contains:

- A market thesis ("AI coding assistants are the future") - not a moment
- A product specification ("AI-powered code review tool using proprietary model") - solution, not problem
- A TAM claim ("massive") - correlation, not cause
- A universality claim ("every dev team needs this") - universality is suspicious; usually means no segment is served deeply
- A demographic ("mid-market SaaS 50-500 engineers") - persona, not person in moment

Supply-side contamination: total. Every phrase describes either the market, the product, or the segment. Zero phrases describe a person, a moment, or a struggle.

Energy signal: not applicable - no person is named.

**Part 2 - The four forces**

```
PUSH:    MISSING. No moment, no person, no shift in circumstance is
         described. Cannot hypothesize a push without anything to
         hypothesize from.

PULL:    MISSING. "Every dev team needs this" is not pull; it's category
         assertion. Pull requires a specific direction a specific person
         is moving toward.

ANXIETY: MISSING. No customer named, no decision context, no risk to
         articulate.

HABIT:   MISSING. We don't know what mid-market SaaS engineering teams
         are doing today for code review (they all do something - the
         input doesn't engage with what).

ENERGY: not applicable - no customer behavior described.
```

**Part 3 - The verdict**

```
VERDICT: NO_PROBLEM_YET

REASONING:
This input is entirely supply-side. There is no person, no moment, no
struggle, no force that can be evidenced or even hypothesized with
confidence. "Every dev team needs this" is universality, not demand. TAM
is correlation, not cause. The proposed solution is fully specified
("AI-powered code review tool using proprietary model") before any
customer experience has been narrated.

The skill cannot reshape what isn't here. The team needs to find one
real engineering team that experienced a code review failure that
mattered, narrate what happened, and bring that back.

WHAT'S MISSING:
- No person in a situation. The closest is "mid-market SaaS 50-500
  engineers" - that's a demographic, not a person.
- No moment in time. Nothing stopped working for anyone.
- No habit force. We don't know what code review looks like today for
  any specific team, and habit is the strongest force.
- No energy signal. We have a market thesis, not customer behavior.
- The proposed solution preceded the problem statement, which means
  the team is solution-anchored and likely to reject reshaping toward
  problems that don't fit the planned solution.

NEXT INVESTIGATION STEP:
Find one engineering team (50-500 engineers, since that's the stated
target) that had a code review failure that cost something real in the
last 6 months - a bug that shipped, a security incident, an outage
traced to PR feedback that got missed. Sit with the engineering manager.
Reconstruct what happened: what tools were in use, what was the moment
the failure was discovered, what changed in their process after.

Come back with one reconstructed timeline. If you can find three,
better - but one real one is more useful than ten persona-based
hypotheses.
```

---

## Notes on what these examples illustrate

- **Example 1 (WELL_SHAPED)**: shows what "moment + push + energy" looks like when present. Notice that ANXIETY and HABIT are still HYPOTHESIS even though the framing is well-shaped - being well-shaped doesn't mean everything is EVIDENCED, it means there's enough to start.
- **Example 2 (RESHAPE)**: the most common verdict. The team had real signal but jumped to solution. The reshape pulls back to the job layer and names which forces are missing.
- **Example 3 (NO_PROBLEM_YET)**: the supply-side framing. The skill refuses cleanly. The investigation step is specific, names a kind of customer, and a kind of artifact (reconstructed timeline) - not just "go talk to users".

In all three cases, the skill stayed under 800 words. Length is not a quality signal here; specificity is.
