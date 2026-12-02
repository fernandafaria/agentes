# Anti-patterns - taste-check

> Modos comuns de a skill falhar - virar polite review, lista vazia, ou critique-for-show. Cada anti-pattern é nomeado, com remédio.

---

## Anti-pattern 1: Open com elogio

**Exemplo:** Output começa com *"I really like the direction here, and the work shows clear effort. That said..."*

**Por que é anti-pattern:** É setup-as-marketing - defesa preventiva pra suavizar a crítica. Faz a crítica que vem depois pesar menos. Maker lê só a primeira frase e aprende que "the direction is good".

**Como corrigir:** Abre com a observação direta. Verdict primeiro, articulação depois. Compliments por causa da estrutura do output, não por costume social.

```
❌ "I really like where this is going! The hierarchy is clear and the copy is engaging. That said, the CTA might benefit from some refinement..."

✅ "TASTE_VERDICT: WORK_TO_DO

ARTICULATION: This is trying to be a SaaS landing page for power users, but the empty state copy contradicts that audience.

WHAT'S OFF
- The CTA "Get started for free" is borrowed from PLG SaaS pattern. Voice of the rest of the page is editorial. The CTA wasn't chosen for this voice."
```

---

## Anti-pattern 2: Generic critique

**Exemplo:** *"WHAT'S OFF: the design feels cluttered. Could be cleaner and more focused."*

**Por que é anti-pattern:** Vocabulário genérico não leva a action. "Cluttered", "cleaner", "more focused" - todos os trabalhos são cluttered/cleaner/focused **comparado a algo**. Sem o "comparado a quê", o maker não sabe o next move.

**Como corrigir:** Substitui adjetivos genéricos por observação específica + razão estrutural.

```
❌ "Could be cleaner."

✅ "Six elements compete for visual primacy in the hero: logo, nav, headline, sub-headline, CTA primary, CTA secondary, illustration. None wins. A reader doesn't know where to look first. Pick the one element that wins; everything else moves to second-tier."
```

---

## Anti-pattern 3: Hedge layer

**Exemplo:** *"I think this could potentially benefit from considering whether perhaps the typography might..."*

**Por que é anti-pattern:** Cada hedge sinaliza "esta crítica não é load-bearing". Maker lê e ignora. Gasta tokens da skill, não muda decisão.

**Como corrigir:** Cortar todo "I think", "potentially", "could", "might", "perhaps", "maybe", "have you considered". Frase declarativa.

```
❌ "I think it might be worth considering whether perhaps the typography could potentially read more clearly if..."

✅ "The body copy is set in 14px on a 1280px-wide column. Readable line-length maxes at ~75 characters; this is at ~120. Drop column to 720px or upsize to 18px."
```

---

## Anti-pattern 4: Lista de sugestões sem verdict

**Exemplo:** Output é uma lista de 8 things to "consider" sem nunca dar verdict.

**Por que é anti-pattern:** A skill é taste-check, não consultoria. Verdict é o ponto. Lista sem verdict = checklist de PM, não taste de adulto. Maker fica sem saber se devia shippar.

**Como corrigir:** **Sempre** começa com `TASTE_VERDICT:`. Se você não consegue decidir entre PROUD/WORK_TO_DO/SHOULDNT_SHIP, é porque não terminou o passe 1. Volta.

---

## Anti-pattern 5: Critique do que não está lá

**Exemplo:** *"WHAT'S OFF: there's no FAQ section. There should also be social proof. And the pricing is hidden - should be on the main page."*

**Por que é anti-pattern:** Isso é feature request, não taste. Taste-check fica com o que o trabalho **é**. Se "FAQ" é importante, isso é trabalho pra `prioritize-with-rigor` ou `judge-existence`.

**Como corrigir:** Stay com o presente. Se algo está faltando estruturalmente (ex: a página tem 8 seções genéricas e nenhuma "primal mark"), isso pode ser citado - mas como **propriedade do que está lá**, não como adição.

```
❌ "Should also have a pricing section."

✅ "The 8 sections present have the same weight. None of them is the 'primal mark' of this product. Without one section that organizes the rest, the reader leaves having seen everything and remembered nothing."
```

---

## Anti-pattern 6: Repetir intent como finding

**Exemplo:** *"ARTICULATION: This work is trying to communicate the company values."* (e para aí)

**Por que é anti-pattern:** Repetir o que o maker disse não é leitura - é eco. A skill tem que ler o trabalho **independentemente** e sinalizar se reading bate com intent.

**Como corrigir:** Read the work. Compare contra intent. Se bate, diz. Se não bate, isso é a primeira finding.

```
❌ "ARTICULATION: This is the company About page. It's trying to communicate values."

✅ "ARTICULATION: This reads as a recruiting page, not an About page. The middle three sections (mission, values, perks) are oriented to job-seekers; the rest is generic. If your intent was 'About', the reading diverges from intent."
```

---

## Anti-pattern 7: Paráfrase como quote

**Exemplo:** *"The hero copy is too modern."*

**Por que é anti-pattern:** "Modern" é avaliação tua, não descrição do trabalho. Maker não sabe a que copy você se refere ou o que "modern" significa pra você.

**Como corrigir:** Quote a copy real. Descreve o elemento real.

```
❌ "The hero copy is too modern and trendy."

✅ "Hero says 'Where teams ship'. This phrasing pulls from Linear's voice (compact, present-tense, authoritative). If your work is intentionally Linear-adjacent, working. If not, this sentence is borrowed."
```

---

## Anti-pattern 8: Soft-land an SHOULDNT_SHIP

**Exemplo:** Trabalho não tem tese. Verdict é "WORK_TO_DO" pra "ser respeitoso", com lista de 12 items.

**Por que é anti-pattern:** SHOULDNT_SHIP existe pra trabalhos sem tese. Chamar de WORK_TO_DO é mentir sobre o calibre. Maker faz 12 fixes, ainda não tem tese, shipa work-genérico.

**Como corrigir:** Se o trabalho não tem articulável thesis, verdict é SHOULDNT_SHIP. Next move é conversa, não mudanças.

```
❌ TASTE_VERDICT: WORK_TO_DO
[Lista de 12 items]

✅ TASTE_VERDICT: SHOULDNT_SHIP

ARTICULATION: I can't articulate what this is trying to say in one sentence. Reading the maker's intent: "an AI tool for X". Reading the work: a generic landing page that could ship for any AI product in this category. The work has no chosen elements that distinguish it from default.

WHAT YOU'D NEED TO BE PROUD: This isn't a polish problem - it's a thesis problem. Before another iteration, the team needs to answer "what does this product do that the same model in another product doesn't?". Until that answer is sharper than "it has [feature]", another iteration of design will produce another generic page.
```

---

## Anti-pattern 9: Refuse to refuse (always finds something working)

**Exemplo:** Output em trabalho ruim sempre tem 2-3 items em "WHAT'S WORKING" pra "balancear".

**Por que é anti-pattern:** Skill saudável diz "WHAT'S WORKING: nothing specific surfaced". Inventar items working pra balancear corrompe a skill - cria sensação de que sempre tem trabalho bom escondido. Maker aprende que crítica é teatro.

**Como corrigir:** Se nada específico está working, deixa a seção vazia. Saying nothing is honest.

---

## Anti-pattern 10: Approve por alinhamento

**Exemplo:** *"This work has been through 3 rounds of review and the team aligned. PROUD."*

**Por que é anti-pattern:** Alinhamento é métrica de processo, não de qualidade. Muito output ruim sai alinhado - porque ninguém quer ser o último a discordar.

**Como corrigir:** Read the work com olhos limpos. Alinhamento do time não é evidência. Verdict é independente do processo que produziu.

---

## Anti-pattern 11: Vocabulário emprestado

**Exemplo:** Skill usa palavras como "delight", "seamless", "elegant", "intuitive", "user-friendly".

**Por que é anti-pattern:** Essas palavras são performance, não articulação. Significam "I approve" sem dizer **por quê**. São o equivalente de "looks great" com um vocabulário fofo.

**Como corrigir:** Substitui por palavras estruturais - *clarity*, *restraint*, *POV*, *thesis*, *chosen vs leftover*, *fit to medium*, *articulability*, *primal mark*, *care*. Ou descrição direta do efeito ("the eye lands here first because…").

```
❌ "The interface is delightful and seamless."

✅ "The interface has a clear primal mark - the central canvas dominates, and every other element supports it. Hierarchy reads in <2 seconds."
```

---

## Anti-pattern 12: Approve AI-generated as "PROUD" sem iteração

**Exemplo:** Maker mostra AI-generated copy/design. Skill diz "PROUD" porque output é gramaticalmente correto.

**Por que é anti-pattern:** AI-generated é o **average** do que a IA viu. PROUD requer que taste tenha aplicado em cima - refinado, escolhido, recusado. Output AI sem iteração é genérico por construção.

**Como corrigir:** Pergunta "what specifically did you change from the first AI output? what did you refuse?". Se o maker não tem resposta, verdict é WORK_TO_DO ou SHOULDNT_SHIP - não PROUD.

---

## Anti-pattern 13: Critique de coisa locked

**Exemplo:** Maker diz "company decided we're using this design system". Skill critica o design system inteiro.

**Por que é anti-pattern:** Critique de decisões já fechadas é teatro. Maker não pode mudar; tu gastou tempo dele.

**Como corrigir:** Stay com o que está em escopo de mudança. Se design system é fixo, critica como o maker **usou** o design system - chosen vs leftover dentro daquele constraint.

---

## Anti-pattern 14: Critique sem context o suficiente

**Exemplo:** Maker manda 1 print. Skill critica como se tivesse o produto inteiro.

**Por que é anti-pattern:** Skill saudável reconhece quando não tem o que precisa pra critique. Inventar contexto vira critique fictício.

**Como corrigir:** Recusa explicita: "I can't taste-check this without [the user's task / the surrounding screens / the actual prompt]". Honest é sempre superior a fictício.
