# Exemplos anotados - craft-positioning

> Exemplos de positioning real (anonimizados ou públicos) com aplicação completa da skill.

---

## Exemplo 2 - Linear (sub-segment + attribute lead)

### Contexto

Linear enters issue tracking market dominated by Jira. Choosing positioning.

### Aplicação resumida

#### Layer 1

```
Reference set:
- Jira (incumbent, categoria)
- Asana, Trello (adjacent project management)
- GitHub Issues (lightweight, dev-only)
- Notion (used as fallback by some teams)

Unique attributes (passed filters):
- Performance: keyboard-first, sub-100ms response - feels native
- Opinion: enforces specific workflow (cycles, projects) vs. Jira's flexibility
- Design: feels designed by software engineers for software engineers

Value chain:
"Sub-100ms" → engineer doesn't break flow → fewer context switches → 
more shipped per cycle → engineering velocity higher → company velocity higher
```

#### Layer 2 (3 variants)

**Variant A - Conservative**
- Frame 2: "Issue tracker for engineering-led startups"
- Reference set: Jira (slow, complex), GitHub Issues (too lightweight)

**Variant B - Aggressive**
- Frame 3: "New category: Engineering Linear System (ELS)" 
- POV: "Engineering organizations need a system, not a database"

**Variant C - Attribute-led (recommended in real life)**
- Frame 1 with attribute pivot: "The issue tracker that's actually fast"
- Anchor: performance as differentiator

#### Recommendation in this case

Linear chose something **between** Variant A and Variant C in real life - sub-segment (engineering-led startups) + attribute-led (speed as the loud claim). This kind of hybrid is fine; the skill produces 3 variants but the human can synthesize across them.

The skill's recommendation here would have been:

```
RECOMMENDED: Hybrid of Variant A + Variant C

WHY:
The performance attribute ("sub-100ms") is dramatically stronger than 
other unique attributes - it's the one customers describe unprompted. 
That justifies attribute-led messaging (Variant C). But the customer 
profile (engineering-led startups) is specific enough to anchor a 
sub-segment frame (Variant A) without diluting the attribute claim.

Use Variant A as positioning architecture (who, what category, what 
sub-segment), Variant C as the loud claim (the headline, the demo 
opening).
```

---

## Exemplo 3 - A skill emitindo warning (atributos fracos)

### Contexto

Time vem com proposta:

> "Posiciona nosso novo product management tool. É AI-powered, mais rápido que Linear, com melhor UI."

### Aplicação da skill

#### Layer 1 - Truth (forçando)

```
Reference set (forced - initial response was "Linear, Asana"):
- Skill insiste: "What was your first 10 customers using before you?"
- Real answer: "Honestly, half were using Linear. Other half were using 
  Notion + Slack."

Unique attributes - FILTERED:
- "AI-powered" → REJECTED (substrate, not attribute. What does AI do specifically?)
- "Faster than Linear" → REJECTED (no benchmark, no mechanism)
- "Better UI" → REJECTED (subjective, not defensible)
- Asking again: "What does the AI do that customers notice?"
- "It auto-prioritizes tickets based on team velocity"
- → REJECTED (Linear is doing this; Shortcut is doing this; Productboard is 
   doing this)

Result: NO unique attribute survived the 3 filters.
```

#### Skill response - emits warning + still produces variants

```
⚠️ HONEST NOTE:
The unique attributes here didn't survive the filters (provable + specific 
+ defensible). The "AI-powered" angle is generic - auto-prioritization is 
already done by Linear, Shortcut, and Productboard. "Faster" and "better UI" 
have no specific mechanism to justify.

I'm producing 3 positioning variants below, but you should know: the 
positioning is built on aspirational ground. The product, not the messaging, 
is the issue. Before rolling out externally, consider running 
`judge-existence` to press on whether this product has differentiation 
it needs - or if it's a feature inside a broader tool.

Specifically: positioning won't make Linear customers switch. Better 
positioning of a me-too product extends time-to-failure; it doesn't change 
the outcome.

[3 variants follow, but each variant flagged with the limitation]
```

---

## Exemplo 4 - Variant B (Aggressive) honestly recommended

### Contexto

Time vem com tool pra "deal flow signals para VC associates":

> "We track public signals (changelogs, hiring, pricing) and synthesize weekly digests for VC associates."

### Layer 1 - Truth

```
Reference set:
- Affinity (CRM, not signal-tracking)
- Crunchbase / Pitchbook (dataset, not workflow)
- Manual: Slack channels, email digests, Twitter
- Junior associate doing it themselves

Unique attributes (passed filters):
- VC-specific signal taxonomy (fund-stage logic, deal-flow vocabulary)
- Weekly digest format optimized for VC partner meetings
- Connections to portfolio company tracking

Value chain:
"VC-native taxonomy" → associate spends 30 min/week vs. 5 hrs/week → 
deal flow coverage doubles → fund identifies more opportunities → 
fund returns higher
```

### Layer 2 - Frame

#### Variant A (Conservative)
- Frame 2: "Competitive intelligence for VC associates"
- Reference: Klue, Kompyte (existing CI tools, but B2B SaaS-focused)

#### Variant B (Aggressive - recommended)
- Frame 3: "New category - VC deal-flow intelligence"
- POV: "Deal flow tracking shouldn't be a generic CI tool with VC tags. It should be a tool built around how VCs actually work."
- Manifesto exists: time pode escrever 1 parágrafo claro

#### Variant C (Attribute-led)
- Frame 1: "The CI tool with VC-native taxonomy"
- Attribute pivot: signal taxonomy as the differentiator

### Recommendation

```
RECOMMENDED: Variant B (Aggressive - new category)

WHY:
This is rare - most "category creation" recommendations should be rejected, 
but here three signals support it:
(1) Customers explicitly say "I don't know what to compare you to - you're 
    not Klue, you're not Affinity" - that's the cardinal sign of category fit
(2) The team can write a 1-paragraph manifesto for the category 
    ("Deal flow intelligence isn't competitive intelligence with VC tags...")
(3) The mechanism is structurally different - the signal taxonomy isn't a 
    feature, it's the architecture. Klue would have to rebuild from scratch.

Variants A and C work but undercount the moat. If you have a 76% category 
king position available and you instead position as "CI tool with VC tags", 
you're leaving market cap on the table.

TRADE-OFFS YOU ACCEPT:
- You accept slower initial adoption (educating the market on "deal flow 
  intelligence" as distinct from CI)
- You accept pressure to dilute the category as you grow (resist this)
- You accept that competitors will copy the language and try to claim the 
  category - be the one with the manifesto first

WHAT TO TEST WITH CUSTOMERS BEFORE COMMITTING:
- Show 10 VC associates the manifesto. Do they say "yes, exactly" or 
  "isn't that just Klue"? If majority say "exactly", you have category fit.
- Test: when associates describe the product to colleagues, do they use 
  the new category language unprompted? If yes, category is taking root.
- Test: do GPs (decision-makers) understand the category, or only associates? 
  If only associates, GTM motion will struggle.

WHAT SIGNAL WOULD MAKE YOU SWITCH:
- If customers consistently say "this is just better Klue", switch to 
  Variant C (attribute-led inside CI category) - the market wasn't ready 
  for new category, but the attribute is real.
- If GPs don't understand the category but associates do, you might need 
  hybrid: Variant B for associates (users), Variant C for partners (buyers).
```

---

## Patterns de uso

Os 4 exemplos cobrem os principais arquétipos:

1. **Help Scout** - sub-segment win, conservador é certo
2. **Linear** - hybrid de sub-segment + attribute-led
3. **PM tool genérico** - warning explícito, atributos fracos
4. **VC deal-flow** - category creation justificada (rara)

Skill aprende padrão: **default conservador, agressivo só com evidência**, e **honestidade quando o produto é fraco**.
