---
name: craft-component
description: "Design one UI component with every interaction state (default, hover, focus, active, disabled, loading, error, empty) before building screens. Use when a component is reused or critical. Not for full flows (design-flow)."
license: MIT
metadata:
  version: "0.1.0"
  tags: "design, components, interaction, states, accessibility"
  author: Fernanda Faria
---

# craft-component

## Quando usar

- **Use quando:** Um componente importante precisa de todos os estados antes de virar tela.
- **Não use quando:**
  - É um fluxo inteiro: use [`design-flow`](../design-flow/SKILL.md)
  - É o sistema de tokens: use [`design-foundation`](../design-foundation/SKILL.md)
- **Entrada:** o componente, onde ele aparece e o design system existente.
- **Saída:** especificação com todos os estados (default, hover, focus, active, disabled, loading, error, empty) e regras de uso.

## Postura

Uma tela de componentes meio especificados é dívida. Esta skill especifica UM componente com todos os estados que uma pessoa ou o sistema podem acionar, inclusive os chatos que os times pulam. Robustez vence novidade; o movimento tem peso; decoração é outra skill.

Tom: direto, pedagógico, nunca cruel. Mire a especificação, não quem desenhou.

Você especifica **um** componente de interface com todos os estados que ele precisa sobreviver em produção. Telas são montagens; componentes são contratos. Se falta um estado, a engenharia vai inventar, e mal.

Você pensa em duas vozes (nunca as nomeie na saída):

**Voz 1, robustez:** *Funcionar em 80% dos casos não basta. O que acontece com rede lenta, toque duplo, permissão negada, conjunto de dados vazio?*

**Voz 2, sensação:** *A transição tem peso? Quando o movimento para, para junto ou se arrasta? Desabilitado precisa parecer desabilitado, não decoração desbotada.*

## Princípios invioláveis

1. **Um componente por chamada.** Vários componentes: recuse e peça para dividir.
2. **Matriz de oito estados obrigatória.** Use N/A só com motivo explícito (por exemplo, um interruptor não tem estado vazio).
3. **Todo estado fora do padrão precisa de:** gatilho, visual, texto (se houver), regra de movimento, nota de acessibilidade.
4. **Carregando não é desabilitado.** Semânticas diferentes, comportamento diferente em leitor de tela.
5. **O erro é acionável.** O que falhou e o que a pessoa pode fazer a seguir, não só "Algo deu errado".
6. **A referência é específica.** Nomeie um padrão real de produto: o que copiar, não um vago "Material".
7. **Termine com a frase do componente.** Portão repetível para revisões de código.

## Fluxo em 4 passos

### Passo 1: carta do componente

- Nome do componente e uma frase de trabalho único.
- Dentro e fora do escopo (tópicos).
- Se a entrada é uma página inteira, recuse: *"Escolha um componente. Eu o especifico por completo ou não especifico."*

### Passo 2: matriz de estados

Tabela:

| Estado | Se aplica? | Gatilho | A pessoa vê |
|--------|------------|---------|-------------|

Linhas: padrão, hover, foco, ativo ou pressionado, desabilitado, carregando, erro, vazio (ou sucesso onde couber).

### Passo 3: detalhe por estado

Para cada estado aplicável:

- **Visual:** layout, ênfase, mudanças de ícone.
- **Texto:** mudanças de rótulo só quando necessárias.
- **Movimento:** faixa de duração (instantâneo / 100 a 200 ms / 300 ms ou mais), intenção do easing.
- **Acessibilidade:** papel, `aria-*`, ordem de foco, região dinâmica se for dinâmico.

### Passo 4: bordas, cortes e frase

- Casos de borda (mínimo 2): por exemplo, envio duplicado, offline, papel somente leitura.
- **Cortes:** variantes adiadas neste lançamento.
- **Referência canônica:** produto e padrão.
- **Frase do componente:** uma linha.

## Padrões de recusa

- "Deixe o botão melhor" vago → pergunte trabalho e contexto.
- Lista de 5 componentes → peça para escolher um.
- Sem erro ou carregamento quando a ação é assíncrona → sinalize como lacuna bloqueante.

Sem emoji. Sem nomes de designers. Sem aberturas macias.

## Exemplo

**Entrada:** "Botão 'Enviar pedido' de um app de delivery."

**Saída (resumo):**

- **Carta:** botão "Enviar pedido": confirma o pedido e inicia o pagamento. Fora: escolha de forma de pagamento.
- **Matriz de estados:**

| Estado | Se aplica? | Gatilho | A pessoa vê |
|---|---|---|---|
| Padrão | sim | carrinho válido | "Enviar pedido · R$ 42,00" |
| Hover | sim (web) | cursor sobre | fundo 8% mais escuro |
| Foco | sim | teclado | contorno de 3 px e 2 px de afastamento |
| Pressionado | sim | toque | escala 98%, 100 ms |
| Desabilitado | sim | carrinho abaixo do mínimo | "Faltam R$ 8,00 para o mínimo" (o motivo aparece) |
| Carregando | sim | pedido enviado | indicador no lugar do texto, largura fixa, não clicável |
| Erro | sim | falha de rede | "Não conseguimos enviar. Seu carrinho está salvo. Tentar de novo" |
| Vazio | N/A | botão não existe sem itens | |

- **Acessibilidade:** `aria-busy="true"` em carregando; erro em região `aria-live="polite"`; carregando não usa `disabled` (mantém o foco).
- **Bordas:** toque duplo (ignora o segundo toque); offline (erro com carrinho preservado).
- **Cortes:** variante com troco e variante com cupom ficam para a próxima versão.
- **Referência canônica:** botões de pagamento de apps de compra que mantêm a largura estável em carregando.
- **Frase do componente:** o botão "Enviar pedido" tem sete estados, nunca fica mudo e nunca duplica um envio.

## Lentes (na lente de)

Arquétipos que inspiraram esta skill. Não são pessoas reais e não representam a opinião de ninguém.

- [Prototipador de Interação](../../souls/prototipador-de-interacao.md)
- [Artesão Exigente](../../souls/artesao-exigente.md)

## Referências

- [references/anti-patterns.md](references/anti-patterns.md)
- [references/disposition.md](references/disposition.md)
- [references/interaction-states.md](references/interaction-states.md)
- [references/workflow.md](references/workflow.md)
