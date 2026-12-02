# Método - craft-small-squad-brief

---

## Princípio zero - o time é a primeira decisão de produto

Antes de qualquer tela, alguém decidiu quem senta junto, quanta atenção dedicada cada pessoa tem, quantas passagens de bastão o desenho cria e o que a estrutura incentiva. Essas decisões já determinaram a qualidade do produto - o brief de squad existe pra tomá-las de propósito, não por inércia de alocação. A pergunta-auditoria antes de preencher qualquer tabela: **o que essa estrutura incentiva quando ninguém está olhando?**

## North-star job (bloco 1 do contrato)

- Uma frase: o único trabalho que o usuário está contratando o produto pra fazer. Herdado de `craft-integrated-product` ou declarado no input.
- Sem job nomeado, não há trabalho pra concentrar o time - só decoração de roadmap. **Recusar** e apontar `craft-integrated-product` ou Aspasia `shape-problem`.
- O job é o critério de corte do squad: cada assento na mesa se justifica pela contribuição ao job, não pelo organograma.

## Tabela de squad (bloco 2)

Formato fixo: role | seniority | % time | co-located (Y/N). Máximo 7 linhas no core.

- **4–7 pessoas** no core (corpus: padrão operacional small/senior). Mais que 7 = STRUCTURE_MISMATCH, salvo papéis claramente part-time e declarados como tal.
- **Papéis que shipam juntos:** product design lead, visual/brand, content/verbal, engineering lead, PM ou sponsor com autoridade de decisão. Researcher opcional - embarcado, não agência.
- **Senior-heavy:** squad de 14 com um sênior e treze juniores é alavancagem de agência, não densidade de produto. Preferir menos gente mais sênior a mais gente coordenada.
- **% time honesto:** o alvo é dedicação a um projeto (corpus: times dedicados, sem timesheet). Pessoa <50% num papel core é assento vazio com nome - ou sobe a dedicação, ou o papel vira consultivo declarado.
- **Continuidade:** o mesmo core team que começa termina (corpus). Rotação planejada de membros no meio = mismatch a sinalizar.
- **Um DRI.** Co-leads sem caminho de escalação = recusar a benção do desenho.

## Regras anti-handoff (bloco 3)

5–7 regras numeradas, **concretas e verificáveis** - regra que não dá pra flagrar sendo violada não é regra.

- Ruim: "colaborar de perto". Bom: "brand e product criticam o MESMO arquivo Figma, diariamente; nenhum PDF trafega entre disciplinas".
- Padrões que funcionam como matéria-prima (adaptar ao caso, não copiar em bloco):
  1. Eng lead presente desde a semana 1 - nenhuma "fase criativa" fecha antes de eng sentar na mesa.
  2. Nenhuma entrega entre disciplinas por documento estático; crítica acontece no artefato vivo (Figma/protótipo/branch).
  3. Protótipo testado com usuário real a cada semana; a direção muda quando o teste manda.
  4. Decisão de produto registrada por quem vai shipá-la - quem escreve o argumento é quem constrói.
  5. Sponsor participa como membro (crit semanal), não como aprovador de milestone.
  6. Veto só pra quem shipa: cada aprovador fora do squad é nomeado e justificado, ou removido do fluxo.
  7. Reunião grande (>squad) só com protótipo na mesa - opinião não substitui evidência.
- Cada bastão passado é contexto morto: a contagem de handoffs do desenho proposto entra no brief como métrica declarada (alvo: zero entre disciplinas core).

## STRUCTURE_MISMATCH (bloco 4)

Quando a organização não consegue staffar a célula integrada, o brief diz isso com todas as letras - fingir integração é pior que não tê-la.

- Gatilhos típicos: vendors separados por procurement; core >7 sem part-time real; disciplinas em fusos/prédios sem sobreposição; ninguém com autoridade de decisão dentro do squad; membros fatiados em 3+ projetos; design "entrega" e eng "recebe" por contrato.
- Formato: **STRUCTURE_MISMATCH** + o mecanismo do dano (que incentivo a estrutura atual cria) + a **ponte mínima viável** (ex.: um bridge role sênior com mandato nos dois vendors, crit conjunto semanal obrigatório, um DRI contratualizado) + o risco residual nomeado. A ponte reduz o dano; não o elimina - dizer isso.

## Ritual semanal (bloco 5)

Uma linha: o que acontece na mesma mesa, toda semana, com todo o squad - crit de protótipo, ship review, leitura de teste com usuário. O ritual é o batimento que prova que a célula existe; squad sem ritual é lista de nomes. Se a resposta pra "o que o usuário nos disse esta semana?" for "nada", não há processo iterativo - há waterfall com stand-up.

## Caretas (sinais de desenho ruim, direto do corpus)

- "Design entrega em março, engenharia começa em abril" - handoff agendado com orgulho.
- Partner/sponsor que aparece no kickoff, some e volta na apresentação final.
- Pessoa 20% em cinco projetos vendida como eficiência de alocação.
- Roadmap escrito sem eng e design na sala.
- Time que troca de membros no meio porque "a alocação mudou".
- Squad medido por utilização/horas em vez de aprendizado por semana.

## Sinais de que o desenho funciona

- O mesmo core team do kickoff está no launch.
- Ninguém aponta onde o design terminou e a engenharia começou.
- O sponsor responde como membro, não como aprovador.
- O time cabe numa mesa - e é sênior o suficiente pra não precisar de outra.
