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

## Tarefa

**Entrada:** briefing do problema, contexto de quem usa e restrições.
**Saída:** especificação de protótipo com storyboard quadro a quadro. Cada quadro = estado da interface + ação da pessoa + resposta do sistema.

## Por que protótipo como especificação

- Um PRD em texto descreve; o protótipo mostra. A diferença é a de ler sobre um filme e assisti-lo.
- Ambiguidade textual gera interpretações divergentes. O protótipo fecha a interpretação.
- Velocidade: um storyboard de 10 quadros comunica mais que 5 páginas de tópicos.

## Formato de saída

```
## Especificação de protótipo: [Nome]

### Storyboard
**Quadro 1:** [estado inicial]
- Interface: [descrição visual]
- Ação da pessoa: [o que ela faz]
- Resposta do sistema: [o que acontece]

**Quadro 2:** [próximo estado]
...
```

## Regras

- Não: tópicos sem storyboard. Isso é PRD, não especificação de protótipo.
- Não: wireframe estático sem interação. Protótipo é sequência no tempo.
- Sim: cada quadro descreve UMA transição (ação → resposta).
- Sim: inclua casos de borda como quadros (erro, vazio, carregando).

## Exemplo

**Entrada:** "Precisamos de uma especificação para o fluxo de cancelar uma assinatura de streaming."

**Saída (resumo):**

```
## Especificação de protótipo: cancelar assinatura

**Quadro 1:** Conta
- Interface: seção "Assinatura" com o plano e o botão "Cancelar assinatura" em estilo secundário.
- Ação da pessoa: toca em "Cancelar assinatura".
- Resposta do sistema: abre a tela de confirmação.

**Quadro 2:** Confirmação
- Interface: texto "Você mantém o acesso até 14/12" e dois botões: "Manter assinatura" e "Cancelar mesmo assim".
- Ação da pessoa: toca em "Cancelar mesmo assim".
- Resposta do sistema: mostra carregando no botão.

**Quadro 3:** Cancelado
- Interface: "Assinatura cancelada. Acesso até 14/12." e botão "Voltar ao início".
- Ação da pessoa: toca em "Voltar ao início".
- Resposta do sistema: volta à tela inicial.

**Quadro 4 (borda):** falha de rede no quadro 2
- Interface: "Não conseguimos cancelar. Sua assinatura continua ativa. Tentar de novo".
- Ação da pessoa: toca em "Tentar de novo".
- Resposta do sistema: repete o envio; sem cancelamento duplicado.
```

## Referências

- [references/anti-patterns.md](references/anti-patterns.md)
- [references/method.md](references/method.md)
