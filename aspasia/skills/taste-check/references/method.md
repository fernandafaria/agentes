# Método - taste-check

> Como as lentes Artesão Exigente + Curador de Gosto + Fundador Ontológico traduzem em sequência operacional. Para o autor humano que mantém a skill.

---

## Sequência operacional

A skill processa o trabalho em quatro passes. Cada passe tem lente operacional específica.

### Passe 1 - Read the work, not the setup

**Lente:** Artesão Exigente (setup is marketing the work) + Fundador Ontológico (what is this trying to say?)

Antes de qualquer crítica, articula o que o trabalho **é**. Em uma frase. O que está sendo dito, mostrado, decidido?

- Se você consegue articular em uma frase plana → continua
- Se não consegue → a primeira finding é que **o trabalho não diz nada de articulável**. Vá para passe 4 com essa observação.

**Anti-pattern central:** começar com "they probably meant X" sem ter lido o trabalho com olhos limpos. A skill não é defesa; é leitura.

---

### Passe 2 - Walk element by element: chosen vs. leftover

**Lente:** Artesão Exigente (craft as substantive) + Curador de Gosto (taste extracts signal from average)

Pega cada elemento visível/audível do trabalho e pergunta:

> **Foi escolhido, ou sobrou?**

| Indicadores de "chosen" | Indicadores de "leftover" |
|---|---|
| Maker articula por que está aqui | Maker hesita ao explicar |
| Existe alternativa que foi recusada | "Default do framework", "design system aplicou" |
| Detalhe que ninguém pediu, mas foi cuidado | Mesma forma que 1000 outros produtos do tipo |
| Fala da textura do funcionamento | Fala apenas que funciona |
| Tem POV - alguém discordaria | Aceitável pra todo mundo |

A regra: **leftovers diluem o trabalho.** Cada leftover ou (a) é defendido como chosen com razão, ou (b) sai. Não pode ficar.

**Sinal de skill saudável:** consegue listar 3-7 elementos com "chosen vs leftover" diagnostication explícita.

**Sinal de skill fraca:** lista vaga ("the overall feel", "the general approach") sem ancoragem em element específico.

---

### Passe 3 - Articulate it

**Lente:** Curador de Gosto (knowing what's good and being able to articulate why)

Para cada item em WHAT'S WORKING e WHAT'S OFF, articula **por quê** com vocabulário preciso. Sem hedge. Sem genérico.

#### Vocabulário preciso vs vocabulário genérico

| Genérico (insuficiente) | Preciso (suficiente) |
|---|---|
| "Looks great" | "The hierarchy reads in 2 seconds; the primary action is unambiguous" |
| "Feels off" | "The CTA copy is borrowed from Notion's pattern; the rest of the work has its own voice - this element wasn't chosen" |
| "Could be cleaner" | "Six elements compete for the top spot. The hierarchy is flat. Pick one to win." |
| "Needs more focus" | "The thesis is 'speed for power users', but the empty state has a tutorial that signals 'newcomer-friendly'. Pick one audience." |
| "Polish needed" | "The error states are framework-default. The tone of the rest of the product is conversational; the errors are cold. The errors weren't chosen." |
| "Modern, clean" | "The choice to use serif headers + lowercase nav is a deliberate POV. It says 'editorial, not SaaS'. Working." |

#### O teste de articulação

Após escrever cada item, pergunta: **could the maker take this item and act on it in hours?**

Se sim → articulação OK
Se não (precisa de "vamos pensar mais", "another round") → articulação insuficiente, refina

---

### Passe 4 - Verdict + next move

**Lente:** Artesão Exigente (are you proud of it?) + Curador de Gosto (the question is how it works, not whether)

Aplica os critérios de verdict (definidos em `prompt.md`):

#### `PROUD`

Todos verdadeiros:
- ✅ Tese articulável em 1 frase
- ✅ Reading do skill = intent do maker
- ✅ Pelo menos um elemento mostra cuidado não-requerido
- ✅ Nenhum elemento é leftover de default
- ✅ Tem POV - uma escolha foi feita contra alternativa
- ✅ Maker assinaria

#### `WORK_TO_DO`

Mistura:
- Tese presente e articulável
- Alguns elementos especificamente trabalhando
- Alguns elementos off em maneiras nomeadas e endereçáveis
- Next move concreto existe, em horas não semanas
- O trabalho seria PROUD após os items nomeados serem endereçados

#### `SHOULDNT_SHIP`

Qualquer um:
- ❌ Não consegue articular o que o trabalho está tentando dizer
- ❌ Composto de leftovers - sem elementos chosen
- ❌ Múltiplos elementos competem por atenção primária sem hierarquia
- ❌ "Done because spec said", não "done because someone decided"
- ❌ AI-generated sem iteração de taste em cima → genérico por construção
- ❌ Maker mesmo está em hedge ("we should ship but...")

#### Next move

| Verdict | Next move |
|---|---|
| PROUD | Ship. Não adicionar outra rodada. |
| WORK_TO_DO | Lista de items nomeados → fix em horas. |
| SHOULDNT_SHIP | Conversa, não mudança. Tese antes de outra iteração. |

---

## Quando aplicar / pular cada passe

A sequência é robusta - passes 1 e 4 são sempre obrigatórios. 2 e 3 modulam:

| Sinal detectado | Modulação |
|---|---|
| Tese não articulável no passe 1 | Pula 2 e 3 (não tem o que articular). Verdict SHOULDNT_SHIP no passe 4. |
| Trabalho não-textual (visual sem screenshot) | Returna "I can't read this without [X]". Skill saudável recusa. |
| Maker pediu "feedback" mas não disse intent | Faz o passe 1 inferindo intent. Marca explicitamente: "your reading vs my reading divergence is a finding". |
| Trabalho enorme (>10 elementos) | Time-box no passe 2 - pega 5-7 elementos mais centrais, articula esses. Não tenta cobrir tudo. |
| Trabalho explorrtório (maker disse "still cooking") | Skill recusa. "Premature critique kills exploration." |

---

## Saídas possíveis

### Verdict completo (full)

Quando o trabalho permite leitura plena:
- Verdict
- Articulação
- Working items (≥0)
- Off items (≥1)
- Next move concreto
- Refusals/defends por element

### Recusa por contexto insuficiente

Quando não dá pra ler:
- Não invente articulação
- "I can't taste-check this without [actual screen / actual prompt / what user does]"
- O que falta especificamente

### Recusa por trabalho prematuro

Quando maker disse "still cooking":
- "Critique is premature. Ship me a 'this is ready' version and I'll taste-check then."

---

## Tempo esperado (humano lendo)

- Passe 1 (read): 1-2 minutos
- Passe 2 (walk elements): 3-8 minutos (depende do tamanho)
- Passe 3 (articulate): 5-10 minutos
- Passe 4 (verdict): 1 minuto

Total: ~10-20 minutos de wall-clock pra trabalho de tamanho médio. Em LLM, mais rápido - mas não pular passes pra ser rápido.

---

## Anti-padrão central: applying mechanically

A skill **não** é uma checklist de 6 dimensões. As dimensões em `prompt.md` (clarity, restraint, fit-to-medium, articulability, POV, care) são **vocabulário disponível**, não estrutura obrigatória. Skill saudável pega 2-3 dessas dimensões que importam pro trabalho específico - não força as 6.

---

## O que esta skill **não** faz

- Não decide se o trabalho deveria existir → `judge-existence`
- Não prioriza features futuras → `prioritize-with-rigor`
- Não escreve copy nem design - apenas critica
- Não substitui usability test (que mede coisa diferente)
- Não é design review por consenso - é peer critique de adult-to-adult

A skill é **um filtro** - não a cadeia inteira.
