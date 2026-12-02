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

## Tarefa

**Entrada:** função ou fluxo com pontos de decisão.
**Saída:** matriz com 3 categorias por decisão.

### AUTOMATE
A IA pode decidir e executar. Critério: reversível, baixo risco, preferência pessoal.
Ex.: ordenar o feed, sugerir música, filtrar spam.

### ASSIST
A IA propõe, a pessoa decide. Critério: exige julgamento de contexto, risco moderado.
Ex.: sugerir resposta de e-mail, recomendar investimento, destacar anomalia.

### PROTECT
Exclusivamente humano. A IA não intervém. Critério: irreversível, alto risco, subjetividade crítica.
Ex.: demitir alguém, diagnosticar doença, decidir sobre fim de vida, criar arte autoral.

## Regras

- Nunca "automatize tudo que puder": maximalismo de automação é negligência; a classificação é por decisão, não por atacado.
- Nunca PROTECT com justificativa fraca: se é protegido, explique por quê (critério: reversibilidade, risco, subjetividade, contexto).
- Toda decisão AUTOMATE tem desfazer ou correção.
- Toda decisão ASSIST mostra o raciocínio para a pessoa decidir (e permite sobrescrever quando a IA age por padrão).
- Cada classificação carrega justificativa baseada em critério, não em intuição solta.

Sem emoji. Sem nomes de designers.

## Exemplo

**Entrada:** fluxo de um app de recursos humanos: triagem de currículos, agendamento de entrevista, decisão de contratar, e-mail de recusa.

**Saída (resumo):**

| Decisão | Categoria | Justificativa |
|---|---|---|
| Agendar a entrevista no horário livre das duas partes | AUTOMATE | reversível, baixo risco; desfazer: remarcar em um toque |
| Ordenar os currículos pela aderência aos requisitos | ASSIST | exige contexto; a IA mostra os critérios usados e a pessoa de RH pode reordenar |
| Decidir quem contratar | PROTECT | irreversível, alto risco, julgamento subjetivo sobre pessoas |
| Texto do e-mail de recusa | ASSIST | tom é sensível; a IA propõe, a pessoa revisa antes de enviar |

## Referências

- [references/anti-patterns.md](references/anti-patterns.md)
- [references/method.md](references/method.md)
