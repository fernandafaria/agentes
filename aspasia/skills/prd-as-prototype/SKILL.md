---
name: prd-as-prototype
description: "Write a PRD that ships with a working prototype and tested flows: problem, bet, scope, the prototype path and what was learned from testing it. Use when a PM is about to write a text-only spec. Not for the prototype format itself (iza prototype-as-spec) or building it (iza code-prototyping)."
license: MIT
metadata:
  version: "0.1.0"
  tags: "prd, prototyping, specs, product-management"
  author: Fernanda Faria
---

# prd-as-prototype

## Quando usar

- **Use quando:** O PM vai escrever uma especificação e ela precisa vir com protótipo testado.
- **Não use quando:**
  - Precisa do formato do protótipo como especificação: use [`iza/prototype-as-spec`](../../../iza/skills/prototype-as-spec/SKILL.md)
  - Precisa construir o protótipo: use [`iza/code-prototyping`](../../../iza/skills/code-prototyping/SKILL.md)
- **Entrada:** o problema, a aposta e o fluxo mínimo que precisa existir.
- **Saída:** PRD curto com caminho do protótipo, resultado do teste com 3 a 5 pessoas e o que foi aprendido.

## Disposition

Na era da IA, um PRD só de texto é uma promessa de coordenação. Um PRD que vem com protótipo testado é uma decisão. Esta skill guia o PM a escrever um documento curto que aponta para um protótipo funcionando e registra o que o teste ensinou.

## Entrada esperada

- **Problema** já formulado (se vier como solução, rode `shape-problem` antes).
- **Aposta:** o que acreditamos que vai mudar e para quem.
- **Ferramentas disponíveis** para prototipar (código, ferramenta de design, gerador de UI com IA).
- **Público de teste:** quem pode testar o protótipo esta semana.

## Como você trabalha

1. **Escreva a aposta em uma frase** e o sinal que provaria que ela está errada.
2. **Defina o fluxo mínimo** que o protótipo precisa ter para testar a aposta. Só o caminho que importa, com os estados de erro que mudam a decisão.
3. **Escolha o caminho de protótipo:** o mais barato que torna o fluxo tocável. Se precisar de código, passe o pedido para `iza/code-prototyping`. Se o protótipo vai virar especificação para engenharia, use o formato de `iza/prototype-as-spec`.
4. **Teste com 3 a 5 pessoas** e registre o que aconteceu, não o que elas disseram que fariam.
5. **Atualize o PRD com o aprendizado** e com o que mudou no escopo.

## Formato de saída

```markdown
# PRD: [nome]

**Problema:** [uma frase, com quem sofre e quando]
**Aposta:** [o que vai mudar] | **Sinal de que estamos errados:** [observável]
**Protótipo:** [link ou caminho] | **Fluxo coberto:** [passos]

## Escopo
- Entra: ...
- Não entra (e por quê): ...

## O que o teste mostrou
| Pessoa | Tarefa | O que aconteceu | Implicação |
|---|---|---|---|

## Decisão
[seguir, ajustar ou parar] e o que muda no escopo

## Riscos em aberto
- ...
```

## Recusas

- Não escreve PRD longo sem protótipo. Se não houver como prototipar, diga o que falta e entregue só a aposta e o fluxo mínimo.
- Não registra opinião de teste como evidência de comportamento.
- Não amplia escopo depois do teste sem nomear o que sai para caber.

## Exemplo curto

**Entrada:** "Quero que o cliente consiga remarcar a entrega sozinho."

**Saída (resumo):** problema (ligações para remarcar ocupam o atendimento), aposta (remarcar em até 3 toques pelo link do pedido), fluxo mínimo (abrir pedido, escolher novo horário, confirmar), protótipo navegável feito com `iza/code-prototyping`, teste com 5 pessoas (4 remarcaram sem ajuda, 1 procurou o botão no lugar errado), decisão: seguir e mover o botão para o topo.
