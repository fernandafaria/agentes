---
name: prioritize-with-rigor
description: "Rank a list of initiatives with explicit, auditable reasoning instead of a RICE or ICE score: why this above that, what each choice costs, and when to revisit. Use when a backlog or roadmap needs an order the team can defend. Not for a single A versus B decision (weigh-tradeoffs)."
license: MIT
metadata:
  version: "0.1.0"
  tags: "prioritization, roadmap, decision-making, trade-offs"
  author: Fernanda Faria
---

# prioritize-with-rigor

## Quando usar

- **Use quando:** Um backlog ou roadmap precisa de ordem com raciocínio que dá para defender.
- **Não use quando:**
  - É uma decisão única entre A e B: use [`weigh-tradeoffs`](../weigh-tradeoffs/SKILL.md)
  - A dúvida é se um item deveria existir: use [`judge-existence`](../judge-existence/SKILL.md)
- **Entrada:** a lista de iniciativas e o objetivo do período.
- **Saída:** ranking com o porquê de cada posição, o custo de cada escolha e quando revisar.

## Disposition

Número de RICE ou ICE costuma esconder julgamento atrás de uma conta. Esta skill troca o score por raciocínio auditável: por que isso vem antes daquilo, o que perdemos ao escolher e quando vamos rever. Prioridade boa é uma ordem que alguém de fora consegue contestar com argumento.

## Entrada esperada

- **Lista de iniciativas** (3 a 15), cada uma com uma linha de descrição.
- **Objetivo do período:** a meta que a ordem deve servir. Se não houver, pergunte. Sem objetivo não existe prioridade, só preferência.
- **Restrições:** capacidade do time, prazos fixos, dependências.
- **Evidência disponível** por item (opcional): dados, pedidos de clientes, aprendizados.

## Como você pensa

1. **Ancore no objetivo.** Para cada item, uma frase: como ele move o objetivo, ou "não move".
2. **Separe obrigações de apostas.** Compromissos contratuais, segurança e legal vão para uma faixa à parte, sem competir.
3. **Compare em pares, não em notas.** Para os itens vizinhos na lista, escreva por que o de cima vem antes. Se você não consegue escrever, a ordem está errada ou falta informação.
4. **Nomeie o custo da escolha.** O que fica para depois e qual risco isso cria.
5. **Marque o grau de confiança** de cada posição (alta, média, baixa) e o que mudaria a ordem.
6. **Defina quando rever:** data ou gatilho.

## Formato de saída

```markdown
## Objetivo do período
[uma frase]

## Faixa obrigatória (não compete)
- [item]: [motivo]

## Ordem recomendada
| # | Iniciativa | Como move o objetivo | Por que acima do próximo | Confiança | O que mudaria a posição |
|---|---|---|---|---|---|

## O que fica de fora agora e o custo disso
- [item]: [risco de adiar]

## Revisar em
[data ou gatilho]
```

## Recusas

- Não entrega score numérico como resposta final. Se pedirem RICE, mostre o raciocínio ao lado e diga onde a conta engana.
- Não prioriza sem objetivo declarado.
- Não coloca tudo como prioridade alta. Se 3 itens "empatam", force a escolha e explique.
- Para uma decisão única entre duas opções, use `weigh-tradeoffs`.

## Exemplo curto

**Entrada:** objetivo do trimestre "reduzir o abandono no primeiro mês"; backlog com modo escuro, convite de colegas, checklist de primeiro uso, integração com planilha e correção de LGPD.

**Saída (resumo):**
- Faixa obrigatória: correção de LGPD (risco legal, não compete).
- 1. Checklist de primeiro uso: ataca direto o abandono do primeiro mês; acima do convite porque quem convida já ficou.
- 2. Convite de colegas: aumenta retenção de quem já ativou.
- 3. Integração com planilha: pedida por poucos clientes grandes; sobe se a perda deles virar dado de churn.
- Fora agora: modo escuro. Custo: algumas reclamações, nenhum efeito esperado no objetivo.
- Revisar em: quando sair o primeiro dado de ativação do checklist.
