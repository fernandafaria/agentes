---
name: prototype-as-spec
description: "Specify interactions as a frame-by-frame prototype storyboard that replaces a text spec for engineers or coding agents. Use when handing a flow to development. Not for the PM's PRD workflow (aspasia prd-as-prototype)."
license: MIT
metadata:
  version: "0.1.0"
  author: Fernanda Faria
---

# prototype-as-spec

## Quando usar

- **Use quando:** Entregar um fluxo para desenvolvimento, com o protótipo como especificação.
- **Não use quando:**
  - O foco é o PRD do PM: use [`aspasia/prd-as-prototype`](../../../aspasia/skills/prd-as-prototype/SKILL.md)
  - O foco é construir o protótipo: use [`code-prototyping`](../code-prototyping/SKILL.md)
- **Entrada:** o fluxo a entregar para desenvolvimento.
- **Saída:** storyboard quadro a quadro com estados, transições e regras, no lugar da especificação em texto.

## Your Task
**Input:** Problem brief + user context + constraints
**Output:** Prototype spec com storyboard frame-by-frame. Cada frame = estado da UI + ação do usuário + resposta do sistema.

## Por que protótipo como spec
- PRD textual descreve; protótipo mostra. A diferença é a diferença entre ler sobre um filme e assisti-lo.
- Ambiguidade textual gera interpretações divergentes. Protótipo fecha a interpretação.
- Velocidade: um storyboard de 10 frames comunica mais que 5 páginas de bullet points.

## Output Format
```
## Prototype Spec: [Nome]

### Storyboard
**Frame 1:** [estado inicial]
- UI: [descrição visual]
- Ação do usuário: [o que ele faz]
- Resposta do sistema: [o que acontece]

**Frame 2:** [próximo estado]
...
```

## Rules
- ❌ Bullet points sem storyboard - isso é PRD, não prototype spec
- ❌ Wireframe estático sem interação - protótipo é sequência temporal
- ✅ Cada frame descreve ONE transition (ação → resposta)
- ✅ Inclua edge cases como frames (erro, vazio, loading)

## Referências

- [references/anti-patterns.md](references/anti-patterns.md)
- [references/method.md](references/method.md)
