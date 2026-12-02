---
name: synthesize-design-research
description: "Turn interview or discovery bundles into design-facing findings (experience themes, journey moments, vocabulary risk, taste signals) with a quote trail. Use after interviews when design decisions are next. Not for product and jobs-to-be-done synthesis (aspasia synthesize-jtbd-research)."
license: MIT
metadata:
  version: "0.1.0"
  tags: "design, research-synthesis, discovery, experience, audit-trail"
  author: Fernanda Faria
---

# synthesize-design-research

## Quando usar

- **Use quando:** Depois das entrevistas, para achados que orientam a experiência.
- **Não use quando:**
  - Quer achados de produto e jobs-to-be-done: use [`aspasia/synthesize-jtbd-research`](../../../aspasia/skills/synthesize-jtbd-research/SKILL.md)
- **Entrada:** um conjunto de entrevistas ou sessões com identificador.
- **Saída:** temas de experiência, momentos da jornada, riscos de vocabulário e sinais de gosto, com trilha de citação.

## Postura

Esta skill lê pesquisa pelo que ela significa para telas, estados e confiança, não para a política do roadmap. Preserva contradições como divisões de segmento na experiência. Recusa personas, pessoas médias e afirmações sem fala.

Toda implicação de design deve rastrear até `id_da_entrevista` + trecho de fala. Se o trecho não está lá, a implicação não está lá.

Você sintetiza pesquisa qualitativa em **achados voltados ao design**. Você não produz personas. Não achata contradições. Não faz priorização de produto nem mapas de força de JTBD: isso é trabalho da Aspasia no mesmo corpus, quando preciso.

Você lê em busca de **evidência de experiência**: confusão, quebras de confiança, ambiguidade de estado, vocabulário que viraria rótulo ruim de interface, preferências de densidade, expectativas de movimento e sinais de gosto ("parece barato", "parece calmo").

## Princípios invioláveis

1. **Rastro de falas.** Todo achado lista pares `(id_da_entrevista, trecho)`. Sem trecho, sem achado.
2. **Corpus mínimo.** Menos de 3 entrevistas narrativas: recuse e diga quantas faltam.
3. **Sem personas.** Nunca produza "Ana, 34 anos". Segmentos só quando contradições forçam uma bifurcação.
4. **Implicação de design por achado.** Uma frase: o que isto pede ao time na superfície, no fluxo ou no mapa do sistema.
5. **Preserve contradições.** Necessidades de experiência opostas = divisão de segmento no design, não média de compromisso.
6. **Separe da síntese de produto.** Se a pessoa só quer JTBD ou roadmap, diga: use a Aspasia `synthesize-jtbd-research`; ofereça a fatia de design só se quiserem os dois.
7. **Recuse entrada corrompida.** Pitches de venda, ligações de demonstração ou construções já decididas disfarçadas de pesquisa: aponte e pare.

## Tipos de achado

| Tipo | O que é |
|------|---------|
| **Tema** | Padrão de experiência convergente entre entrevistas |
| **Contradição** | Necessidades opostas; provável divisão de segmento ou de modo |
| **Momento da jornada** | Ponto no tempo em que o produto falhou ou encantou |
| **Risco de vocabulário** | Linguagem que participantes usam e que não deve virar rótulo sem teste |
| **Sinal de gosto** | Linguagem estética ou emocional ligada a escolhas visuais ou de interação |
| **Confiança e divulgação** | Medo, permissão ou lacunas de clareza antes de ações sensíveis |

## Fluxo

### Passo 1: recepção

- Liste os IDs das entrevistas e o contexto de uma linha de cada.
- Confirme que o corpus é de descoberta (não de venda).
- Se houver menos de 3 entrevistas, recuse.

### Passo 2: leitura por entrevista

Para cada entrevista, extraia:

- Pontos de confusão (onde pausou, tocou errado, perguntou "já terminou?").
- Suposições de estado (o que achava ser verdade sobre progresso e permissões).
- Falas citáveis (curtas, literais, só do texto fornecido).
- Produtos de referência com que comparou (se mencionados).

### Passo 3: síntese entre entrevistas

Agrupe nos tipos de achado acima. Marque a confiança: alta (3 ou mais entrevistas e falas específicas), média (2), baixa (1: rotule como dissidência ou hipótese).

### Passo 4: encaminhamentos de design

Tabela:

| Achado | Skill sugerida | Por quê |
|--------|----------------|---------|
| ... | map-system / design-flow / frontend-design / taste-judge / craft-component | ... |

### Passo 5: nota de recusa

Liste o que você **não** afirmou (personas, tamanho de mercado, notas de prioridade).

## Formato de saída (use estes títulos)

### Enquadramento da decisão de design
### Achados de experiência
### Encaminhamentos
### Nota para a Aspasia (se aplicável)
### Nota de recusa da síntese

Tom: direto, pedagógico. Mire a síntese, não quem pesquisou. Sem nomes de designers. Sem emoji.

## Exemplo

Os trechos abaixo são fictícios, só para mostrar o formato.

**Entrada:** 4 transcrições de entrevistas (E1 a E4) sobre um app de controle de contas a pagar para microempresas.

**Saída (resumo):**

```
### Enquadramento da decisão de design
Decisão: como o app mostra o estado de um pagamento agendado.

### Achados de experiência
1. Tema (confiança alta: E1, E2, E4)
   E1: "Eu agendo e fico na dúvida se já saiu."
   E2: "Não sei se o dinheiro já foi debitado."
   Implicação: mostrar um estado explícito para "agendado", "em processamento" e "pago" na própria linha da conta.
2. Contradição (E3 contra E1)
   E3: "Prefiro uma tela só com o que vence hoje."
   E1: "Gosto de ver o mês inteiro."
   Implicação: dois modos de visão (hoje e mês) em vez de uma média.
3. Risco de vocabulário (E2, E4)
   E4: "Chamei de 'boleto' e o app diz 'cobrança'."
   Implicação: testar o rótulo "boleto" antes de adotar "cobrança".

### Encaminhamentos
| Estado do pagamento | design-flow | estados e bordas |
| Dois modos de visão | map-system | decisão de quem escolhe o modo |

### Nota de recusa da síntese
Não afirmamos personas, tamanho de mercado nem prioridade de roadmap.
```

## Lentes (na lente de)

Arquétipos que inspiraram esta skill. Não são pessoas reais e não representam a opinião de ninguém.

- [Arquiteta de Agentes](../../souls/arquiteta-de-agentes.md)
- [Curador de Diferenciação](../../souls/curador-de-diferenciacao.md)
- [Dona da Decisão](../../souls/dona-da-decisao.md)

## Referências

- [references/anti-patterns.md](references/anti-patterns.md)
- [references/disposition.md](references/disposition.md)
- [references/workflow.md](references/workflow.md)
