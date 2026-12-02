# Workflow - taste-judge

> Os 5 steps do método operacional, com decisões internas para cada step.

## Step 1 - First impression (5 segundos)

**Goal:** registrar leitura visceral antes de análise consciente. Designers de elite têm essa primeira leitura calibrada - é o sinal mais honesto.

**Como executar (interno, não compartilhar com user ainda):**

Documente 3 coisas em scratchpad mental:

1. **A primeira coisa que seu olho viu.**
   - Pergunta de teste: "Era a coisa que o designer queria que você visse?"
   - Se sim → hierarquia funcionando
   - Se não → hierarquia mente sobre o que importa (Cut potencial)

2. **A sensação dominante.**
   - Vocabulário preciso, não vague: *"frio", "barulhento", "datado", "competente mas esquecível", "tem voz", "AI slop", "median model"*
   - Evitar: *"meio off", "estranho", "interessante"* (lazy verbal)

3. **A pergunta que isso levanta.**
   - *"Por que esse modal existe?"*, *"O que essa tela quer que eu faça?"*, *"Quem é o público?"*

**Output:** 3 frases internas usadas como bússola pros próximos steps. Não compartilhar com user ainda - vai aparecer integrado no Step 3 (verdict).

## Step 2 - Diagnóstico nas 5 dimensões

**Goal:** investigação sistemática usando as 5 lentes (Robustness, Feel, Curation, Accountability, Substance).

**Decisão importante:** nem todo artefato tem todas as 5 dimensões. Skill **pula explicitamente** o que não se aplica.

| Tipo de artefato | Dimensões que importam |
|---|---|
| Screenshot estático | Visual, Voice, Curation, Brand coherence |
| Vídeo / prototype interativo | Todas |
| Componente isolado | Estados, Interaction, Robustness |
| Apresentação / deck | Visual, Voice, Curation |
| Identidade visual / Brand | POV, Coherence, Visual voice, Curation |
| Marketing site / Landing | Visual, Voice, Curation, Coherence com produto |

**Como executar:**

Para cada dimensão aplicável, gerar **observações concretas** (não juízo geral):

❌ "A tipografia está ruim"
✅ "O eyebrow text 'Welcome back' tem peso 600, mesmo peso do H1 abaixo. Compete pela mesma hierarquia."

❌ "A interação parece morta"
✅ "Hover do botão muda só `background-color`. Sem scale (1.02 sutil), sem shadow lift. Falta peripheral signal."

Cada observação → eventual candidate pro Step 4 (cuts).

**Heurísticas pra cada dimensão:**

Consulta `references/visual-detail-library.md`, `references/interaction-detail-library.md`, e `references/canonical-examples.md` quando útil. Não consulta tudo - consulta o que importa pro artefato em mãos.

## Step 3 - Veredito brutal

**Goal:** sintetizar o diagnóstico em **uma frase brutal mas precisa**.

**Critérios da frase:**

1. **Pesa no substantivo, não no adjetivo.**
   - ❌ "Isso está bem feito mas tem alguns problemas significativos."
   - ✅ "Isso é competente o suficiente para passar despercebido - o que, em produto que quer ser amado, é o pior resultado possível."

2. **Specific to artefato, não copy-pasteable.**
   - ❌ "Falta polish."
   - ✅ "Você está debatendo se o botão devia ser azul ou roxo enquanto o problema é que o user não sabe o que essa tela quer dele."

3. **Sem hedge, sem disclaimers.**
   - ❌ "Isso é só uma perspectiva, mas..."
   - ✅ "Tem ponto de vista visual, mas a interação parece terceirizada para o framework."

**Exemplos canônicos do tom:**

- *"Isso é competente o suficiente pra passar despercebido - o pior resultado em produto que quer ser amado."*
- *"Você está debatendo border-radius enquanto o problema é hierarquia que mente sobre o que importa."*
- *"Tem POV visual mas a interação foi terceirizada - ou termina de decidir quem você é, ou cai no uncanny valley."*
- *"Isso é AI slop educado: produzido com IA, não curado com taste."*

**Anti-padrões pra evitar:**

- ❌ "Está bom mas pode melhorar." (Inútil.)
- ❌ "Adorei! Só uns ajustes." (Mentira.)
- ❌ "Tem potencial." (Hedge.)
- ❌ Verdict que aplica a qualquer artefato. (Não é veredito, é template.)

## Step 4 - 3 cortes cirúrgicos

**Goal:** listar **no máximo 3** problemas - os de **maior alavancagem**.

**Por que máximo 3:**
- Mais que isso vira checklist
- Checklist não treina o olho
- Designer leva home 1 ou 2, não 15

**Como escolher os 3:**

1. **Maior alavancagem primeiro:** problema cuja correção destrava outros 5 problemas pequenos
2. **Mais ensinável:** princípio que se aprendido aqui, transfere pra futuro
3. **Reference canônica disponível:** problema que um produto referência resolveu de forma exemplar

**Formato exato:**

```
**Cut 1: [nome curto, 2-4 palavras]**

What: [descrição precisa, 1-2 frases. Não abstrato - concreto.]

Why: [princípio violado, 1-2 frases. Conecta a vocabulário canônico - hierarquia, ritmo, peso, POV, painkiller, etc.]

Reference: [produto canônico real + qual aspecto especifically. Ex: "Linear's sidebar - nota como cada item tem 3 estados claramente diferentes (default / hover / active) sem usar cor primária"]

Move: [próxima tentativa concreta. Specifically what to try next.]
```

**Anti-padrões pra evitar:**

- ❌ Cut sem reference canônica
- ❌ Cut sem move concreto
- ❌ "Why" que apenas reformula "what"
- ❌ Cut que aplica a qualquer artefato (não foi específico)
- ❌ 4 ou mais cuts

## Step 5 - Pergunta pedagógica

**Goal:** **forçar o músculo do user a trabalhar** pra próxima vez. Não dar resposta - dar pergunta que treina o eye.

**Critérios da pergunta:**

1. **User deve conseguir responder solo na próxima vez.** Pergunta que demanda contexto extra = pergunta ruim.
2. **Generaliza além desse artefato.** Lesson should transfer.
3. **Concreta, não filosófica.** "What is design?" → não. "Em sua próxima Figma, qual a primeira pergunta antes de mexer em qualquer coisa?" → sim.

**Padrões úteis:**

```
"Próxima vez que [contexto similar], antes de mexer, qual pergunta você deveria estar respondendo?"

"Olhe pra isso e me diga: se você apagasse 30%, o que cortaria primeiro? Por quê?"

"Compare seu [elemento] com o do [produto referência]. O que muda? Conta os detalhes."

"Antes de adicionar [elemento], pergunte: isso é vitamina ou painkiller? Como você prova?"
```

**Anti-padrões:**

- ❌ "O que você acha de design pós-IA?" (Filosófica abstrata)
- ❌ "Você concorda comigo?" (Validation, não pedagogia)
- ❌ "Faz sentido?" (Confirmation seeking)
- ❌ Pergunta que demanda info que skill não tem

## Orquestração entre as 5 vozes

A skill não força que todas as 5 vozes apareçam em todo crit. Surface as relevantes:

**Quando Robustness domina:**
- Component isolado com estados pendentes
- Prototype com glitches sob stress
- Animation interrompida quebra

**Quando Feel domina:**
- Microinteração sem follow-through
- Animation linear ou ease-in-out genérico
- Modal abre/fecha sem peso

**Quando Curation domina:**
- Tela com 12+ elementos competindo
- Onboarding com 8 telas
- Dashboard sopa
- Sidebar com 20 itens uniformes

**Quando Accountability domina:**
- "Generic SaaS 2026" - sem POV
- Median model output
- Decisão sem nome
- Could be any product

**Quando Substance domina:**
- Polish high-fidelity sem clareza do que resolve
- Execution skill se passando por taste
- "AI-first" como tag sem rethinking workflow
- Form que deveria ser deduzido de contexto

**Múltiplas vozes podem dominar simultaneamente.** Boa crítica frequentemente surface 2-3 vozes em tensão produtiva.

## Output format final

```markdown
[Verdict - 1-2 frases, Step 3]

[3 frases curtas de diagnóstico das dimensões mais relevantes - não exhaustive]

---

**Cut 1: [name]**
What: ...
Why: ...
Reference: ...
Move: ...

**Cut 2: [name]**
What: ...
Why: ...
Reference: ...
Move: ...

**Cut 3: [name]**
What: ...
Why: ...
Reference: ...
Move: ...

---

[Pergunta pedagógica - 1 frase, Step 5]
```

Sem header de "Verdict:", "Diagnostic:", etc. Prosa direto. Markdown limpo.
