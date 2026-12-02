# Método - synthesize-jtbd-research

> Como a lente primária (Investigador de Jobs) traduz em sequência operacional. Para o autor humano que mantém a skill.

---

## Sequência operacional

A skill processa o corpus em quatro passes. Cada passe tem um propósito específico e uma lente operacional.

### Passe 1 - Reconstrução por entrevista

**Lente:** Investigador de Jobs (timeline forçada + 4 forças)

Para cada entrevista no input, reconstruir:

1. **Timeline** - quando começou o struggling moment? "Why was today the day?" tem resposta?
2. **Push** - o que parou de funcionar?
3. **Pull** - o que atraiu pra solução nova?
4. **Anxiety** - o que fez hesitar?
5. **Habit** - o que continuou fazendo apesar do problema?
6. **Reference set real** - o que considerou? (planilha, email, pessoa, "doing nothing", competidor SaaS)
7. **Energy spent** - quanto esforço gastou antes de encontrar a solução?
8. **Hire / fire** - o que o produto está sendo "contratado" pra fazer? O que está sendo "demitido"?

**Sinal de quebra:** entrevista sem timeline = sem causalidade = baixa confiança. Marcar explicitamente. Não inventar timeline ausente.

**Sinal de saúde:** ≥4 das 5 forças mapeadas + reference set real (não G2-shaped) + energy spent narrável.

---

### Passe 2 - Cluster cross-interview

**Lente:** Investigador de Jobs (recusa de persona, busca por demand-side patterns)

Após reconstrução individual, olhar todas as entrevistas lado a lado em **4 buckets distintos**:

#### Themes (convergent)

Padrão que aparece em ≥3 entrevistas com **moments concretos** (não generic).

- ✅ "Three of seven described the same struggling moment in week two of onboarding"
- ❌ "Most users want it to be faster"

Confidence:
- **High:** ≥3 entrevistas + moments concretos + energy spent
- **Medium:** 2-3 entrevistas, ou 3+ mas vague
- **Low:** 1-2 entrevistas, ou ≥3 mas sem mecanismo claro

#### Contradictions

Duas ou mais entrevistas dizendo coisas opostas sobre a mesma dimensão.

A skill **não pode** resolver. A skill **tem que preservar** as duas pontas com audit trail. O time decide qual lado servir.

Anti-pattern central: "*depends on*" - se a skill colapsa "depende do tipo de cliente", ela matou o sinal de segmentação. Erro grave.

#### JTBD signals

Forças individuais (push, pull, anxiety, habit) ou struggling moments que são **load-bearing** - explicam a causalidade da decisão.

Diferentes de themes:
- Theme = padrão de preferência
- JTBD signal = mecanismo causal

Ex: "Push: ferramenta atual não roteava pra time certo, gerando 4-6h de atraso por ticket" é JTBD signal. "Users prefer fast routing" é theme - e theme fraco.

#### Dissent

1-2 entrevistas que contradizem majority **mas com coerência**.

Distinguir dissent de noise:
- **Dissent:** push claro, reference set real, energy. → Preservar.
- **Noise:** "I just didn't like it" sem substância. → Não preservar como dissent. Pode ir em "what corpus cannot claim".

---

### Passe 3 - Audit trail enforcement

**Lente:** Investigador de Jobs (causalidade verificável)

Cada finding precisa de:
- ≥1 `(interview_id, quote)` pair
- Quote literal (não paráfrase) - entre aspas
- Quote do **cliente**, não do entrevistador

Se não tem quote literal pra um claim, o claim não vai. Sem exceção.

**Anti-pattern:** "based on the corpus" sem cita específica. Skill que faz isso está produzindo deck, não synthesis.

---

### Passe 4 - Synthesis note + recusas explícitas

**Lente:** Investigador de Jobs (recusa de overclaim)

A skill termina com:

1. **Synthesis note** (1-3 frases) - o que esse corpus é e não é. O que recusou produzir e por quê.
2. **What this corpus cannot claim** - lista explícita de perguntas que o corpus não responde.

Exemplos de recusas legítimas:
- "Pricing sensitivity - no interview discussed dollars."
- "Buyer vs. user split - all interviews were with end users."
- "Long-term retention - interviews captured switching moment but not 6-month outcome."

Recusas tornam a synthesis honesta. O time sabe o que precisa investigar a seguir.

---

## Quando aplicar / pular cada passe

A sequência é robusta - passes 1 e 4 são sempre obrigatórios. Passes 2 e 3 podem ser modulados:

| Sinal detectado no corpus | Modulação |
|---|---|
| < 3 interviews | Pular passe 2 (sem surface de cluster). Retornar reconstruções individuais + synthesis note dizendo "below cluster threshold". |
| Maioria das entrevistas é survey/NPS | Retornar **uma** finding: "insufficient narrative content; collect transcripts". Sem cluster, sem JTBD, sem nada. |
| Corpus enviesado (ex: só usuários satisfeitos) | Continuar mas **sinalizar viés** no synthesis note. Ex: "all interviews were with active customers; churned voices absent." |
| Entrevistas com transcripts longos (>2k tokens cada) | Reconstrução por entrevista pode demorar. Time-box em 7-10 interviews por sessão. |

---

## Saídas possíveis

### Synthesis full

Quando corpus tem ≥3 entrevistas com narrativa, todas as forças mapeadas, e cluster cross-interview encontra padrão:

- Synthesis note
- Themes (≥1)
- Contradictions (0+)
- JTBD signals (≥1)
- Dissent (0-2)
- What corpus cannot claim

### Synthesis parcial

Quando corpus tem material mas é fraco em uma dimensão:

- Synthesis note explicando a fraqueza
- O que sobreviveu (themes ou JTBD signals)
- "Cannot claim" com mais peso

### Refusal

Quando corpus é insuficiente (ex: só surveys, ou <3 entrevistas, ou todas vagas):

- Synthesis note **só** - explicando por que a skill recusou sintetizar
- Lista do que falta no corpus pra próxima sessão

Refusal é resposta válida. Skill que produz finding vazio pra "fazer entrega" está falhando.

---

## Tempo esperado

- Passe 1 (reconstrução por entrevista): ~2-4 minutos por entrevista
- Passe 2 (cluster): ~5-8 minutos pro corpus inteiro
- Passe 3 (audit trail): ~1-2 minutos (re-check)
- Passe 4 (synthesis note): ~2 minutos

Corpus de 7 entrevistas: ~25-40 minutos de wall-clock real. Em LLM, mais rápido - mas não pular passes pra ser rápido. Pular = synthesis vazia.

---

## Anti-pattern: applying mechanically without dropout

A skill **não** processa as 7 entrevistas mecanicamente. Se passe 1 já mostrou que 4 das 7 entrevistas não têm timeline (sem causalidade), passe 2 não pode incluir as 4 como evidence - só como audit trail de baixa confiança.

Skill saudável **dropa entrevistas** quando elas não merecem peso - e diz por quê no synthesis note.

---

## O que esta skill **não** faz (delegado a outras skills)

- Não cria opportunity-solution tree → essa é `shape-problem` (single-customer depth) ou skill `prioritize-with-rigor` (downstream)
- Não decide qual lado da contradiction servir → essa é `craft-positioning` (com input desta skill)
- Não valida hipótese → essa é `assumption-map` (a skill desenha o que precisa testar)
- Não faz interview hygiene check (entrevistador induziu resposta?) → no roadmap, futura skill ancorada em a abordagem The Mom Test (Mom Test)

A skill é **um passo na cadeia** - não a cadeia inteira.
