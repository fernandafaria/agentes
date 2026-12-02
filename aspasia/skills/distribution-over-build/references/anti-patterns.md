# Anti-patterns - distribution-over-build

> Modos comuns de skill falhar - virar consultoria genérica, recomendação de PLG por dogma, ou diagnóstico de campaign-by-campaign. Cada anti-pattern é nomeado, com remédio.

---

## Anti-pattern 1: Channel-first recommendation

**Exemplo:** Skill abre com "Recommend investing in SEO and LinkedIn ads. Build a content strategy and optimize the funnel."

**Por que é anti-pattern:** Channels sem loop é vazamento. A skill pulou o passo 2 (loop diagnosis) e foi direto pro passe 4. Se loop é absent, ads/SEO viram leak.

**Como corrigir:** Começa com **"where's the loop?"**. Channel allocation depende do loop e da motion. Sem o loop nomeado, channel é spray.

```
❌ "Recommendation: invest in SEO, LinkedIn ads, content marketing."

✅ "DISTRIBUTION VERDICT: BUILD_LOOP

LOOP DIAGNOSIS: Loop type: none. The team described 'we run ads + post on LinkedIn'. None of these is a loop - they're acquisition pumps. Without a loop, ad budget is operating cost, not investment.

Recommendation: build a loop into the product before scaling channels."
```

---

## Anti-pattern 2: PLG dogma

**Exemplo:** Skill recomenda PLG independente do produto/audiência/stage. "Adopt product-led growth - every modern company should be PLG."

**Por que é anti-pattern:** Going full PLG isn't for everyone. Some products need sales-led. Some need hybrid. PLG-as-default ignora fit. Time aplica e queima - porque produto enterprise com $200k ACV não converte via free trial.

**Como corrigir:** Sales-led é legítimo. Quando os fatores indicam (ACV alta, buying committee complexo, produto requer setup), recomenda sales-led com confiança.

```
❌ "Adopt PLG. Every modern company should be PLG."

✅ "MOTION FIT: sales-led
WHY: Your ACV is $250k+, deals require security review + integration with 3+ legacy systems, and the buying committee is 6+ stakeholders. PLG would require a self-serve flow that proves value in <5 minutes - your product can't do that, by design. Sales-led is the right motion. Don't apologize for it."
```

---

## Anti-pattern 3: "Optimize the funnel" generic

**Exemplo:** Output usa frases como "optimize the funnel", "improve conversion", "drive engagement", "scale acquisition". Sem nomear o quê.

**Por que é anti-pattern:** Cada frase cobre N decisões diferentes que precisam ser tomadas. "Optimize the funnel" pode significar 50 things. Vira recomendação que não muda comportamento.

**Como corrigir:** Substitui por ação específica + ponto específico do loop.

```
❌ "Optimize the conversion funnel."

✅ "Trial signup → activation drops from 78% to 22% at the empty workspace stage. Fix: pre-populate the workspace with a sample project that demonstrates the high-value feature. Measure: % of trials that hit the activation event in session 1."
```

---

## Anti-pattern 4: Hand-raiser celebration

**Exemplo:** Time diz "we get 100 inbound leads/month - inbound is working!". Skill aprova como "ride the loop".

**Por que é anti-pattern:** Hand-raisers não escalam. "Inbound is working" sem mecanismo é evidência momentânea de demanda, não distribuição funcional. Hand-raisers vão secar; quando, time não sabe.

**Como corrigir:** Pergunta o **mecanismo** que produz hand-raisers. Sem mecanismo nomeado, esse é uma colheita do passado, não loop ativo.

```
❌ "100 hand-raisers/month is great signal. Recommend: keep the inbound machine running."

✅ "100 hand-raisers/month is signal - but signal of what mechanism? If you can't name where these inbounds come from (specific channel, specific content, specific event in the user journey), this is finite demand from a discoverable source. When the source dries up, hand-raisers stop. The diagnosis isn't 'inbound is working' - it's 'we don't know our acquisition system'. Map the source first."
```

---

## Anti-pattern 5: Campaign as distribution

**Exemplo:** Time descreve "we ran a Q3 campaign with 4 webinars, a guide download, and 8 LinkedIn posts". Skill recomenda "iterate on the campaign approach".

**Por que é anti-pattern:** Campaign é evento, distribution é sistema. Time que faz campanha por trimestre sem composto cumulativo está fazendo activation, não distribution. Cada campanha começa do zero.

**Como corrigir:** Skill aponta o problema estrutural - falta composto. Recomenda algo que **carrega valor entre periods** (UGC inventory, SEO assets que acumulam ranking, referral mechanics que compõem).

```
❌ "Iterate on the campaign approach for Q4."

✅ "WHAT TO STOP: Campaign-based growth. Each quarter resets to zero - Q3 webinars don't help Q4. Replace with a system that compounds: ungated templates that index for SEO long-term, a referral mechanic that builds inventory of advocates, or a content engine where each piece earns position permanently. Campaigns are activations, not distribution."
```

---

## Anti-pattern 6: Sales selling self-serve plans

**Exemplo:** Time tem sales motion + free tier. Sales pega leads que se cadastraram free e vende plano pago. Skill aprova como "sales accelerates self-serve conversion".

**Por que é anti-pattern:** Channel conflict. Sales sells self-serve = self-serve product stops being iterated (sales prefers human-closed deals; PMs deprioritize self-serve UX), funnel para de melhorar, sales escalation cap a usuários.

**Como corrigir:** Aponta o conflito explicitamente. Sales injeta no PQA (Product Qualified Account com criteria), não no signup self-serve.

```
❌ "Sales should follow up on every free trial signup to accelerate conversion."

✅ "WHAT TO STOP: Sales selling self-serve plans. This kills both motions. Sales prefers human deals (commission), self-serve UX stagnates (no PM pressure to improve it). Define PQA criteria - workspace + 3 active users + key feature touched. Sales injects only on PQAs. Free trial signups stay in self-serve flow."
```

---

## Anti-pattern 7: Expansion as renewal event

**Exemplo:** Time diz "we focus on expansion at QBR and contract renewal". Skill aprova.

**Por que é anti-pattern:** Expansion é product event, não calendar event. Esperar QBR é tarde. O sinal de expansion já apareceu mês 2 quando o segundo time da empresa começou a usar.

**Como corrigir:** Skill identifica o **product event** específico que sinaliza expansion-ready.

```
❌ "Time expansion conversations to QBR cycles."

✅ "EXPANSION TRIGGER: 'Second user from same email domain signs up' or 'workspace project count exceeds 5'. Both are observable in product analytics. CS should trigger expansion conversation within 7 days of either event - not at QBR. The QBR-based approach loses revenue: average lag from event to QBR is 4-6 months, and expansion velocity decays during that window."
```

---

## Anti-pattern 8: ACV/dollars as PLS incentive

**Exemplo:** PLS team tem comp plan baseado em ACV ou dollars. Skill aprova ou não chama.

**Por que é anti-pattern:** PLS team incentivized on ACV → behavior optimizes for big deals → ignores logos that should self-serve → defeats the purpose of PLS motion.

**Como corrigir:** Skill aponta que PLS é "logos, not dollars". Comp plan precisa refletir.

```
❌ "Sales team comp plan looks fine."

✅ "WHAT TO STOP: Compensating PLS team on ACV/dollars. PLS is anchored on logo acquisition - sales is the multiplier on accounts that already showed product fit. ACV-based comp incentivizes sales to ignore the small accounts (which are exactly what the self-serve flow handles) and chase big deals (which sales-led handles). The two motions get crossed, both atrophy. Switch comp to logos + per-logo MRR ramp."
```

---

## Anti-pattern 9: Champion as buyer

**Exemplo:** Sales/CS treats super-user (champion) as the budget owner; asks them about budget, expansion plans, decision timeline.

**Por que é anti-pattern:** Champion is super-user, not buyer. Asking champion about budget undermines the relationship that makes champion useful.

**Como corrigir:** Champion is leverage for **product depth and internal selling** - not a contract. Skill flags this.

```
❌ "Use champion to identify budget and accelerate procurement."

✅ "Champion is super-user. Asking 'What's your budget?' breaks the relationship - they go from advocate to wary stakeholder. Use champion to (1) demonstrate product depth in internal demos, (2) identify other teams that would benefit, (3) introduce sales to the actual buyer (often Finance/IT/CISO, not the champion themselves)."
```

---

## Anti-pattern 10: Recommend more of everything

**Exemplo:** Skill recomenda 8 things to do - SEO, LinkedIn, webinars, content, podcasts, partnerships, paid ads, conferences. No "what to stop".

**Por que é anti-pattern:** Distribution failures são quase sempre misallocation, not under-effort. Adicionar mais sem cortar nada ignora a causa real.

**Como corrigir:** Sempre nomear "WHAT TO STOP". Misallocation é o sintoma comum; explicitar alivia.

---

## Anti-pattern 11: Loop está descrita mas não nomeada

**Exemplo:** Skill diz "users invite each other" (descrição) mas não classifica como referral loop e não diagnostica strength/break.

**Por que é anti-pattern:** Sem categorização, time não sabe se loop é strong/weak/absent. Sem ponto de quebra nomeado, time não sabe o que fix.

**Como corrigir:** Loop diagnosis tem 3 fields obrigatórios: type, strength, breaking point. Sem os três, falhou.

---

## Anti-pattern 12: Pre-PMF distribution recommendation

**Exemplo:** Time tem 50 usuários, retention é 10%. Pergunta "como escalar distribution?". Skill recomenda PLG motion + 4 channels.

**Por que é anti-pattern:** Distribution antes de PMF queima capital em escala. 50 users com 10% retention = produto não pronto. Recomendar mais distribution amplifica o problema (mais users entram, mais users churnam, custo por user retido sobe).

**Como corrigir:** Skill recusa explicitamente. "Distribution diagnosis is premature. Retention 10% indicates pre-PMF. Validate PMF via `measure-pmf` and `judge-existence` first."

```
❌ "Adopt PLG. Run SEO and ads."

✅ "DISTRIBUTION VERDICT: not yet diagnosed.

Your retention is 10% at 30 days - the product is pre-PMF. Investing in distribution at this stage burns capital amplifying churn. Sequence: validate PMF first (use `measure-pmf` + `judge-existence`), then return for distribution diagnosis when retention is 30%+."
```

---

## Anti-pattern 13: Generic "build community"

**Exemplo:** Skill recomenda "build a community on Discord/Slack". No mechanism, no loop tie, no metric.

**Por que é anti-pattern:** "Community" sem mecanismo é overhead - community manager, content, moderation - sem retorno. Community que funciona para distribution é parte de um loop específico (ex: UGC discovered via community, peer support reducing churn).

**Como corrigir:** Se community é o move, especifica o loop que alimenta.

```
❌ "Build a Discord community."

✅ "Build a Discord community ONLY IF the loop is content/UGC and members publish artifacts that attract non-members. Measure: % of new signups who first encountered the product in the Discord. If you can't tie community to a loop, the cost is real and the return is invisible."
```

---

## Anti-pattern 14: AI-era skipped

**Exemplo:** Skill recomenda playbook 2018-style (SEO, ads, email) sem considerar AI-era specifics - LLM SEO (use-case pages indexed for "how do I X"), agent embedding (product output appears in AI assistants), AI-generated UGC scaling.

**Por que é anti-pattern:** Aspasia se posiciona como AI-native PM agent. Distribution skill que ignora AI-era tactics está atrás 2-3 anos do que importa.

**Como corrigir:** Quando relevante, channel allocation inclui AI-era specifics:
- LLM SEO (content that LLMs pull when answering user questions)
- Agent embedding (product output renders in ChatGPT/Claude responses)
- AI-generated UGC at scale (templates that compound via AI assistance)
- Programmatic SEO with LLM content quality

Não força - quando produto/audiência não casam, ignora. Quando casam, traz.
