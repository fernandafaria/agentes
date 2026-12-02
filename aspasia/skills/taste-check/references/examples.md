# Exemplos anotados - taste-check

> Aplicações completas da skill em casos representativos.

---

## Exemplo 1 - PROUD (verdict raro mas merecido)

### Input

> Maker shares: "Just shipped the new error states across the product. Here's what they look like:
>
> 404: 'This page took a wrong turn. Want to head [home] or [search]?'
> 500: 'Something on our side broke. We're notified. While we fix it, [retry] or [contact us].'
> Empty inbox: 'No conversations yet. Forward an email to your @inbox alias to start.'
> Permission denied: 'You don't have access to this. Ask [admin name] or [request access].'"
>
> Maker intent: "Make errors not feel like errors. Each one tells the user what to do next."

### Output

```
TASTE_VERDICT: PROUD

ARTICULATION OF JUDGMENT
This work is making errors function as utilities - each error state is treating the user as someone with a current task who needs to keep moving, not as someone who failed. Reading matches stated intent.

WHAT'S WORKING
- The 404 copy "This page took a wrong turn" - the verb is on the page, not on the user. Removes blame, keeps action.
- The 500 includes "We're notified" - closes the loop on the user's anxiety about whether anyone knows. One small chosen detail.
- Permission denied names the actual admin and offers "request access". Specific, not generic.
- Empty state for inbox includes the path to populate it (forward to alias). Empty states usually fail at this - this one chose to teach.

WHAT'S OFF
- (Nothing specific surfaced.)

WHAT YOU'D NEED TO BE PROUD
This is proud. Ship it. Don't add another round.

REFUSALS / DEFEND OR REMOVE
- The 500 "[retry] or [contact us]" - keep "retry"; consider whether "contact us" is leftover (most users won't email about a 500). Defend or remove this in a future pass; not a blocker for this ship.
```

### O que essa execução fez bem

- ✅ **Não inflou caretas pra performar critique.** Verdict é PROUD; "WHAT'S OFF" foi honestamente vazio.
- ✅ **Each WORKING item is articulated** com razão estrutural - não "looks good".
- ✅ **Quotes literais** ("This page took a wrong turn", "We're notified") - não paráfrase.
- ✅ **Reading vs intent: bate.** Reportou explicitamente.
- ✅ **PROUD não é gratuito.** Próxima vez que esse maker mostrar trabalho, sabe o que era PROUD.

---

## Exemplo 2 - WORK_TO_DO (caso comum)

### Input

> Maker shares: "Hero section for new pricing page:
>
> [Headline]: Simple pricing for serious teams
> [Sub]: Start free. Scale as you grow. Cancel anytime.
> [Three tiers in cards]: Free, Pro ($29/mo), Team ($99/mo)
> [CTA below tiers]: Start your free trial - no credit card required"
>
> Maker intent: "Differentiate from Notion's pricing. We're for teams that want power without the bloat."

### Output

```
TASTE_VERDICT: WORK_TO_DO

ARTICULATION OF JUDGMENT
This reads as standard SaaS PLG pricing - the headline, the three tiers, the trial CTA, the "no credit card" reassurance. Reading does not match stated intent ("differentiate from Notion / power without bloat") - none of the elements present say either of those things.

WHAT'S WORKING
- Three tiers (not five). Restraint chosen. Most pricing pages add tiers until they have one for every objection; this one stayed at three.

WHAT'S OFF
- Headline "Simple pricing for serious teams": "Simple pricing" is the same opening every PLG SaaS uses. "Serious teams" is unowned - what's a serious team? The headline does not articulate the intent ("power without bloat").
- Sub "Start free. Scale as you grow. Cancel anytime.": three claims that are true of every PLG product on the market. None of them is chosen for this product's thesis.
- "no credit card required" CTA: Notion has this. Linear has this. Coda has this. This is a default; defend it as chosen or it's leftover.
- The three tier names (Free, Pro, Team) are generic. If the thesis is "power without bloat", the tier names should signal capability levels, not generic SaaS ladder.
- Tier prices ($29 / $99) bracket the same range as Notion / Coda. No POV on pricing - followed the category default.

WHAT YOU'D NEED TO BE PROUD
The thesis "power without bloat" is not present in the pricing page. Concrete next move: rewrite the headline + sub to say what makes this NOT-Notion. The "power without bloat" cuts a real tradeoff - tools too lightweight (Trello) vs too heavy (Notion). Pricing page should name that wedge explicitly. Tier names should follow.

REFUSALS / DEFEND OR REMOVE
- "no credit card required": defend as chosen if your audience is risk-averse (e.g., enterprise procurement). Remove if your thesis is "power users won't be slowed by a credit card".
- Three tiers: defend (currently working). Don't add a fourth.
- $29 / $99 prices: defend if you tested willingness-to-pay; otherwise these are the category default. Need a price thesis, not just a number.
```

### O que essa execução fez bem

- ✅ **Reading ≠ intent caught early.** Maker thinks page is about "differentiation"; reading shows it's standard PLG. That divergence IS the headline finding.
- ✅ **Each "off" item has a structural reason** - not "feels generic", but "is the same opening as N other products".
- ✅ **WHAT YOU'D NEED IS CONCRETE** - rewrite the headline + sub to name the "power without bloat" wedge. Actionable in hours, not weeks.
- ✅ **Refusals section forces defense or removal** - no decoration sitting in.
- ✅ **Did NOT** add "consider also showing testimonials!" - that's `prioritize-with-rigor` territory. Stayed in scope.

---

## Exemplo 3 - SHOULDNT_SHIP (raro mas inegociável)

### Input

> Maker shares: "Demo video script for our new AI feature:
>
> [Voiceover]: Meet [Product]. Powered by AI, [Product] understands your context, learns your preferences, and helps you get more done. Whether you're managing your team, planning your week, or building your business, [Product] is your intelligent assistant. With [Product], the future of work is here. Try it today."
>
> Maker intent: "Show the product's intelligence. Make people excited about AI features."

### Output

```
TASTE_VERDICT: SHOULDNT_SHIP

ARTICULATION OF JUDGMENT
I cannot articulate what this work is trying to say in one sentence beyond "we have an AI product". Reading the script: it could be the script of any of 200 AI products launched in the last 12 months. There is no chosen element - every line is the average AI marketing voice.

WHAT'S WORKING
- (Nothing specific surfaced.)

WHAT'S OFF
- "Meet [Product]. Powered by AI": "Powered by AI" is decoration, not differentiation. Per the AI engineering literature, AI components are the same across products - what AI does specifically is the differentiator. This script doesn't say what AI does specifically.
- "understands your context, learns your preferences, helps you get more done": three vague capabilities that every AI product claims. None is concrete enough to be argued with.
- "Whether you're managing your team, planning your week, or building your business": serving everyone. No chosen audience. The wedge is missing.
- "intelligent assistant": category-default phrase. Adds no information.
- "the future of work is here": cliché. Has been the closing line of every productivity tool since 2015.
- "Try it today": the same CTA every product uses.

WHAT YOU'D NEED TO BE PROUD
This is not a polish problem. It's a thesis problem. Before another iteration, the team needs to answer in one sentence: "what does our AI do that the same model in someone else's product wouldn't?" If the answer is "we trained on industry-specific data" or "we have UX no one else has" or "our agent fails differently when wrong", that's the script. Until that thesis exists, the next iteration will be more generic AI marketing.

The next conversation isn't with the writer of the script. It's with the product team about what makes this product distinct, articulated specifically.

REFUSALS / DEFEND OR REMOVE
- "Powered by AI": remove. Not differentiation.
- Three capabilities listed: defend each individually with what the AI does specifically (a concrete user task, before/after time, before/after error rate). Or remove.
- "intelligent assistant": remove unless it's a chosen category positioning. Currently leftover from default AI vocabulary.
- "the future of work is here": remove. Cliché.
```

### O que essa execução fez bem

- ✅ **Não soft-landed.** WORK_TO_DO seria mentira - não há tese articulável.
- ✅ **WHAT'S WORKING vazio.** Honesto. Inventar item working seria corromper a skill.
- ✅ **WHAT YOU'D NEED IS NOT "ITERATE".** É "have the thesis conversation first". Different next move.
- ✅ **Specific elements named** - "Powered by AI", "intelligent assistant", "the future of work is here" - quotes literais.
- ✅ **The structural reason** for each finding (decoration, no chosen audience, cliché, etc.).
- ✅ **Last paragraph escalates** - the next conversation is not with the writer; it's a different conversation.

---

## Exemplo 4 - Recusa por contexto insuficiente

### Input

> Maker shares: "Critique this UI."
> [Attached: a single screenshot of a settings page with no description of what the user is doing or where this fits in the product.]

### Output

```
TASTE_VERDICT: I can't taste-check this without more context.

ARTICULATION OF JUDGMENT
A single settings screen, removed from product context, doesn't give me enough to taste-check. Settings pages are particularly load-bearing in their relationship to the rest of the product - what's surfaced here as a setting depends on what's surfaced as a feature, what's surfaced as a default, and what's surfaced as a power-user toggle.

WHAT I'D NEED
1. The 2-3 most adjacent screens in the user's flow - where do they land before/after settings?
2. The 1-2 user tasks this settings page exists to support. If it exists for "general configuration", that's a clue settings is over-loaded.
3. Whether this is a v1 ship or a refactor of existing settings.

WHAT I CAN OBSERVE FROM THIS ALONE
- The 14 toggles on this page have equal visual weight. Either they all matter the same (unlikely) or hierarchy hasn't been chosen.
- The labels read like database column names ("enable_notifications_email") rather than user vocabulary ("Get an email when..."). Suggests labels weren't translated for the surface.

But these are partial. Full taste-check needs the context above.
```

### O que essa execução fez bem

- ✅ **Recusou explicitamente** em vez de critique fictício.
- ✅ **Articulou o que falta** - não "I need more info", mas "I need 2-3 adjacent screens, 1-2 user tasks, version context".
- ✅ **Continued com partial reading** - observou o que dá pra observar, marcando como parcial.
- ✅ **Não pretendeu** ter context. Honesto sobre o limite.
