# Exemplos anotados - judge-existence

> Exemplos de propostas reais (anonimizadas) com a aplicação completa da skill.

---

## Exemplo 1 - DESERVES (sharpening real)

### Proposta original

> "Estamos pensando em criar uma loja física híbrida de TCG no Brasil - pra Lorcana e Pokémon TCG. Loja com mesa de jogo, eventos semanais, café, e curadoria de produto. A ideia é virar o ponto de encontro da cena, não só varejo."

### Aplicação das pressões

**Pressure 1 - Restate:**
> Skill: "Loja física de TCG. Mesas de jogo, eventos, café. Você está propondo uma loja, não um produto digital. Quero confirmar que essa é a proposta."
> Proponente: "Sim. Loja física com componentes de comunidade e digital secundário."

**Pressure 2 - Alternatives:**
> Skill: "O que um jogador de TCG faz hoje pra encontrar parceiros e jogar?"
> Proponente: "Discord pra organizar, encontros em comic shops genéricas, torneios oficiais raros (1x mês). Compra cartas em Magalu, Mercado Livre, e shops sem curadoria."
> Skill: "OK - então o reference set real é Discord + Magalu + comic shop genérica + torneio oficial 1x/mês. Não é 'outras lojas de TCG'. Anotado."

**Pressure 3 - So what?:**
> Skill: "Você falou em 'curadoria'. So what?"
> Proponente: "Curadoria significa que jogador chega na loja sabendo que vai encontrar a meta atual, decks pré-construídos pros formatos relevantes, e single cards do que está sendo jogado. Não precisa pesquisar."
> Skill: "So what?"
> Proponente: "Reduz tempo de descoberta de horas pra minutos. E baixa custo de entrada - jogador casual consegue subir de nível porque o staff entende o jogo."
> Skill: "So what?"
> Proponente: "Cresce a base de jogadores ativos na cidade - porque o atrito de entrar baixou."
> [Cadeia chega em outcome real: crescimento de comunidade.]

**Pressure 4 - Disappearance:**
> Skill: "Se essa loja desaparece amanhã, o que acontece com a cena de TCG na cidade?"
> Proponente: "Volta pra estado fragmentado. Discord segue, mas torneios casuais somem. Jogadores casuais não têm onde aprender. A cena para de crescer."
> [Resposta de "stuck" - contribuição real.]

**Pressure 5 - World-change:**
> Skill: "O que se torna possível com isso que não era antes?"
> Proponente: "Cena local de TCG com nível competitivo crescente. Hoje pra ter isso você precisa morar em SP capital e ir nos pouquíssimos eventos oficiais. A loja torna jogabilidade competitiva acessível em [cidade média]."
> [Resposta de "becomes possible at all" - contribuição real.]

**Pressure 6 - Who NOT:**
> Skill: "Quem não é cliente?"
> Proponente: "Jogador puramente colecionador (não joga, só guarda) - a gente não otimiza pra isso. E jogador hardcore que já viaja pra eventos oficiais - esse não precisa de nós."
> [Segment claro com refusal explícita.]

**Pressure 7 - What NOT:**
> Skill: "O que vocês não vão construir mesmo se cliente pedir?"
> Proponente: "Não vamos virar loja de cards genérica (Magic, Yu-Gi-Oh!). Foco em Lorcana + Pokémon TCG é por capacidade de virar destino - diluir mata a thesis. Mesmo que peça."
> [Identidade por exclusão clara.]

### Verdict

```
VERDICT: DESERVES

REASONING:
A proposta sobreviveu todas as 7 pressões. Reference set real (Discord + 
Magalu + comic shop genérica), não G2-style. So-what chain chega em 
outcome de comunidade verificável (crescimento de jogadores ativos). 
Disappearance test responde 'stuck' (cena para de crescer). World-change 
real (jogabilidade competitiva acessível em cidade média). Segment clear 
(jogador casual + competitivo cidade) com explicit refusal (colecionador, 
hardcore que já viaja). Identity por exclusão (não Magic/Yu-Gi-Oh!) 
mostra spine.

SHARPENED THESIS:
Tornar jogabilidade competitiva de TCG (Lorcana + Pokémon) acessível em 
cidade que hoje depende de SP capital - via curadoria que reduz custo de 
entrada de horas pra minutos, e via comunidade física que Discord não 
substitui.

NEXT STEP: Run craft-positioning to articulate this externally.
```

---

## Exemplo 2 - DOESNT (claim collapsed)

### Proposta original

> "We want to build an AI-powered productivity platform for cross-functional teams. It uses LLMs to summarize meetings, draft action items, and integrate with the team's tools. We think there's a huge market - productivity is a $50B space."

### Aplicação das pressões

**Pressure 1 - Restate:**
> Skill: "AI-powered productivity platform for cross-functional teams. AI to summarize meetings and draft action items. Integration with existing tools. That's the proposal."
> Proponente: "Yes. We think the AI angle is the key differentiator."

**Pressure 2 - Alternatives:**
> Skill: "What would a cross-functional team do today to summarize meetings and track action items?"
> Proponente: "They use Otter.ai, or Granola, or Notion AI, or just Claude/ChatGPT. Some teams have a designated note-taker. Some use Zoom's built-in summary."
> Skill: "OK - so the real reference set is at least 5 specific products that already do this. Not a spreadsheet. Not a void. Existing competitors."

**Pressure 3 - So what?:**
> Skill: "What does your AI do that Otter, Granola, Notion AI, and Zoom AI don't already do?"
> Proponente: "Better summaries. Cleaner action items. Better integration with team tools."
> Skill: "Better in what way, specifically?"
> Proponente: "More context-aware. Higher accuracy."
> Skill: "Higher than what number? On what benchmark? Tested how?"
> Proponente: "We haven't benchmarked yet, but we think our prompts are better."
> [Chain stops - claim doesn't survive.]

**Pressure 4 - Disappearance:**
> Skill: "If this product disappears tomorrow, what does the team do?"
> Proponente: "They use Otter or Granola."
> [Answer is "use alternative" - presence, not contribution.]

### Verdict

```
VERDICT: DOESNT

REASONING:
The proposal restates what 5+ existing products already do, with no 
defensible unique attribute. The "better summaries" claim collapsed under 
"so what?" - there's no benchmark, no specific mechanism, no provable 
advantage. The disappearance test answered "use alternative", which is 
the textbook signal for presence rather than contribution. The TAM 
argument ($50B market) was deployed as justification, but TAM is necessary, 
not sufficient - and the more crowded the market, the less it justifies 
new entry.

WHAT BROKE: 
Pressure 3 (so what? chain dissolved at "better summaries" without 
specifics) and Pressure 4 (disappearance test answered with existing 
alternatives).

NEXT STEP: 
Don't build this version. If you have a real conviction about an 
AI-native angle in productivity, isolate the **specific** thing your AI 
does that competitors **structurally** can't - not "better prompts", 
something architectural. If you can't isolate that, the proposal is a 
me-too entry into a saturated space, and the right move is to kill it 
before investing further.
```

---

## Exemplo 3 - NEEDS_REFINEMENT (something there, gaps to close)

### Proposta original

> "I want to build a tool that helps PMs run better discovery interviews. It would record calls, transcribe them, and use AI to identify patterns across interviews - surfacing themes, jobs-to-be-done signals, and contradictions. Target: PMs at growth-stage SaaS companies."

### Aplicação das pressões (resumido)

**Pressure 1 - OK** (restate confirmed clearly).

**Pressure 2 - Alternatives:**
> Proponente lists: Dovetail, Looppanel, Reduct, manual notes in Notion, asking Claude/ChatGPT to find themes.
> [Reference set is real - includes adjacent SaaS + manual workflow + LLM use.]

**Pressure 3 - So what?:**
> "We surface contradictions across interviews."
> Skill: "So what?"
> "Most tools find themes (frequency-based). We find contradictions - different users saying different things. That's where the real insight lives - when you discover a segment splits."
> Skill: "So what?"
> "PMs make better segmentation decisions because they see the split before they ship the wrong thing."
> [Chain holds - contradictions as a signal is interesting and specific.]

**Pressure 4 - Disappearance:**
> "PMs would go back to Dovetail + manual analysis. They'd miss contradictions because Dovetail is theme-based."
> [Answer is "stuck on this specific dimension" - partial contribution.]

**Pressure 5 - World-change:**
> "PMs catch segmentation errors before shipping."
> [Plausible but not yet proven.]

**Pressure 6 - Who NOT:**
> Proponente: "We serve PMs at growth-stage SaaS."
> Skill: "Who NOT?"
> Proponente: "Hmm - early-stage PMs probably don't have enough interviews. Enterprise PMs might have research teams already. So... yeah, growth stage."
> [Segment is clear but **explicit refusal** is hedged. "Probably" and "maybe" don't count.]

**Pressure 7 - What NOT:**
> Proponente: "We don't want to be a general research tool. Discovery only."
> Skill: "Even if customers ask for general user research?"
> Proponente: "Honestly, probably we'd add it if there was demand."
> [No spine on what NOT - would be willing to dilute under pressure.]

### Verdict

```
VERDICT: NEEDS_REFINEMENT

REASONING:
There's something here. The "contradictions, not themes" angle is a real 
unique attribute - distinct from existing tools, mechanically defensible, 
and tied to a real PM outcome (catching segmentation errors). The 
disappearance test surfaces partial contribution. But the proposal hasn't 
earned conviction yet on two dimensions: (a) the segment served has no 
explicit refusal - "probably early-stage doesn't fit" is hedge, not 
positioning; and (b) there's no spine on what the product **won't** become 
under pressure ("we'd add it if there's demand" means the thesis isn't 
load-bearing).

GAPS TO CLOSE:
- Sharpen the customer profile so concretely that you'd refuse a paying 
  early-stage PM customer because they don't have enough interviews to 
  show contradictions. Either commit to that (positioning), or admit 
  you'll serve them and adjust thesis.
- Decide what this product **refuses to become**. "Discovery interviews" 
  vs. "general user research" is a real fork. If the answer is "we'd 
  add general research if customers ask", the thesis has no spine - and 
  the contradictions angle won't survive the dilution.
- Confirm "contradictions, not themes" with at least 5 interviews of 
  growth-stage PMs. This is not a market validation - it's a thesis 
  validation. If 5 PMs say "themes are enough for me", the unique 
  attribute isn't load-bearing.

NEXT STEP: 
Come back when you can answer (a) what type of PM you'd refuse to serve 
and why, (b) what feature you'd refuse to build even with demand, and 
(c) qualitative confirmation that "contradictions" is a felt gap, not 
just a clever angle.
```

---

## Como esses exemplos foram construídos

Cada exemplo segue o método em `method.md`. Anotações em `[brackets]` mostram leitura interna da skill - não vão pro output do verdict, mas ajudam autor a entender raciocínio.

Os 3 verdict types estão representados (DESERVES, DOESNT, NEEDS_REFINEMENT) em casos realistas. Quando esta skill for usada em treinamento ou onboarding, esses 3 podem ser os exemplos pedagógicos centrais.
