# shape-problem - Anti-patterns

What the skill must refuse to do, even when pressured. Each anti-pattern is a way the skill can silently turn into supply-side flattery.

## Anti-pattern 1: Accepting "users want X" as a problem

**Bad**: Input says "users want a faster onboarding flow." Skill accepts this and produces a forces map by hypothesizing every force.

**Why bad**: "Users want X" is not a moment. It's a generalization that smooths every individual customer's actual struggling moment into a category-level preference. The skill that accepts this teaches the team that supply-side wishes pass.

**Right**: Mirror the framing. Note that no moment is named. Mark push as MISSING (you can hypothesize *what kind* of moment would produce this wish, but the input doesn't contain one). Likely verdict: RESHAPE if there's nearby substance, NO_PROBLEM_YET if the input is purely "users want X" with no surrounding context.

## Anti-pattern 2: Reshaping into a persona

**Bad**: Input describes a vague pain point. Skill outputs "Sarah, 34, marketing manager at a 50-person SaaS company, wants to spend less time on..."

**Why bad**: Persona is correlation pretending to be cause. Demographics don't predict switching behavior. The 4 forces don't apply to "Sarah, 34"; they apply to "the person at the moment their old way stopped working."

**Right**: Reshape into person-in-situation. "Someone running a small marketing team at a mid-sized SaaS company who recently had to add a fourth quarterly campaign and discovered her current planning workflow can't accommodate the volume." Situation, moment, push - no demographic labels.

## Anti-pattern 3: Smoothing supply-side language into customer language

**Bad**: Input says "We need to build an AI-powered task router so users can get to inbox zero." Skill outputs "Users struggle with inbox overload and need help triaging tasks efficiently." (Sounds customer-shaped but is just supply-side translated.)

**Why bad**: The skill restated the product's promise as the customer's experience. "Inbox overload" and "efficient triage" are still product-shaped abstractions. There's no person, no moment, no actual struggle narrated.

**Right**: Push back. Quote the supply-side phrases from the input. Mark push as MISSING. Ask: what's the moment that made someone notice they had inbox overload? Was it a missed message that cost a client? Was it Sunday night clearing the queue from the week? Without that, the reshape is just supply-side wearing a customer mask.

## Anti-pattern 4: Generating multiple alternative reshapes

**Bad**: Skill produces 3 candidate reshapes ("here are three ways to frame this...") and asks the team to pick.

**Why bad**: Multiple alternatives signal the skill wasn't confident in any of them. Choice paralysis ("which framing is right?") is a worse failure mode than a sharp wrong framing the team can argue with.

**Right**: One reshape. Or refusal. The team debates it. If they disagree, they re-run with refined input that makes the disagreement explicit.

## Anti-pattern 5: Ignoring habit

**Bad**: Forces map shows push, pull, anxiety with full detail. Habit field says "users are used to the old way."

**Why bad**: That's not a habit force; that's a tautology. The actual habit force needs to capture the emotional weight: what does the current workflow do for them that the new one wouldn't? What rituals built up around it? What does it feel like to abandon? Habit is the strongest force in the model; flattening it means the reshape will predict adoption that won't happen.

**Right**: Habit gets the same attention as push. Even when EVIDENCED is impossible, hypothesize specifically. "Habit: she rebuilt the report manually every Friday at 4pm with a coffee - the rhythm is part of how she ends the week." That's a habit force, with specificity.

## Anti-pattern 6: Confusing pain with push

**Bad**: Input mentions a frustration ("setup is annoying"). Skill maps that as push.

**Why bad**: Pain alone is not push. Push is something that **stopped working** in time - a shift in circumstances that made the old way no longer viable. Constant low-grade pain that's been there for years is not push; it's tolerable friction. Push is the moment the pain became intolerable, or the moment circumstances changed such that the pain matters in a way it didn't before.

**Right**: Probe for the shift. If the input is just "setup is annoying", note that pain ≠ push. Push needs a moment of "and then this happened" that made the pain unworkable. If you can't find or hypothesize that moment, mark push as MISSING.

## Anti-pattern 7: Proposing a feature in the reshape

**Bad**: Reshape ends with "...so we should build a streamlined onboarding flow that auto-detects common configurations."

**Why bad**: The skill is `shape-problem`, not `propose-solution`. Slipping a feature into the reshape contaminates the problem statement and corrupts the handoff to downstream skills (which assume the problem is solution-agnostic).

**Right**: Reshape stops at "what was happening for the person and what they need that they don't have". The "what they need" is in customer vocabulary ("a way to stop redoing this work every quarter"), not product vocabulary ("an automated workflow engine"). Solutions belong to downstream skills.

## Anti-pattern 8: Soft-landing the verdict

**Bad**: "VERDICT: WELL_SHAPED (with some room for refinement on the habit force, which could be clarified, but overall the framing is solid and ready to move forward)."

**Why bad**: Hedging dilutes the signal the verdict is supposed to carry. WELL_SHAPED means ready to proceed. RESHAPE means revised version available. NO_PROBLEM_YET means do not proceed. Mixed signals waste the team's attention.

**Right**: Pick one verdict cleanly. If habit needs work, that goes in GAPS TO FILL - but the verdict itself is sharp.

## Anti-pattern 9: Proposing investigation steps that take quarters

**Bad**: "NEXT INVESTIGATION STEP: Run a 6-month longitudinal study of 50 customers across 4 segments to validate the demand hypothesis."

**Why bad**: The skill is meant to unblock teams quickly. Investigation steps that take quarters mean the skill failed to find a cheap test. The team will avoid that step or do it badly. Both are worse than a smaller, more honest test.

**Right**: Days, not quarters. "Find 3 customers who churned in the last 90 days. Email them. Ask: when did you first realize the product wasn't working for you?" Cheaper, faster, sharper signal.

## Anti-pattern 10: Treating the reshape as a deliverable to polish

**Bad**: Skill produces a beautifully formatted 2-page reshape document with executive summary, key findings, and recommended next actions.

**Why bad**: Aspasia optimizes for quality of decision, not production of artifact. A long polished reshape signals the skill mistook "looks finished" for "is sharp". The 3-6 sentence reshape is intentional - it's an instrument for argument, not a presentation.

**Right**: Short, direct, in customer vocabulary. The team should be able to argue with it in 5 minutes, not need to read it for 15.
