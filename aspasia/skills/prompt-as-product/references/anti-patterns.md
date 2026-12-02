# Anti-Patterns - Prompt-as-Product Skill

---

## Anti-Pattern 1: Unversioned Prompt

**What it looks like:**
"The system prompt is in a file called `system_prompt.txt`. We update it when needed."

**Why it fails:**
An unversioned prompt is a prompt where "why does it behave this way now?" is unanswerable. When a user complains that the agent said something wrong last week, you can't reproduce last week's behavior. When an engineer changes the prompt to fix a bug, there's no record of what they changed or whether the fix worked.

In practice: teams with unversioned prompts accumulate prompt debt. The current prompt is the output of months of undocumented changes. No one knows which part does what. Removing anything feels risky because no one knows what it was added for.

**The tell:**
No version number in the prompt file or adjacent documentation. Changes described as "we updated the prompt" without specifics. No changelog.

**The fix:**
Assign a version number (major.minor.patch) before the next change. Write a changelog entry for the current state as if you were documenting a v1.0.0 release. Every subsequent change gets its own entry.

---

## Anti-Pattern 2: Iteration Without Eval

**What it looks like:**
"We changed a few words in the prompt and it seems better. Let's ship it."

**Why it fails:**
"Seems better" is not a measurement. The prompt is an optimization target with multiple objectives: constraint compliance, task accuracy, fallback behavior, edge case handling. Changing phrasing to improve one objective can degrade another without the team noticing.

Teams that iterate without eval converge on prompts optimized for the cases they remembered to test - which are almost always the happy path cases. Edge cases, constraint failures, and fallback failures accumulate until users find them.

**The tell:**
No eval suite exists. Or eval suite exists but is run manually only on some iterations. Or "eval" means "I tested it on a few cases and it looked good."

**The fix:**
No version is promoted to production without running the full eval suite. Eval results (pass rates per category) are recorded in the changelog. Any regression in pass rate from the previous version must be explicitly accepted before promotion.

---

## Anti-Pattern 3: Monolithic Prompt

**What it looks like:**
A 2000-token system prompt where role definition, task spec, constraints, examples, and fallback behavior are all mixed together in a long prose document.

**Why it fails:**
Monolithic prompts can't be debugged. When a constraint fails, you can't tell if it's because the constraint is written wrong, conflicts with an example, or is being overridden by something in the role definition. The sections are entangled.

Monolithic prompts grow because adding is easier than structuring. Every new requirement gets appended. After 6 months, the prompt is a palimpsest of every requirement and every fix, with no clear ownership of any part.

**The tell:**
No section headers in the prompt. Role definition, constraints, and examples not separated. Prompt has grown by appending rather than by deliberate design.

**The fix:**
Section headers for each anatomy component (Role, Task, Constraints, Examples, Fallback). Each section is independently reviewable. Changes to one section can be isolated and tested without touching others.

---

## Anti-Pattern 4: No Few-Shot Examples

**What it looks like:**
"The model is smart enough to understand the task from the role definition. We don't need examples."

**Why it fails:**
Zero-shot prompts rely entirely on the model's priors about what the task looks like. Those priors were trained on text from the internet - which may or may not match what you want the agent to do in your product context.

Few-shot examples are not just "training the model" in the literal sense. They are documentation of what correct output looks like. They communicate to the model (and to your team) what specific behavior you're targeting.

Prompts without examples also have no anchor for "this is what it looks like when it's done right." When behavior drifts, there's nothing to compare against.

**The tell:**
System prompt has no input/output examples. Task specification uses vague language ("be helpful," "provide a good response") because there are no examples to be specific against.

**The fix:**
At minimum 3 examples per prompt. Each example: realistic input + specific expected output + annotation of which behavior it demonstrates. Examples are reviewed when user feedback arrives to check whether they're still representative.

---

## Anti-Pattern 5: Untested Constraints

**What it looks like:**
"We have a constraint that says never mention competitor products. We're pretty confident it works."

**Why it fails:**
Constraints that aren't tested are wishful thinking. A constraint written in natural language will be honored most of the time but not all of the time. Whether "most of the time" means 95% or 70% is unknown until tested.

The failure mode is insidious: the team believes the constraint is solid because they haven't seen it fail. They haven't seen it fail because they haven't tested it. Their confidence is based on the absence of evidence, not the presence of evidence.

**The tell:**
Eval suite exists but doesn't include constraint-testing inputs. Constraints are described as "solid" or "reliable" without data on compliance rates.

**The fix:**
Every named constraint has at least one eval input that directly tests that constraint. Constraint compliance rate is tracked separately from general pass rate. Any constraint with compliance rate below 100% is flagged as broken - not "mostly working" - and the version is not promoted until the constraint holds.

---

## Anti-Pattern 6: No Failure Mode Documentation

**What it looks like:**
"We'll deal with failure cases as they come up. We don't know how it will fail yet."

**Why it fails:**
Teams that wait for failure cases to arrive in production have no plan when they do. "We'll deal with it when it comes up" means users experience the failure before the team has a mitigation.

More importantly: failure modes can almost always be anticipated before shipping. For every constraint, you can imagine the inputs that would stress-test it. For every edge case in the task specification, you can imagine the inputs that would surface it. Pre-shipping failure mode documentation isn't prediction - it's structured imagination.

**The tell:**
No failure mode catalog exists before launch. "We don't know how it will fail" is treated as a reason to skip documentation rather than a reason to do structured anticipation.

**The fix:**
Before shipping, write a failure mode catalog with at least 3 anticipated failure modes. For each: trigger, failure behavior, which eval category catches it. If a failure mode isn't caught by any eval category, that's the gap to close before launch.

---

## Anti-Pattern 7: Treating Prompt Changes as Config Changes

**What it looks like:**
"We updated the prompt file. It's just config, not code - we don't need a PR review or a changelog."

**Why it fails:**
Prompt changes are behavior changes. A prompt change that makes the agent decline more requests is a product change with user impact. A prompt change that adjusts a constraint is an engineering decision with compliance implications. Treating these as config changes means they skip the review, testing, and documentation that code changes receive.

The practical consequence: prompt changes accumulate without oversight. The prompt drifts in undocumented directions. When a user complains, the team can't trace the behavior to a specific change because the change wasn't tracked.

**The tell:**
Prompt changes are made without PR review. No changelog. No eval run before deployment. "It's just a prompt tweak" as the justification for skipping process.

**The fix:**
Prompt changes follow the same process as code changes: version bump, changelog entry, eval run, review, deployment with monitoring. The artifact may be text, but the impact is product behavior.

---

## Anti-Pattern 8: Example Staleness

**What it looks like:**
"We wrote these examples when we launched 8 months ago. They've been in the prompt since then."

**Why it fails:**
Few-shot examples reflect the world at the time they were written. As the product evolves, the user base changes, and new failure modes emerge, old examples become increasingly unrepresentative.

Stale examples teach the model to behave correctly for inputs that were common 8 months ago. They may not teach the model to behave correctly for inputs that are common now. Worse: stale examples may actively teach wrong behavior for new use cases that weren't anticipated when the examples were written.

**The tell:**
Examples haven't been reviewed or updated since initial prompt creation. No process for reviewing examples when user feedback arrives. Examples are treated as permanent once written.

**The fix:**
Quarterly review of all examples: are these still representative of actual user inputs? Does each example still demonstrate the correct behavior for the current product? When user feedback identifies new failure modes, add or update examples to address them. Track example provenance - which real user interaction does each example generalize from?
