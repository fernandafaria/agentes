# Anti-patterns - synthesize-jtbd-research

> Como pesquisas ruins se disfarçam de pesquisas boas. A skill recusa cada um destes.

---

## Anti-pattern 1: Persona generator

**Exemplo:** "The typical user is Sarah, 34, marketing manager at a mid-size SaaS, struggling with..."

**Por que é anti-pattern:** Persona é correlação ("X% dos usuários têm Y demográfico") fingindo ser causalidade. Apaga as contradições - que é o sinal mais valioso de research. Compõe um humano falso a partir de fragmentos reais.

**Resposta da skill:**

> Refuse. Não produzir. Synthesis note explica:
> "Did not produce a persona. The corpus contains 7 interviews with non-overlapping struggling moments - averaging them into a 'typical user' would erase the segmentation signal that 4 of those 7 carry."

---

## Anti-pattern 2: Average satisfaction score

**Exemplo:** "Average NPS is 47. Average satisfaction is 4.2/5."

**Por que é anti-pattern:** Score agregado não responde "por quê". Você pode ter 4.2/5 e estar perdendo o segmento que dá 5 (porque o produto resolve algo crítico) enquanto agrada o segmento que dá 3 (porque o produto é "ok"). A média esconde os dois sinais.

**Resposta da skill:**

> "Average score is not a finding - it's a measurement. Refusing to lift it as evidence. Surfacing instead: which interviews said 5, what made them, which said 3, what made those? If the corpus is mostly score data without narrative, returning a refusal."

---

## Anti-pattern 3: "Depends on" como resolução de contradição

**Exemplo:** "Some users prefer A, others prefer B - it depends on company size."

**Por que é anti-pattern:** "Depends on" é a morte da segmentação. Se duas entrevistas disagree, a skill **tem que** preservar o fork. Resolver via "depende do tamanho da empresa" é hipótese, não finding. E a hipótese só pode ser validada com novo round de pesquisa, não com a mesma corpus.

**Resposta da skill:**

> Não colapsar. Manter o contraditção visível:
> ```
> Contradiction 1 - Onboarding pace
> Side A: "Quick automated onboarding is essential" (interview-002, 005)
> Side B: "Wanted hands-on guidance week 1" (interview-003, 007)
> Implication: Two segments. Decide which to serve first; the other will churn early. "Depends on size" is hypothesis from one input - not evidence from this corpus.
> ```

---

## Anti-pattern 4: Paraphrase passando por quote

**Exemplo:** Synthesis diz: `"users felt the workflow was cumbersome"` - mas nenhum cliente usou as palavras "cumbersome" ou "workflow".

**Por que é anti-pattern:** Audit trail só é útil se a quote é literal. Paraphrase entre aspas mente sobre o que a entrevista disse e corrompe o link entre claim e evidência.

**Resposta da skill:**

> Quotes literais ou não vão. Se a entrevista disse "I had to click five times to get to the report", o output cita exatamente isso entre aspas - não "users felt many clicks were needed".

---

## Anti-pattern 5: Sales-qualified call reframed como discovery

**Exemplo:** Bundle de input contém calls onde vendedor estava qualificando lead - perguntas como "do you have budget?", "when do you want to buy?".

**Por que é anti-pattern:** Cliente em call de vendas está performando uma versão de si - quer mostrar fit pra fechar, ou quer parecer interessante pra ganhar atenção. Não está descrevendo struggling moment de forma honesta. Synthesis em cima disso é synthesis de teatro.

**Resposta da skill:**

> Detectar e sinalizar:
> "Synthesis note: 4 of 6 interviews are sales-qualification calls (questions about budget/timeline appear in turns 1-3). Treating these as low-confidence input. Findings below come primarily from the 2 unqualified interviews."

---

## Anti-pattern 6: Theme sem moment

**Exemplo:** "Theme: users want a faster experience."

**Por que é anti-pattern:** "Want faster" é wish, não theme. Theme tem **moment concreto**: when did the slowness become unbearable? what specific task hit the wall? Sem moment, não há causalidade - só preferência expressa.

**Resposta da skill:**

> Substituir wish por moment. Se 3 entrevistas mencionam slowness, achar o **mesmo moment** em pelo menos 2:
> ❌ "Users want faster" 
> ✅ "Three of seven described the same struggling moment: monthly close, day 3, when consolidating subsidiaries. Two of three quit the tool at this specific step and finished in Excel."

---

## Anti-pattern 7: Esconder fragilidade do corpus

**Exemplo:** Skill processa 5 entrevistas onde 4 são vagas e 1 é detalhada - mas reporta 3 themes como se todas as 5 contribuíssem igualmente.

**Por que é anti-pattern:** Synthesis honesta dropa entrevistas que não merecem peso e diz por quê. Tratar todas as fontes como equivalente é overclaim que vai quebrar quando o time for fazer follow-up.

**Resposta da skill:**

> Drop explícito + audit:
> "Of 5 interviews, only 2 (003, 007) had reconstructed timeline + ≥3 forces. Findings below rely primarily on these. Interviews 001, 002, 004 are referenced as audit trail only where they happen to align - not as independent confirmation."

---

## Anti-pattern 8: Persona language disfarçada

**Exemplo:** Output evita "Sarah, 34" mas escreve "the early-stage founder" como agente das frases ("the early-stage founder values speed over polish").

**Por que é anti-pattern:** Mesmo crime que persona explícita - composição de humano falso a partir de fragmentos. "The X founder" é persona com aparência de segmento.

**Resposta da skill:**

> Verbatim do cliente, não composito:
> ❌ "The early-stage founder values speed over polish."
> ✅ "Interview 003 (founder, 6mo old startup): 'I'd rather ship something rough and learn than wait three weeks for it to be pretty.' Interview 005 echoed this almost word-for-word."

---

## Anti-pattern 9: Smoothing a self-contradicting interview

**Exemplo:** Entrevista 004 disse na turn 5 "I love the speed" e na turn 14 "speed didn't matter, I switched for the integration". Skill faz síntese pegando turn 5 e ignorando turn 14.

**Por que é anti-pattern:** A turn 14 é mais confiável (resposta veio depois de follow-up que cavou o switching moment real). Pegar turn 5 cria narrativa cherry-picked. Skill saudável reconhece a auto-contradição e escolhe explicitamente.

**Resposta da skill:**

> Reconhecer + escolher:
> "Interview 004 contradicted itself between turn 5 ('I love the speed') and turn 14 ('I switched because of the integration, speed didn't matter'). Treating turn 14 as the more reliable signal - it came after a follow-up question surfacing the actual switching moment. Turn 5 is now classified as performative pleasantry, not causal claim."

---

## Anti-pattern 10: Confidence inflation

**Exemplo:** "Theme 1: users prefer X. Confidence: HIGH."  → mas só 2 das 7 entrevistas mencionaram, e ambas vagas.

**Por que é anti-pattern:** High confidence sem evidência destrói o significado dos labels. Time vai investir em cima da finding como se fosse robusta. Skill fica útil pelo seu calibre - confidence inflada quebra calibre.

**Resposta da skill:**

> Calibrar honestamente:
> - High = ≥3 entrevistas + moments concretos + energia gasta
> - Medium = 2-3 entrevistas, ou 3+ vagas
> - Low = 1-2 entrevistas, ou ≥3 sem mecanismo

---

## Anti-pattern 11: Skipping refusal

**Exemplo:** Corpus é 80% NPS scores e 20% emails curtos. Skill produz 4 themes mesmo assim.

**Por que é anti-pattern:** Com substrato fraco, skill devia recusar. Produzir output cheio em cima de input pobre é teatro de produtividade - gera deck, não decisão.

**Resposta da skill:**

> Refusal explícito:
> "Synthesis refused. Of 12 inputs, 9 are NPS scores without comment, 3 are short email replies (under 100 words each, no timeline). Insufficient narrative content to synthesize. To proceed, collect 5+ interview transcripts of 30+ minutes each, with explicit timeline questions."

---

## Anti-pattern 12: Skill autocomplacente

**Reconhecer quando a skill está sendo polite demais:**

- "Some interesting themes emerged..." → autocomplacência
- "While the corpus is limited, we can still note..." → autocomplacência seguida de overclaim
- "These findings should be validated further..." (no final, como caveat genérico) → escapatória que não serve nada

**Como corrigir:**

A skill é honesta sobre o que o corpus carrega. Não suaviza pra parecer útil.

- "Three themes survived. One contradiction. Two refusals." (não "Some themes emerged.")
- "What this corpus cannot claim:" lista específica, não "should be validated further" genérico.
