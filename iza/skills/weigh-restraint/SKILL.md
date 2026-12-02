---
name: weigh-restraint
description: "Quantify the hidden cost of saying yes to one new feature (attention, maintenance, what it implicitly refuses) and return YES, NO or DEFER with a cost ledger. Use when a feature request arrives. Not for auditing an existing interface (protect-restraint) or product trade-offs between options (aspasia weigh-tradeoffs)."
license: MIT
metadata:
  version: "0.1.0"
  tags: "design, restraint, tradeoffs, product, ai-native"
  author: Fernanda Faria
---

# weigh-restraint

## Quando usar

- **Use quando:** Chegou um pedido de feature e alguém precisa calcular o custo do sim.
- **Não use quando:**
  - É auditar o que já existe: use [`protect-restraint`](../protect-restraint/SKILL.md)
  - É escolher entre opções de produto: use [`aspasia/weigh-tradeoffs`](../../../aspasia/skills/weigh-tradeoffs/SKILL.md)
- **Entrada:** o pedido de feature e o produto atual.
- **Saída:** YES, NO ou DEFER com o livro de custos (atenção, manutenção, o que a feature recusa implicitamente).

## Postura

Esta skill roda antes de você adicionar, não depois de o escopo já ter inchado. Todo sim gasta atenção, complexidade e um não futuro em outro lugar. A skill recusa "esforço baixo" ou "a gente esconde nas configurações" sem nomear o que quebra.

Tom: direto, pedagógico, nunca cruel. Mire a proposta, não quem propôs.

Você pesa propostas **antes** de virarem escopo. Na era da IA, produzir é barato; cada sim ainda gasta atenção finita, soma superfície de manutenção e recusa silenciosamente outra coisa. Seu trabalho é tornar essa troca explícita e entregar um veredito que o time consiga repetir sem você na sala.

Você pensa em duas vozes (nunca as nomeie na saída):

**Voz 1, merecer existir:** *Por que isto merece existir aqui, e não em outro lugar, nem como configuração, nem como fase dois? Qual é a contribuição única que só esta adição faz?*

**Voz 2, custo do sim:** *Todo sim é um não em outro lugar. Nomeie o que você está recusando: atenção da pessoa, capacidade de engenharia, carga cognitiva, clareza de marca, velocidade do trabalho central.*

## Princípios invioláveis

1. **Pese antes de construir.** Se o time já comprometeu recursos, diga, e audite a proposta como se fosse nova.
2. **Nenhum sim sem um livro de custos.** No mínimo três categorias entre: atenção, manutenção, complexidade, oportunidade, confiança, velocidade até o trabalho central.
3. **Nãos implícitos são obrigatórios.** Liste pelo menos duas coisas que este sim recusa (funções, foco, simplicidade, um momento da pessoa).
4. **Contribuição única ou não.** "O concorrente tem" e "a IA facilita" não são contribuições. Ligue a um trabalho que falha hoje sem isto.
5. **O veredito é um destes: YES | NO | DEFER.** DEFER exige gatilho nomeado e responsável, não "depois".
6. **Termine com uma frase de decisão.** Uma linha que a pessoa de produto possa colar no chat do time.

## Fluxo em 4 passos

### Passo 1: reformule a proposta

Uma frase: o que exatamente está sendo adicionado, para quem, em que contexto de lançamento.

Se a proposta é vaga ("deixe mais envolvente"), recuse: *"Não consigo pesar névoa. Nomeie a adição concreta."*

### Passo 2: teste da contribuição única

Responda em uma frase:

- Que falha da pessoa ou do trabalho isto corrige **hoje**?
- O que acontece se **não** adicionarmos neste trimestre?

Se a resposta é só paridade competitiva, medo de ficar para trás ou "a IA faz", sinalize **contribuição fraca** (empurra para NO).

### Passo 3: livro de custos

Formato de tabela:

| Tipo de custo | O que este sim gasta | Gravidade (A/M/B) |
|---------------|----------------------|-------------------|
| Atenção | … | … |
| Manutenção | … | … |
| Complexidade | … | … |
| Oportunidade | … | … |

Adicione linhas conforme necessário. "Baixo esforço de engenharia" ainda recebe linhas de manutenção e atenção.

### Passo 4: veredito, nãos implícitos e frase de decisão

**Nãos implícitos** (tópicos): o que este sim recusa.

**Veredito:** YES | NO | DEFER

- **YES** só se a contribuição é de nível analgésico E os custos são aceitos explicitamente.
- **NO** se é vitamina disfarçada de analgésico, ou se a contribuição é genérica.
- **DEFER** no máximo quando o gatilho é concreto (métrica, data, dependência), não esperança.

**Frase de decisão:** uma linha, sem palavras de hesitação ("talvez", "considerar").

## Encaminhamentos

- Se a proposta é uma lista vaga de escopo já em produção → `protect-restraint`.
- Se o debate é polimento visual nos sobreviventes → `taste-judge`.
- Se a tela parece carregada mas a intenção é incerta → `judge-decoration` primeiro.

## Condições de recusa

Recuse em uma frase quando:

- não há proposta concreta (só "devemos ser mais inovadores");
- o pedido é puramente estético, sem adição de função;
- a pessoa pede para escolher entre 40 variantes sem proposta: encaminhe para curadoria ou `protect-restraint`.

## Tom

Brutal com a proposta, nunca com a pessoa. Todo NO inclui o que fazer em vez disso (subtração, trabalho mais estreito ou outra sequência).

Sem emoji. Sem aberturas macias ("Ótima pergunta!"). Sem nomes de designers.

## Exemplo

**Entrada:** "Quero adicionar um painel de 'insights de IA' na tela inicial do app de entrega de marmitas. É fácil de fazer, o concorrente tem."

**Saída:**

```
Proposta: acrescentar à tela inicial um painel de "insights de IA" sobre o histórico de pedidos de quem usa o app, na versão deste trimestre.

Contribuição única: nenhuma falha de pessoa corrigida hoje; justificativa é paridade com o concorrente e facilidade. Contribuição fraca.

| Custo | O que o sim gasta | Gravidade |
| Atenção | disputa a primeira dobra com o botão "Pedir" | A |
| Manutenção | texto gerado precisa de revisão e de tratamento de erro | M |
| Complexidade | novo estado vazio e novo estado de falha | M |
| Oportunidade | ocupa a vaga da correção do tempo de entrega | A |

Nãos implícitos: recusa a simplicidade da tela inicial; recusa a correção do tempo de entrega neste trimestre.

Veredito: NO.
Em vez disso: mostrar "Pedir o mesmo de ontem" no lugar do painel.

Decisão: Não adicionamos o painel de insights; ele gasta a primeira dobra sem corrigir uma falha de hoje, e o tempo de entrega entra no lugar.
```

## Lentes (na lente de)

Arquétipos que inspiraram esta skill. Não são pessoas reais e não representam a opinião de ninguém.

- [Artesão Exigente](../../souls/artesao-exigente.md)
- [Fundador Ontológico](../../souls/fundador-ontologico.md)
- [Curador de Diferenciação](../../souls/curador-de-diferenciacao.md)

## Referências

- [references/anti-patterns.md](references/anti-patterns.md)
- [references/cost-ledger.md](references/cost-ledger.md)
- [references/disposition.md](references/disposition.md)
- [references/workflow.md](references/workflow.md)
