# Exemplos anotados - synthesize-jtbd-research

> Exemplos de aplicação completa da skill em corpora reais (anonimizados).

---

## Exemplo 1 - Synthesis full (5 entrevistas, contradição preservada)

### Bundle de input

5 entrevistas com PMs que mudaram de planilha pra ferramenta dedicada de prioritização nos últimos 6 meses.

### Reconstrução por entrevista (passe 1, resumido)

| ID | Timeline | Push | Pull | Anxiety | Habit | Reference set | Energy | Hire/fire |
|---|---|---|---|---|---|---|---|---|
| 001 (PM logística, 80 pessoas) | Q3 2025, próximo planning | Planilha quebrava ao colar Jira | "Ver tudo num lugar" | "E se time não adotar?" | Voltava pra planilha 1x/semana | Notion, Productboard, planilha | 4 trials, 12h | Hire: priorização visível. Fire: planilha mensal. |
| 002 (PM fintech, 200 pessoas) | Aug 2025, board prep | Não conseguia fazer roadmap visual em 1 vista | "Roadmap renderizado" | Migrar dados | Planilha era source-of-truth | Aha, Productboard, planilha | 6 trials, 8h | Hire: roadmap board-ready. Fire: deck manual. |
| 003 (PM marketplace, 50 pessoas) | Set 2025 | Disagreement no time sobre prioridades | "Nota visível por todos" | "Custo mensal" | Reuniões de prio recorrentes | Notion DB, Linear roadmap | 3 trials, 5h | Hire: argumentação visual. Fire: reuniões. |
| 004 (PM scale-up, 600 pessoas) | Q2 2025 | RICE em planilha não escalava | "Score automático" | Setup time | Process maduro em planilha | Productboard, Aha, planilha | 2 trials, 20h | Hire: escala de RICE. Fire: planilha colab quebrada. |
| 005 (PM startup, 12 pessoas) | Out 2025 | Founder queria visibilidade | "Founder vê sem perguntar" | "É overhead pra equipe pequena" | Slack threads | Linear, Notion, Trello | 1 trial, 3h | Hire: dashboard founder. Fire: status threads. |

**Drops:** nenhum. Todos têm timeline + ≥4 forças.

### Output da skill (passe 2-4)

```
SYNTHESIS NOTE

Corpus of 5 PM interviews about switching from spreadsheets to dedicated 
prioritization tools, all within the last 6 months. Strong narrative content. 
One clear contradiction surfaced; two themes survived; pricing not discussed 
in any interview. Did not produce a persona - segments split clearly between 
small teams (≤50) and mid/large (≥80).

---

THEMES

Theme 1 - The trigger is a specific spreadsheet failure, not a vague "we should upgrade"
Confidence: high
Audit trail:
  - 001: "I went to paste a Jira board into the cell and it just broke. Like physically - it crashed Sheets."
  - 002: "Board pack was due Friday. I couldn't render the roadmap in spreadsheet form. That was the day."
  - 004: "RICE in spreadsheet stopped being collaboratively editable. Two people overwriting each other once a week. We hit a wall."
Implication: Marketing pages should lead with specific failure modes ("when your roadmap won't fit in a spreadsheet"), not generic productivity claims.

Theme 2 - Energy spent before finding the tool varies wildly with team size
Confidence: medium
Audit trail:
  - 005 (12-person startup): "I clicked the first link and signed up. Maybe an hour total."
  - 001 (80-person co): "Tried four tools, twelve hours of evaluation. Wanted to be sure before pitching it."
  - 004 (600-person scale-up): "Twenty hours over two weeks, three people involved in the decision."
Implication: Sales motion split: PLG-style for ≤30 people, sales-led for ≥100. Middle band is murky.

---

CONTRADICTIONS

Contradiction 1 - What the tool replaces
Side A: Replaces the spreadsheet entirely
  - 001: "We don't have the spreadsheet anymore. It's gone."
  - 004: "Decommissioned the spreadsheet last month."
Side B: Augments the spreadsheet, doesn't replace
  - 002: "Spreadsheet is still our source of truth. The tool renders for board review."
  - 003: "We use Linear for the team and the spreadsheet for the founder. Both still exist."
Implication: Two segments. "Replace" segment will pay for full feature parity with Excel; "augment" segment will pay for visualization layer only. Different products, different prices, different positioning. Decide which to serve first.

---

JTBD SIGNALS

Signal 1 - Push: collaborative editing breaks at ~5+ contributors
Confidence: high
Audit trail:
  - 004: "Two people overwriting each other once a week."
  - 001: "Three PMs editing simultaneously was the breaking point."
Implication: Push moment is mechanical, not aspirational. Tools competing here should make multi-PM editing the headline.

Signal 2 - Anxiety: team adoption ("will engineers actually update it?")
Confidence: medium
Audit trail:
  - 001: "What if the team doesn't actually use it? I'll have spent a week migrating for nothing."
  - 005: "Engineers ignoring the dashboard would be worse than the threads."
Implication: Adoption proof - case studies showing what happens 60 days in - directly addresses primary anxiety.

Signal 3 - Habit dropping back to spreadsheet 1x/week
Confidence: medium
Audit trail:
  - 001: "I still open the spreadsheet on Mondays. It's faster for me than the tool."
  - 003: "For the founder, we still send him the spreadsheet. He doesn't log into Linear."
Implication: Even after switching, spreadsheet habit persists for specific reads. Tools that don't generate spreadsheet exports lose the founder/exec read.

---

DISSENT

Dissent 1 - Tool is overhead for ≤15-person teams
  - 005: "It might be overhead. We have 12 people. Slack threads were honestly working - I switched mostly because the founder asked."
Why preserved: Coherent push (founder request), clear reference set (threads), real energy (1 hour of evaluation = low). Singular voice but the segment may exist; do not generalize, but mark as edge case.

---

WHAT THIS CORPUS CANNOT CLAIM

- Pricing sensitivity - no interview discussed dollars or willingness to pay
- Long-term retention - interviews captured switching moment but no 6-month outcome
- Buyer vs. user split - all interviewees were PMs (the user). Founder/finance perspective absent
- Why people stayed on spreadsheets - corpus is biased toward switchers; non-switchers absent
```

### O que essa execução fez bem

- ✅ **Audit trail literal:** cada quote entre aspas é vocabulário do cliente
- ✅ **Contradição preservada:** "replace vs. augment" não foi colapsado em "depende do tamanho"
- ✅ **Dropped nothing - but only because all 5 had timeline.** Em corpus mais fraco, dropping seria explícito
- ✅ **Synthesis note honesta:** "Did not produce a persona - segments split clearly"
- ✅ **What corpus cannot claim:** 4 itens específicos (não "should validate further")

---

## Exemplo 2 - Refusal (corpus insuficiente)

### Bundle de input

12 respostas a NPS survey (8 com score, 0-comentário; 4 com score + 1-2 frases tipo "good tool" ou "wish it was faster").

### Reconstrução por entrevista (passe 1)

Nenhuma entrevista narrativa. Sem timeline. Sem reconstrução possível.

### Output da skill

```
SYNTHESIS NOTE

Synthesis refused.

Of 12 inputs, 8 are NPS scores without comment and 4 are NPS scores with 
under 30 words of additional text. None contain a timeline, a struggling 
moment, a reference set, or energy spent. The corpus measures something - 
satisfaction at a moment in time - but does not contain narrative content 
that this skill can synthesize.

Producing themes from this input would manufacture causality from data that 
only carries correlation. Refusing instead.

---

WHAT WOULD UNBLOCK SYNTHESIS

To enable a useful run on this topic, collect:

1. **5–7 interview transcripts**, 30+ minutes each, with explicit timeline 
   questions: "When did you start looking for this? What was happening at 
   work that day?"
2. **At least 3 of the 7 should be people who almost bought but didn't** 
   (not just current customers). The push that wasn't strong enough to 
   convert is often the strongest signal.
3. **One follow-up question per interview** asked at least once: "If this 
   product didn't exist, what would you be doing instead?" - the answer is 
   the real reference set.

NPS data can stay in the corpus as triangulation, but it cannot be the 
foundation.
```

### O que essa execução fez bem

- ✅ **Recusou em vez de fingir.** Skill que produz 4 themes a partir de NPS scores está mentindo
- ✅ **Diagnóstico específico:** "8 sem comment, 4 com <30 words"
- ✅ **Próximo passo executável:** lista exata do que coletar
- ✅ **Não jogou fora os NPS:** "can stay as triangulation" - útil mas não foundation

---

## Exemplo 3 - Synthesis parcial (3 entrevistas + 1 self-contradicting)

### Bundle de input

4 entrevistas com usuários de uma ferramenta de IA pra geração de relatórios. 
Entrevista 003 contradiz a si mesma entre turn 5 e turn 14.

### Reconstrução (passe 1)

| ID | Timeline | Forças mapeadas | Notas |
|---|---|---|---|
| 001 | ✅ | 4/4 | Strong |
| 002 | ✅ | 3/4 (anxiety unclear) | Medium |
| 003 | ⚠️ Contradiz a si mesma | 3/4 | Tratada com peso reduzido (ver passe 4) |
| 004 | Vague | 1/4 (só push) | Drop - só usar como audit trail menor |

### Output da skill

```
SYNTHESIS NOTE

Below cluster threshold for full synthesis. Only 3 of 4 interviews had a 
reconstructed timeline; interview 004 was vague throughout (single push 
mentioned, no follow-through). Treating 004 as audit trail only.

Interview 003 contradicted itself between turn 5 ("I love the speed") and 
turn 14 ("I switched because of the integration, speed didn't matter"). 
Treating turn 14 as the more reliable signal - it came after a follow-up 
question that surfaced the actual switching moment. Speed is not a 
finding from this corpus.

One theme survived. One signal. No contradictions across interviews 
(though 003 contradicted itself, which is different).

---

THEMES

Theme 1 - Switch happens when manual report-writing crosses a specific time threshold
Confidence: medium
Audit trail:
  - 001: "Spent four hours every Monday writing the same exec summary. That was the moment."
  - 003 turn 14: "Reports were taking my whole Monday. I switched because of the integration with the data warehouse - I didn't have to copy-paste anymore."
Implication: Trigger is hours-spent, not just preference. Quantifying ROI in marketing copy ("recover 4-6 hours/week") may resonate more than capability lists.

---

JTBD SIGNALS

Signal 1 - Push: time spent on rote summarization
Confidence: medium
Audit trail:
  - 001: "Four hours every Monday."
  - 003: "Whole Monday."
Implication: Same as theme 1 - push is hour-counted, not vague.

---

WHAT THIS CORPUS CANNOT CLAIM

- Whether speed actually matters (003 contradicted itself; 001 didn't 
  mention it; only 002 raised it and dropped it after one turn)
- Anxiety mechanics - only 1 interview articulated anxiety, and vaguely
- Dissent - corpus too small to surface coherent minority voice
- Anything about non-users - all 4 are current customers
```

### O que essa execução fez bem

- ✅ **Reconheceu auto-contradição:** turn 5 vs turn 14 escolhido explicitamente
- ✅ **Dropou interview vaga:** 004 só como audit trail menor
- ✅ **Não inflou confidence:** medium, não high (dado o corpus pequeno)
- ✅ **Refusal sectioned:** quatro itens específicos do que o corpus não responde
- ✅ **Speed não virou theme:** apesar de 1 menção, foi contradita pela mesma fonte
