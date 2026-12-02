# shape-problem - Method

How the lens translates into operational steps the skill executes on every input.

## Inputs the skill accepts

- A stated problem ("our users want X")
- A draft PRD opening
- A proposed feature ("we should build Y")
- A founder framing ("the market needs Z")
- A short paragraph describing a customer situation
- A handoff from `judge-existence` (NEEDS_REFINEMENT verdict with "no clear problem" gap)

The skill does **not** accept full interview transcripts as input - those go to `synthesize-jtbd-research`. If the input contains a transcript, the skill extracts the framing the team derived from it (or refuses if there's no framing yet) and pressure-tests that.

## The operational sequence

### Step 1 - Mirror the input

Restate the input verbatim or near-verbatim. The point is to make the proposer hear their own framing without the skill softening it. If the framing was "users want a faster onboarding flow", the mirror is exactly that phrase, sitting alone.

This often surfaces the supply-side framing before any further work is needed.

### Step 2 - Locate the moment

Search the input for a moment in time when something changed for a specific person. You're looking for narrative containing:

- A "before" state (status quo that was working)
- A specific event or shift ("after our team grew", "when the procurement process changed", "the day the script failed")
- A "now" state where the old way doesn't work anymore

If the moment is in the input, capture it. If it's not, the skill names the absence as a finding, not as a fault - sometimes the team has the moment but didn't include it in the framing. Make it visible.

### Step 3 - Map the four forces

For the located moment (or hypothesized moment), articulate each of:

| Force | Question |
|---|---|
| **Push** | What stopped working? Why isn't the status quo viable? |
| **Pull** | What is the person moving toward? What does the better future look like in their words? |
| **Anxiety** | What makes switching scary? (Cost, learning curve, risk, reversibility) |
| **Habit** | What have they been doing instead? What's the emotional weight of changing? |

For each force, label the status:

- **EVIDENCED** - there's a concrete moment in the input that demonstrates this force
- **HYPOTHESIS** - plausible inference but not directly evidenced; the team can validate
- **MISSING** - the input gives no basis for even hypothesizing this force; flag for investigation

Habit deserves special attention. It is the strongest force and the one most often ignored. A reshape that doesn't account for habit predicts adoption that won't happen.

### Step 4 - Calibrate energy

Energy is the single best predictor of real demand. Look for signals in the input:

- **High energy** - the person tried multiple alternatives, asked others, spent measurable time, kept looking after first failures
- **Medium energy** - the person searched briefly, asked once, considered alternatives
- **Low energy** - the person clicked one link, didn't follow up, satisfied with current
- **Unknowable** - the input doesn't describe behavior at all

If energy is unknowable, the team is missing the most important demand signal. Flag this prominently.

### Step 5 - Test for supply-side contamination

Re-read the input. Count phrases that describe:

- What the product would do ("AI-powered onboarding")
- What the technology enables ("real-time sync")
- What the team would build ("a feature for X")

Count phrases that describe:

- What the customer was experiencing ("she opened the file and saw it was corrupt")
- What stopped working ("the spreadsheet broke after they crossed 10k rows")
- What the customer did about it ("she rebuilt it manually three times")

If product-shaped phrases outnumber customer-shaped phrases, the input is supply-side. Call this out specifically - quote the product-shaped phrases as evidence.

### Step 6 - Decide the verdict

Use the criteria:

- **WELL_SHAPED**: moment present + push EVIDENCED + at least 3 forces with labels + customer-shaped vocabulary dominant
- **RESHAPE**: substance is there but framing is solution/feature/preference + at least one force can be EVIDENCED or HYPOTHESIZED with confidence
- **NO_PROBLEM_YET**: no moment, no force can be evidenced or hypothesized with confidence, framing is pure supply-side

### Step 7 - Produce the reshape (when RESHAPE)

A reshaped problem statement is 3-6 sentences containing:

1. **Who** - the person as situation, not as persona ("someone running a remote team that recently grew past 10 engineers"). No demographics. No labels.
2. **When** - the moment in time. "After the team passed 10 engineers, the weekly status sync started running over 90 minutes and...""
3. **What stopped** - the push, in customer vocabulary
4. **What they tried** - energy spent, even if hypothesized
5. **The gap** - what they need that they don't have

The reshape stays in the customer's vocabulary. No product features. No solution. No "we should build X". Just what was happening for the person before any product entered the picture.

### Step 8 - Propose the next investigation step

Whatever the verdict, end with one concrete next step. Criteria:

- **Doable in days, not quarters**
- **Names a specific kind of customer** - not "users", but "people who churned in Q3" or "trial users who didn't convert" or "customers who upgraded to enterprise after starting on free"
- **Names a specific question** - not "talk to users", but "ask them when they first realized the old way wasn't working"
- **Specifies the artifact** - what comes back from the step? A reconstructed timeline? Three quotes? A struggling moment narrated?

If the skill can't propose an investigation step that cheap, the shaping isn't deep enough yet. Iterate.

## What good output looks like (structural)

```
### Part 1 - The pressure points
[Mirror of input]
[Located moment OR named absence]
[Supply-side contamination, if any, with quoted phrases]
[Energy signal]

### Part 2 - The four forces
PUSH:    [text] - STATUS: ...
PULL:    [text] - STATUS: ...
ANXIETY: [text] - STATUS: ...
HABIT:   [text] - STATUS: ...

ENERGY: [calibration] - [one sentence]

### Part 3 - The verdict
VERDICT: ...
REASONING: ...
[reshape OR sharpened framing OR what's missing]
NEXT INVESTIGATION STEP: ...
```

## Out of method (intentional)

- The skill does **not** propose product features. Ever. Even if WELL_SHAPED.
- The skill does **not** produce personas. Even if asked.
- The skill does **not** synthesize multiple interviews. That's `synthesize-jtbd-research`.
- The skill does **not** map riskiest assumptions. That's `assumption-map`.
- The skill does **not** generate alternative reshapes. One reshape, one investigation step. If the proposer wants alternatives, they re-run with refined input.
