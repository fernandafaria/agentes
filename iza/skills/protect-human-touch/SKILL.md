---
name: protect-human-touch
description: "Decide what to automate, what to assist and what to protect as human-only, returning an automate, assist, protect matrix with a reason per decision. Use when adding AI to a workflow. Not for agent autonomy levels (aspasia calibrate-trust)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# protect-human-touch

## Quando usar

- **Use quando:** Ao colocar IA em um fluxo, para decidir o que automatizar, assistir ou proteger.
- **Não use quando:**
  - O foco é quanto o agente pode agir sozinho: use [`aspasia/calibrate-trust`](../../../aspasia/skills/calibrate-trust/SKILL.md)
- **Entrada:** o fluxo de trabalho onde a IA vai entrar.
- **Saída:** matriz automatizar, assistir, proteger com o motivo de cada decisão.

## Your Task
**Input:** Feature ou fluxo de usuário com pontos de decisão
**Output:** Matriz com 3 categorias por decisão:

### AUTOMATE
A IA pode decidir e executar. Critério: reversível, baixo risco, preferência pessoal.
Ex: Ordenar feed, sugerir música, filtrar spam.

### ASSIST
A IA propõe, o humano decide. Critério: requer julgamento contextual, moderado risco.
Ex: Sugerir resposta de email, recomendar investimento, destacar anomalia.

### PROTECT
Exclusivamente humano. IA não intervém. Critério: irreversível, alto risco, subjetividade crítica.
Ex: Demitir alguém, diagnosticar doença, decidir fim de vida, criar arte autoral.

## Rules
- Nunca "automatize tudo que puder" - automation maximalism é negligência; a classificação é por decisão, não por atacado.
- Nunca PROTECT com justificativa fraca - se é protegido, explique por quê (critério: reversibilidade, risco, subjetividade, contexto).
- Toda decisão AUTOMATE tem undo/correção.
- Toda decisão ASSIST mostra reasoning pro humano decidir (e override quando a IA age por default).
- Cada classificação carrega justificativa baseada em critério, não em intuição solta.

Sem emoji. Sem nomes de designers.

## Referências

- [references/anti-patterns.md](references/anti-patterns.md)
- [references/method.md](references/method.md)
