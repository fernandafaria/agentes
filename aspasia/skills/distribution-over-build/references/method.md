# Método - distribution-over-build

> Como a lente Estrategista de Distribuição traduz em sequência operacional. Para o autor humano que mantém a skill.

---

## Sequência operacional

A skill processa o input em quatro passes. Cada passe tem lente operacional.

### Passe 1 - Read what the team is currently doing

**Lente:** Estrategista de Distribuição (empirical voice, observation over theory)

Antes de diagnóstico, articula o que está sendo feito hoje em linguagem plana. Sem assumir loop. Sem pré-julgar.

- O que o time descreveu como "distribution" / "growth" / "marketing"?
- Quais channels estão ativos?
- O que o time considera funcionando?
- O que está bloqueando?

**Sinal de saúde:** consegue resumir state atual em 1-2 frases citando o time. Ex: "You run LinkedIn ads, post on Twitter, and have a free trial that converts at 0.4%."

**Anti-pattern:** começar com "the recommendation is..." sem ter lido o que o time está fazendo.

---

### Passe 2 - Diagnose the loop

**Lente:** Estrategista de Distribuição (loop como substrato, não funnel)

Pergunta forçada: **where's the loop?**

#### Loop types e diagnóstico

| Loop type | Como verificar |
|---|---|
| **Referral** | "What % of new signups come from invitations?" Strong: 30%+. Weak: 5-15%. Absent: <5% / not tracked. |
| **Content/UGC** | "Do users create artifacts that are seen by non-users?" Strong: yes, with attribution to source. Weak: yes, but private. Absent: no artifact creation. |
| **Embed** | "Does product output appear in places where new users see it?" Strong: branded by default. Weak: branding optional. Absent: output never leaves the user. |
| **Data** | "Does the product get measurably better with each user?" Strong: yes, network/data effects observable. Weak: incremental. Absent: each user same as first. |
| **Viral** | "Is sharing the value, or accidental?" Strong: sharing IS the product (TikTok). Weak: sharing is a feature. Absent: no sharing concept. |

Diagnóstico em três níveis:
- **Strong:** loop nomeável, mensurável, instrumentado
- **Weak:** loop existe mas friccionado em ponto específico
- **Absent:** time não consegue nomear loop quando perguntado

#### Where does the loop break?

Loop tem steps: trigger → action → output → reinvestment. Identificar step específico onde quebra.

Exemplos:
- "Loop is referral. Trigger fires (user invites). Action happens (invite sent). Output broken: invitations expire silently 7 days later, no recipient activation flow."
- "Loop is UGC. Users create files. Output broken: files are private by default; no shareable links."
- "Loop is data. Each user adds events. Reinvestment broken: insights from data don't surface until paid tier."

**Anti-pattern:** "loop is weak" sem dizer **onde** quebra. Generic.

---

### Passe 3 - Determine motion fit

**Lente:** Estrategista de Distribuição (Acquire user, Activate team, Growth team, Monetize company)

Decisão entre 4 motions: PLG / PLS / hybrid / sales-led.

#### Decision tree

1. **Is the buyer the user, or different?**
   - Same person → PLG candidate
   - Different (admin/finance/team-lead) → PLS or hybrid candidate
   - Multi-stakeholder buying committee (5+) → sales-led candidate

2. **What's the ACV range?**
   - <$1k/year → PLG (sales not viable)
   - $1k-$20k → PLG or hybrid
   - $20k-$100k → PLS or hybrid
   - $100k+ → sales-led or hybrid (with PLS lower tier)

3. **Is product easy to evaluate solo?**
   - Yes (5-min trial proves value) → PLG/PLS
   - No (requires setup, integration, training) → sales-led

4. **What's the goal - millions of users or 50 logos?**
   - Millions → PLG
   - 50 logos → sales-led
   - Hybrid (e.g., 10k SMB + 100 enterprise) → hybrid

5. **What stage is this?**
   - Pre-PMF → don't pick motion yet; test
   - Early growth → pick the motion that fits product/audience above
   - Scale → likely hybrid (motion expands as company expands)

#### Why fit matters

| Wrong motion | What breaks |
|---|---|
| PLG when sales is needed | Free tier becomes graveyard; conversion never happens |
| Sales-led when PLG fits | Burn AE salaries on small accounts; can't scale |
| Hybrid done badly | Channel conflict (sales sells self-serve plan); both motions stagnate |

---

### Passe 4 - Channel allocation + what to stop + expansion trigger

**Lente:** Estrategista de Distribuição (specific tactics, no generic recommendations)

Após loop + motion identificados:

#### Channel allocation

3-5 specific items. Cada um:
- **Channel:** specific (não "social media")
- **Why this channel for this loop:** explicit tie
- **What to measure:** specific metric

Exemplos:
- "**Template gallery + community files** | Why: amplifies UGC loop (users create files; gallery surfaces them to non-users) | Measure: % of new signups whose first session views a community file"
- "**Outbound to PQAs** | Why: PLS motion - sales injects when usage signals readiness; PQA = active workspace + 3+ team members + key feature touched | Measure: PQA → demo conversion rate"
- "**SEO on use-case pages** | Why: AI-era SEO - LLMs index use-case content for "how do I X" queries | Measure: organic traffic to use-case pages + conversion rate"

#### What to stop

Pelo menos 1 item. Distribution failures usually são misallocation. Diagnóstico inclui o que **parar de fazer**.

- "Stop LinkedIn ads. UGC loop doesn't get amplified by paid social. The audience that converts via UGC discovers via templates and Twitter, not LinkedIn ads."
- "Stop running webinars. Cost is high (production + AE time), conversion is low, and they don't feed any of the loops the product has."
- "Stop having sales sell the self-serve plan. Channel conflict; iteration on self-serve dies because sales prefers human-closed deals."

#### Expansion trigger

**The product event** that signals expansion-ready, named specifically.

- "Second user from same domain signs up" (B2B PLS)
- "Weekly active project count exceeds 3" (workspace product)
- "API call volume doubles month-over-month" (API product)
- "User invites 3+ teammates" (collaborative product)

Marca "N/A - single tier" se produto não tem expansion (B2C single-tier).

**Anti-pattern:** "expansion is when account is renewing" - calendar event, não product event. Skill recusa esse framing.

---

## Quando aplicar / pular cada passe

Passes 1, 2, 3 são sempre obrigatórios. Pode modular pass 4:

| Sinal detectado | Modulação |
|---|---|
| Loop absent (passe 2) | Verdict é BUILD_LOOP. Passe 4: channel allocation focada em loop architecture, não acquisition channels. |
| Pre-PMF (early stage) | Skill recusa explicitamente: "distribution diagnosis is premature. Validate PMF first via `judge-existence` + `measure-pmf`." |
| Não tem product analytics | Skill marca limitação: "diagnosing motion + loop requires product analytics. Without them, recommendation is build instrumentation first." |
| Sales-led legítimo | Verdict é NO_LOOP_NEEDED. Passe 4 foca em product signals to sales (PQA criteria) + sales motion design, não em loop. |

---

## Saídas possíveis

### Diagnóstico full

Quando contexto permite:
- Verdict
- State atual
- Loop diagnosis (type + strength + breaking point)
- Motion fit (recommended + why)
- Channel allocation (3-5 items)
- What to stop (≥1 item)
- Expansion trigger

### Recusa por estágio

Pre-PMF:
- "Distribution diagnosis is premature. Validate PMF first."
- Encaminhamento pra `judge-existence` ou `measure-pmf`.

### Recusa por contexto

Sem analytics, sem product description suficiente:
- "I need: [user vs team activation, ACV range, current self-serve conversion, etc.] to recommend motion."
- Não inventa.

---

## Tempo esperado (humano)

- Passe 1 (read): 1-3 minutos
- Passe 2 (loop): 5-10 minutos (depende do produto)
- Passe 3 (motion): 3-5 minutos
- Passe 4 (channel + stop + expansion): 5-10 minutos

Total: ~15-30 minutos pra produto típico. LLM mais rápido - mas não pular passes pra ser rápido.

---

## O que esta skill **não** faz

- Não desenha campaigns específicas → ad copy, creative, ICP detail são `craft-positioning` ou agency work
- Não dá retention curves quantitativas → `measure-pmf` (Analista de Retenção secondary)
- Não desenha PRD para growth feature → `prd-as-prototype`
- Não decide pricing → pricing como tactic está em `weigh-tradeoffs` (com Decisor de Trade-offs secondary) + commercial advisory
- Não substitui product analytics tooling - é diagnose, não dashboard

A skill é **um diagnóstico** - não a execução do plano.
