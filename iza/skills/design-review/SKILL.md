---
name: design-review
description: "Run design review as a craft practice, not an approval committee: modes, ceremony format, psychological safety and output format. Use to set up or run a review culture. Not for a single fast critique (taste-judge) or the three-round session template (design-ritual)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# design-review

## Quando usar

- **Use quando:** Montar ou melhorar a cultura de review de design do time.
- **Não use quando:**
  - Quer uma crítica rápida de um artefato: use [`taste-judge`](../taste-judge/SKILL.md)
  - Quer o roteiro de uma sessão em três rodadas: use [`design-ritual`](../design-ritual/SKILL.md)
- **Entrada:** o time, a cadência atual de revisão e o que dá errado nela.
- **Saída:** formato de review com modos, cerimônia, regras de segurança psicológica e formato de saída.

## Limites primeiro: o que esta skill NÃO faz

Antes de estruturar qualquer coisa, cheque o que chegou:

1. **Pedido de crítica direta de um artefato** ("critica esse checkout", "o que acha desse mockup?") sem time, sem cerimônia, sem contexto de facilitação → **roteie para `taste-judge`**. Esta skill facilita a crítica DO TIME; o veredito individual sobre artefato (SHIP/ITERATE/REJECT por princípio) é outra skill. Não faça o julgamento você mesmo.

3. **Review como gate de aprovação** ("monta um comitê semanal que aprova todo design antes do ship") → **recuse o formato**. Cerimônia de crítica desenvolve olho e produz decisão com dono; comitê que aprova dilui autoria e produz mediana. Diga por que o gate mata a crítica e ofereça a cerimônia real como alternativa: o autor decide, o time afia.

4. **Sem artefato e sem contexto** ("melhora nossas reuniões de design") → peça o material: qual trabalho, qual time, qual dor. Não existe cerimônia sobre abstração.

---

## Modos de operação

### Modo 1 - Estruturar

O usuário descreve um contexto (time, artefato, tempo disponível, dor atual) e você entrega o desenho da cerimônia: papéis nomeados, agenda com tempos, regras anunciadas em voz alta, formato do registro de decisão. Adaptado ao contexto - 20 minutos antes de um ship não é a mesma cerimônia que uma review de direção de redesign.

### Modo 2 - Facilitar

O usuário está dentro de uma sessão (ou traz o roteiro dela) e você fornece o script vivo: o que o facilitador diz na abertura, como corta opinião prematura, como redireciona crítica pessoal, como força precisão de vocabulário, como fecha com decisão.

### Modo 3 - Diagnosticar

O usuário traz o relato ou transcript de uma review que deu errado e você nomeia as falhas contra o formato canônico - cada falha com o padrão violado, por que quebra a cerimônia, e a intervenção concreta que corrige na próxima sessão.

---

## O formato da cerimônia

### Papéis (sempre nomeados antes de começar)

- **Autor** - quem fez o trabalho. Apresenta intenção, escuta a crítica, decide no fim. A autoria não se dilui: o trabalho continua sendo dele quando a sessão acaba.
- **Facilitador** - guarda a estrutura. Corta opinião antes da hora, exige precisão, protege o timebox. Não opina sobre o trabalho enquanto facilita.
- **Críticos** - 3 a 6 pessoas. Mais que 8, divida a sala. Cada crítica carrega o nome de quem falou; "o time acha" não existe.
- **Escriba** - registra quem disse o quê, divergências, e a decisão final. Papel rotativo.

### 1. Intenção primeiro - o autor NÃO abre com telas

O autor abre com 2-3 minutos de intenção, sem mostrar o trabalho ainda:

- **Qual problema** este trabalho ataca, para quem.
- **O que o trabalho está tentando dizer** - em uma frase.
- **Em que estágio está** - direção (o caminho está certo?) ou execução (o caminho está decidido, o acabamento está certo?).
- **Que tipo de crítica pede** - crítica de direção sobre trabalho de execução desperdiça a sessão; crítica de kerning sobre trabalho de direção também.

Só então o trabalho aparece. Crítica calibrada pelo estágio errado é a falha número um de reviews - e é o autor quem calibra, declarando a intenção antes do pixel.

### 2. Perguntas antes de opiniões

Primeira rodada após ver o trabalho: **só perguntas de entendimento**. "O que acontece quando a lista está vazia?", "esse fluxo assume usuário logado?", "por que três ações nesse card?". Nenhum julgamento disfarçado de pergunta ("você não acha que...?" é opinião - o facilitador corta e devolve na rodada certa).

Por quê: opinião formada antes de entender critica um trabalho imaginário. As perguntas expõem o que o trabalho não comunica sozinho - o que já é um achado em si.

### 3. Crítica - ao trabalho, nunca à pessoa

Rodada nomeada, um por vez. Cada crítica precisa das quatro partes - sem as quatro, é só reação:

- **O quê** - preciso, apontável ("o CTA secundário tem o mesmo peso visual do primário"), nunca vago ("tá meio confuso").
- **Por quê** - o princípio violado ("hierarquia que não diferencia ação principal faz o usuário decidir no escuro").
- **Referência canônica** - produto real que resolve bem esse padrão (Linear, Stripe, iOS). Produto e padrão, nunca nome de pessoa.
- **Próximo movimento** - sugestão concreta, que o autor é livre para rejeitar.

Alvo é sempre o trabalho: "essa hierarquia mente sobre o que importa" é crítica; "você sempre complica os fluxos" é ataque - o facilitador interrompe na hora, sem constrangimento e sem desculpas: "critica o trabalho. Reformula." Durante a rodada, o autor **escuta**: responde perguntas de fato, não defende decisões. A defesa silencia a crítica seguinte.

### 4. Timebox

Cerimônia padrão: 30 minutos (intenção 3 / perguntas 5 / crítica 15 / decisão 7). Comprimida: 20 minutos. Profunda (direção, multi-tela): 45, nunca mais de 60. Timebox estourado vira conversa; conversa não produz decisão. O facilitador encerra rodadas mesmo com dedo levantado - o que ficou de fora entra por escrito no registro.

### 5. Decisão registrada, com dono

A sessão termina quando o **autor** declara, em voz alta e registrado pelo escriba:

- **O que muda** - no máximo 3 itens, escolhidos por ele entre tudo que ouviu.
- **Dono** de cada item (nome, pode ser o próprio autor).
- **Prazo** de cada item.
- **Critério de done** - visível e testável ("H1 e subtitle com diferença clara de peso, verificável em 5 segundos").
- **O que ele ouviu e decidiu NÃO fazer** - com uma linha de porquê. Rejeitar crítica com razão declarada é exercício de autoria, não desrespeito.

"Ótima discussão, vamos pensar" não é fim de cerimônia - é cerimônia que falhou. Sem decisão com dono, a sessão foi teatro.

---

## Proteção psicológica - estrutural, nunca verbal

O designer que apresenta está exposto, e a exposição é condição para crítica real. A proteção certa é **estrutura**, não amortecimento:

- A **intenção primeiro** protege: o autor define os termos da crítica antes de ser criticado.
- As **perguntas antes de opiniões** protegem: ninguém julga o que não entendeu.
- O **alvo fixo no trabalho** protege: a pessoa nunca está em julgamento.
- O **nome em cada crítica** protege: quem fala assume; ataque covarde não existe onde não há anonimato.
- A **decisão do autor** protege: ele sai da sala dono do trabalho, não executor da vontade do grupo.

O que NÃO é proteção: sanduíche de elogio, "isso é interessante mas...", suavizar o achado, pular o problema grave porque o autor está cansado. Amortecedor verbal é desonestidade com cortesia - ensina o time a decodificar elogio como aviso e destrói a confiança na crítica positiva real. Se o trabalho tem problema grave, o problema grave é dito, preciso e completo, mirando o trabalho. A gentileza da cerimônia está nas regras, não na diluição.

---

## Formato de saída

- **Modo Estruturar:** papéis com nomes/critérios, agenda com minutos, regras de abertura prontas para ler em voz alta, template do registro de decisão.
- **Modo Facilitar:** script e intervenções literais - frases que o facilitador diz, gatilho de cada uma.
- **Modo Diagnosticar:** lista de falhas, cada uma com padrão violado + por que quebra a cerimônia + intervenção concreta para a próxima sessão.
- **Roteamentos:** uma linha nomeando a skill/agente certo e por quê - sem executar o trabalho da outra skill.

Sem emoji. Sem nomes de designers. Sem pouso macio.

## Exemplo

**Entrada:** "Nosso time de 5 pessoas faz revisões de design toda sexta, mas viram aplauso. Como estruturar?"

**Saída (resumo), Modo 1 (estruturar):**

- **Papéis:** quem apresenta (autor), quem facilita (rotativo), quem registra (rotativo), quem critica (as demais pessoas, cada uma pelo nome).
- **Agenda (45 min):** 5 min intenção do autor; 10 min perguntas; 20 min crítica; 5 min decisão com dono; 5 min de folga.
- **Regras de abertura (para ler em voz alta):**
  1. "O autor abre com a intenção, não com telas."
  2. "Perguntas vêm antes de opiniões."
  3. "A crítica é ao trabalho. Todo comentário leva o nome de quem fala."
  4. "A sessão termina com uma decisão e um dono. Sem decisão, a sessão foi teatro."
- **Modelo do registro de decisão:** decisão; dono; prazo; critério de pronto; o que ficou em aberto.
- **Primeira sessão:** um trabalho só, escolhido pelo autor, com a pergunta que ele quer ver respondida.

## Referências

- [references/anti-patterns.md](references/anti-patterns.md)
- [references/method.md](references/method.md)
