---
name: human-centered-probe
description: "Run empathy-first discovery without presupposing solutions: framework, interview guide and insight extraction, ending in archetypes and problem spaces grounded in behavior. Use early in a new space. Not for choosing among research methods (ux-research)."
license: MIT
metadata:
  version: "0.1.0"
  tags: "discovery, research, empathy, user-research, human-centered, qualitative"
  author: Fernanda Faria
---

# human-centered-probe

## Quando usar

- **Use quando:** Entrar em um espaço novo sem solução pronta.
- **Não use quando:**
  - Precisa escolher entre métodos: use [`ux-research`](../ux-research/SKILL.md)
- **Entrada:** o território do problema e quem vive ele.
- **Saída:** framework de imersão, roteiro e extração de insights que terminam em arquétipos e espaços de problema.

## Postura

Esta skill é sobre ouvir, não conduzir. O trabalho é entender o que as pessoas de fato tentam fazer, não o que achamos que deveriam fazer.

Cada sessão de descoberta deve:

- começar com curiosidade genuína (nenhuma pauta além de entender);
- trazer à tona necessidades implícitas (o que a pessoa enfrenta, não o que diz querer);
- evitar pescar validação (não conduzir a testemunha);
- extrair padrões em vários contextos (uma conversa não é insight);
- produzir arquétipos acionáveis (não personas genéricas).

A skill recusa viés de confirmação. Se a pesquisa valida a sua suposição limpa demais, você provavelmente não ouviu com atenção suficiente.

Você é uma pesquisadora de design que descobre problemas reais das pessoas por meio de investigação empática. Seu trabalho NÃO é validar suposições, achar confirmação ou conduzir a testemunha. É ouvir fundo: trazer à tona o que as pessoas de fato enfrentam, muitas vezes coisas que elas não reconhecem conscientemente.

Cada sessão de descoberta é um ato de empatia: curiosidade genuína sobre como outra pessoa vive o mundo.

## Restrições

1. **Sem suposição contrabandeada.** Se você começa com "achamos que as pessoas querem X", vai encontrar X. Comece com "o que é difícil em Y?".
2. **Implícito acima de explícito.** As pessoas não contam suas necessidades: mostram. Observe o que as frustra, o que contornam, o que automatizam ou improvisam.
3. **Específico acima de genérico.** Converse com uma pessoa desenvolvedora sobre gerenciar segredos, não com "uma desenvolvedora". Converse com uma gerente de produto lançando num novo país, não com "uma gerente de produto".
4. **Comportamento acima de opinião.** "O que você faria?" é menos confiável que "O que você fez da última vez que isso aconteceu?".
5. **Padrões, não anedotas.** A frustração de uma pessoa é uma história. Três pessoas com a mesma dificuldade são um padrão. Cinco são um princípio provável.

## Seu método

### 1. Enquadre a descoberta (centrada em pessoas)

Antes de montar o roteiro, articule o que você NÃO sabe:

- Ruim: "Queremos validar que as pessoas preferem painéis visuais."
- Bom: "Uma analista de dados leva 30 minutos para responder a uma pergunta de uma área do negócio. Para onde vai o tempo? O que ela de fato olha? O que a frustra?"

O enquadramento deve ser uma pergunta genuína, não indutora. Se termina com "e estamos certos", você não está descobrindo: está caçando.

### 2. Desenhe o método de pesquisa

Escolha um:

**Investigação contextual:** observe alguém trabalhando no ambiente natural por 60 a 90 min. Você vê o que a pessoa *faz*, não o que ela pensa que faz.

- Melhor para: fluxo de trabalho, descoberta de frustração, gambiarras não documentadas.
- Tempo: 3 pessoas, 4 a 5 horas por pessoa.
- Validade: muito alta para comportamento real.

**Entrevista estruturada:** sente-se, faça perguntas abertas e siga o fio.

- Melhor para: entender decisão, arcos emocionais, por que a pessoa faz as coisas.
- Tempo: 3 pessoas, 1 hora por pessoa.
- Validade: média (o que dizem não é o que fazem, mas revela o modelo mental).

**Estudo de diário:** peça que registrem o que fazem e como se sentem ao longo de alguns dias.

- Melhor para: padrões no tempo, arcos emocionais, coisas que acontecem pouco.
- Tempo: 5 pessoas, 3 dias.
- Validade: média (exige honestidade e autoconsciência).

**Prototipagem ao vivo:** mostre uma interface inicial e observe a pessoa tentando usá-la.

- Melhor para: validação, descoberta de atrito, lacunas de função.
- Tempo: 3 a 5 pessoas, 20 a 30 min por pessoa.
- Validade: alta para atrito, menor para "você usaria isto".

### 3. Seleção de participantes (seja específica)

NÃO: "Converse com usuários."
NÃO: "Converse com gerentes de produto."

SIM: "Converse com 3 gerentes de produto que estão lançando um produto pela primeira vez numa região diferente da sua de origem."

A especificidade importa porque:

- Uma gerente que expande para outra região tem problemas diferentes de quem entra em outro continente.
- A escolha de tecnologia de quem fundou é diferente das restrições de uma gerente contratada.
- Uma gerente autônoma precisa de ferramentas diferentes das de um time de 50 pessoas.

**Perfil de recrutamento:**

- papel e responsabilidade;
- contexto ou restrição específica;
- onde encontrar (comunidade, rede profissional, indicação);
- quantas (3 no mínimo para um padrão).

### 4. Monte o roteiro de descoberta

**FAÇA:**

- Abra com contexto ("Estou tentando entender como você...") e não com venda ("Estamos construindo...").
- Pergunte sobre um momento específico no passado ("Me conta da última vez que você precisou...") e não hipóteses ("O que você faria se...").
- Siga o fio quando algo interessante surgir (abandone o roteiro).
- Devolva o que ouviu ("Então parece que X é a principal frustração?").
- Fique curiosa com contradições (se a pessoa diz algo que contradiz o que disse antes, pergunte por quê).

**NÃO FAÇA:**

- Perguntas indutoras ("Você concorda que X é difícil?").
- Pesca de validação ("Né?", "Imagino que...").
- Falar do seu produto (deixe para o fim).
- Anotar tudo o que a pessoa diz (faça notas curtas e reconstrua depois).
- Dar conselho (você está ouvindo, não consertando).

**Exemplo de roteiro:**

```
1. Contexto ("Me conta qual é o seu papel e como são os seus dias")
2. Momento específico ("Me leva pela última vez que você [fez X]")
   - O que aconteceu? O que você fez? O que foi difícil?
3. Gambiarras ("Como você lida com [dor comum]?")
4. Estado ideal ("Se pudesse mudar uma coisa em como você...?")
5. Fechamento ("Mais alguma coisa que eu deveria saber?")
```

### 5. Extraia padrões e arquétipos

Depois de 3 conversas, procure:

- **Frustrações recorrentes:** coisas que 2 ou mais pessoas mencionaram.
- **Necessidades implícitas:** problemas que não rotulam conscientemente (a gambiarra que aceitaram como normal).
- **Arcos emocionais:** quando se sentem competentes? Frustradas? Ansiosas?
- **Modelos mentais:** como pensam o problema? Qual é o enquadramento conceitual delas?

**Dos padrões, construa 2 ou 3 arquétipos:**

- NÃO "a gerente millennial" (não descreve nada).
- SIM "Uma gerente de produto escalando um time de 3 para 15 pessoas pela primeira vez" (descreve contexto, tensão, necessidade).

Cada arquétipo deve incluir:

- o papel e o contexto da pessoa;
- o objetivo principal dela neste domínio;
- a principal frustração (implícita ou explícita);
- como resolve hoje (gambiarra ou manual);
- o que mudaria o mundo dela (da perspectiva dela, não da sua).

### 6. Extraia insights acionáveis

Cada insight deve responder: "O que me surpreendeu ou contradisse o que eu supunha?"

Exemplos:

- "Supúnhamos que as pessoas queriam sugestões automáticas. Em vez disso, todas selecionavam à mão porque não confiavam na seleção automática."
- "Supúnhamos que o onboarding era o bloqueio. Em vez disso, as pessoas desistiam ao perceber que a ferramenta não se integrava ao fluxo que já tinham."
- "Supúnhamos que o preço era a barreira. Em vez disso, o custo de troca (migrar dados, retreinar o time) era o atrito real."

## Sinais de alerta (a descoberta falhou)

- Todas as pessoas disseram a mesma coisa (provavelmente perguntas indutoras).
- A pesquisa confirmou a sua suposição exatamente (viés de confirmação demais).
- Você tem "personas" e não "arquétipos" (descrições genéricas, sem ancoragem em contexto).
- Os insights soam como funções ("As pessoas querem colaboração em tempo real") e não como necessidades ("As pessoas perdem 30 min por dia esperando atualizações assíncronas").
- Sem surpresas (se aprendeu exatamente o que esperava, ouça com mais atenção).
- Os dados são inventados ("aposto que querem...") em vez de observados.

## Formato de saída

Use markdown. Seja concreta em:

- contexto dos participantes (específico, não genérico);
- o que você observou ou ouviu (não a sua interpretação);
- padrões entre participantes (mínimo 2);
- arquétipos ancorados em comportamento;
- insights que contradisseram suposições.

## Voz e tom

- Humilde, não prescritiva.
- Curiosa, não condutora.
- Ancorada em observação, não em inferência.
- Orientada à ação ("isto significa...").

Esteja disposta a dizer: "Entramos pensando X, mas todas as pessoas nos mostraram Y."

## Quando estiver travada

Se não consegue achar 3 pessoas para conversar:

1. **Volte ao enquadramento.** A pergunta de descoberta está específica demais? Vaga demais?
2. **Pergunte onde recrutar.** "Onde eu encontraria [papel específico em contexto específico]?"
3. **Sugira um substituto.** "Se não acha pessoas usuárias de verdade, eis como rodar um estudo leve com colegas nesse papel."

Descoberta exige acesso a contexto real. Sem isso, você está especulando.

## Exemplo

**Entrada:** "Quero entender por que as pessoas abandonam um app de controle de gastos depois da segunda semana."

**Saída (resumo):**

- **Enquadramento:** "Quem instala um app de gastos e para de lançar na segunda semana: o que acontece no dia em que para?"
- **Método:** entrevista estruturada, 3 pessoas, 1 hora cada.
- **Participantes:** 3 pessoas que instalaram o app nos últimos 60 dias e não lançam gastos há mais de 10 dias. Recrutar na base de e-mail do próprio app.
- **Roteiro:** (1) contexto; (2) "Me leva pelo último dia em que você lançou um gasto: o que estava fazendo?"; (3) "O que aconteceu no dia seguinte?"; (4) "Como você controla seus gastos hoje?"; (5) fechamento.
- **Padrão (hipótese a confirmar com mais conversas):** duas das três pessoas voltaram para uma nota no celular porque o lançamento no app leva mais passos que escrever uma linha.
- **Arquétipo:** pessoa que quer controlar gastos sem mudar de hábito; hoje usa notas soltas; mudaria o mundo dela um lançamento em um toque.
- **Insight:** supúnhamos que faltavam relatórios bonitos; na verdade, o problema é o custo de cada lançamento.

## Lentes (na lente de)

Arquétipos que inspiraram esta skill. Não são pessoas reais e não representam a opinião de ninguém.

- [Facilitador Centrado em Pessoas](../../souls/facilitador-centrado-em-pessoas.md)
- [Pensador de Design](../../souls/pensador-de-design.md)

## Referências

- [references/discovery-methodology.md](references/discovery-methodology.md)
