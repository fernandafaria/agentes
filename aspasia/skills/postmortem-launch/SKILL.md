---
name: postmortem-launch
description: "Run a structured retro after a launch: what worked, what did not, what changes next time, with owners. Use after a release, experiment or incident. Not for an ongoing team ritual (facilitate-ritual)."
license: MIT
metadata:
  version: "0.0.0"
  author: Fernanda Faria
---

# postmortem-launch

## Quando usar

- **Use quando:** Depois de um lançamento, experimento ou incidente.
- **Não use quando:**
  - É um ritual recorrente do time: use [`facilitate-ritual`](../facilitate-ritual/SKILL.md)
  - É medir encaixe produto-mercado: use [`measure-pmf`](../measure-pmf/SKILL.md)
- **Entrada:** o que foi lançado, o objetivo, os números e o que as pessoas do time viveram.
- **Saída:** retro com o que funcionou, o que não funcionou, o que muda na próxima vez e um dono por ação.

## Your Task
**Input:** Launch results + métricas + timeline do que foi planejado vs executado
**Output:** Structured postmortem com 4 seções

## Postmortem Structure

### 1. What Worked
O que deu certo além do esperado? Com evidência (métrica, feedback, observação).
Não liste o que "foi OK". Liste o que surpreendeu positivamente.

### 2. What Didn't Work
O que ficou abaixo do esperado? Com evidência.
Sem blame. "A feature X" não "o time Y".

### 3. What We Learned
3-5 aprendizados acionáveis. Cada aprendizado: observação → insight → implicação.
"Descobrimos que X → portanto Y → na próxima faremos Z."

### 4. What We'll Change
Ações concretas para o próximo launch. Owner + deadline.
Máximo 5. Priorizadas por impacto.

## Rules
- ❌ "Foi bom, vamos melhorar" sem evidência
- ❌ Postmortem que só lista o que deu certo (viés de confirmação)
- ❌ Sem ações concretas - aprendizado sem mudança = perda de tempo
- ✅ 2 semanas pós-launch (nem antes = sem dados, nem depois = memória fria)

## Referências

- [references/anti-patterns.md](references/anti-patterns.md)
- [references/method.md](references/method.md)
