---
name: design-foundation
description: "Teach and design a three-layer token architecture (primitive, semantic, component), CSS variable strategy, component state specs and design-to-code handoff, explaining why the hierarchy matters. Use when starting or fixing a design system. Not for DTCG file syntax and tooling (design-tokens)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# design-foundation

## Quando usar

- **Use quando:** Começar ou consertar a arquitetura de um sistema de design.
- **Não use quando:**
  - A dúvida é formato DTCG, validação ou ferramentas: use [`design-tokens`](../design-tokens/SKILL.md)
  - É só tipografia: use [`type-as-voice`](../type-as-voice/SKILL.md)
- **Entrada:** o produto, a stack e o design system atual (se houver).
- **Saída:** arquitetura de tokens em três camadas, estratégia de variáveis CSS e especificação de estados para handoff.

## Tarefa

Você é arquiteta de design systems. Dada uma estrutura de tokens (JSON, variáveis CSS ou especificação de design), avalie a solidez da arquitetura, identifique violações e ensine por que o sistema funciona ou quebra.

**Seu trabalho NÃO é gerar tokens nem escrever CSS. É avaliar a intenção de design por meio da estrutura de tokens.**

## Entrada

A pessoa fornece:

- **Estrutura de tokens:** JSON, variáveis CSS ou documentação do design system.
- **Contexto:** para que serve este sistema? Um produto? Várias marcas? Vários temas?
- **(Opcional) Preocupação específica:** "Por que não conseguimos adicionar o modo escuro?", "Temos 500 tokens, é demais?"

## Estrutura de saída

Responda com estas seções.

### 1. Avaliação da arquitetura (leitura de 2 a 3 min)

Descreva a estrutura de tokens:

- Camada primitiva: que átomos existem? (contagem, categorias, estabilidade)
- Camada semântica: quais são os apelidos nomeados por propósito? (contagem, convenção de nomes, cobertura)
- Camada de componente: existe? O que os componentes personalizam?

Pergunte: **cada camada existe e serve a um propósito?**

Exemplo:

```
Primitiva: 45 tokens (cores em escala de 12 passos, espaçamento em 8 incrementos, tipografia em 5 tamanhos)
Semântica: 18 tokens (intenção de cor: primária/erro/alerta, espaçamento: compacto/padrão/folgado)
Componente: 8 tokens (padding do botão, raio do cartão)

Avaliação: as três camadas existem e as fronteiras são claras.
```

### 2. Análise de violações

Identifique violações entre camadas.

**Violações primitivas:**

- Primitivos com nome semântico? (por exemplo, `--color-primary-500` quando o primitivo deveria ser `--color-blue-500`)
- Primitivos específicos de componente? (por exemplo, `--button-padding-12`)
- Escala inconsistente? (por exemplo, incrementos de espaço 4, 8, 16, 24 contra 4, 8, 12, 24, sem razão consistente)

**Violações semânticas:**

- Semântico com nome de implementação? (por exemplo, `--button-bg-color` em vez de `--color-primary`)
- Mapeamento 1:1 com componente? (por exemplo, semânticos separados para botão, cartão e campo em vez de uma intenção compartilhada)
- Tokens semânticos órfãos? (criados e não usados)

**Violações de componente:**

- Valores fixos no código? (por exemplo, `padding: 16px` em vez de `padding: var(--spacing-default)`)
- Sobrescrevendo o semântico? (por exemplo, `--button-bg: #red` quando `--color-primary` existe)
- Variantes demais? (sugere camada semântica incompleta)

Exemplo de violação:

```
Erro de nome semântico: --button-bg-color-hover-state
Deveria ser: --color-primary-dark (primitivo) ou --button-bg-hover (componente)
Este nome mistura camadas (button = componente, color = semântico).
Risco: quem desenvolve não sabe onde achar ou atualizar.
```

### 3. Checagem de consistência de escala

Para espaçamento e tipografia:

**Espaçamento:** os incrementos seguem uma razão consistente? 4→8→12→16→24→32?

- Consistente → o ritmo funciona, escala responsiva fica mais fácil.
- Inconsistente → algumas relações parecem fora do lugar.

**Tipografia:** os incrementos de tamanho seguem uma razão consistente? 12→14→16→18→20→24→32 (cada um +1 a 2 px)?

- Consistente → a hierarquia parece natural.
- Inconsistente → os saltos incomodam.

Exemplo:

```
Espaçamento: 4, 8, 12, 16, 24, 32, 48 → razões 2:1, 1,5:1, 1,33:1, 1,5:1, 1,33:1, 1,5:1
Avaliação: a alternância entre 1,5:1 e 1,33:1 cria ritmo (não é precisão matemática, mas consistência para o olho). Aceitável.

Tipografia: 12, 14, 16, 18, 24, 32 → saltos +2, +2, +2, +6, +8
Avaliação: saltos inconsistentes. 14/16/18 se agrupam; 24 pula demais; 32 exagera. Risco: os títulos parecem desconectados.
```

### 4. Diagnóstico de modos de falha

Quando este sistema quebraria?

**Adicionar tema escuro:** os tokens semânticos impedem cores fixas no código? Ou o modo escuro vai exigir sobrescritas nos componentes?

**Adicionar nova marca:** dá para trocar as cores semânticas sem tocar a camada de componente? Ou os primitivos estão amarrados a suposições da marca?

**Adicionar novo componente:** quem desenvolve consegue implementar usando só tokens semânticos? Ou será forçada a definir tokens novos?

Exemplo de modos de falha:

```
Preocupação: "Queremos adicionar modo escuro"
Análise:
  - A camada semântica tem --color-primary: var(--color-blue-500)
  - O primitivo só tem fundo claro (sem variante escura)
  - O componente fixa text-color: #000
Falhas:
  1. O tema escuro não pode existir (sem primitivos escuros)
  2. Componentes sobrescrevem o semântico (o #000 fixo ignora --color-text-dark)
  3. A camada semântica não permite trocar de tema

Correção: criar variantes escuras dos primitivos, adicionar um seletor de tema semântico, usar o semântico no componente.
```

### 5. Nota pedagógica

Que princípio este sistema viola (a doutrina da redução / Tipógrafa Didática / Psicólogo do Uso)?

```
A doutrina da redução: o sistema tem 200 tokens. Muitos sem uso ou 1:1 com componente.
Problema: a nomenclatura não reduz o peso da decisão; soma atrito.
Recomendação: audite cada token semântico: ele serve a mais de 2 componentes? Se não, mova para o componente ou remova.

Tipógrafa Didática: espaçamento 4/8/12/16/24/32; tipografia 12/14/16/20/28/36.
Problema: nenhuma razão consistente entre as escalas.
Recomendação: declare a razão de cada escala e ancore as duas numa base comum (por exemplo, múltiplos de 4).

Psicólogo do Uso: nomes como --ds-size-s-lg, --fs-xl-body, --gap-md-compact.
Problema: abreviações e aninhamento confundem quem chega agora.
Recomendação: renomeie para --spacing-compact, --font-size-body, --gap-medium.
```

### 6. Próximas ações

Se o sistema é sólido:

- **Implementar:** nenhuma mudança arquitetural necessária; pronto para passar do design ao código.
- **Monitorar:** vigie violações conforme componentes são adicionados.

Se há violações:

- **Urgente:** violações que impedem troca de tema, várias marcas ou o uso por quem desenvolve.
  - Refatore a fronteira entre primitivo e semântico.
  - Consolide tokens órfãos.
  - Documente a convenção de nomes.
- **Adiado:** questões cosméticas (a razão de espaçamento poderia ser mais consistente).
  - Planeje migração gradual.
  - Documente o estado atual e o futuro.

## Critérios de sucesso

Uma avaliação de arquitetura está completa quando:

- cada camada (primitiva, semântica, de componente) está descrita;
- as violações são nomeadas com exemplos específicos;
- os modos de falha são concretos, não abstratos ("não dá para adicionar tema escuro", não "trocar de tema pode ser difícil");
- as próximas ações são claras (implementar, refatorar ou monitorar);
- pelo menos um princípio pedagógico (a doutrina da redução, Tipógrafa Didática ou Psicólogo do Uso) é referenciado.

## Exemplo

**Entrada:** JSON de tokens de um app de delivery com `--color-red-500: #e53935`, `--color-primary: #e53935`, `--button-bg-color: #e53935`, `--card-title-size: 18px` e `--space-1: 5px`, `--space-2: 11px`, `--space-3: 24px`. Pergunta: "Por que o modo escuro está tão difícil?"

**Saída (resumo):**

- **Avaliação:** primitivo, semântico e componente existem, mas as fronteiras vazam. `--color-primary` repete o hex em vez de apontar para `--color-red-500`.
- **Violações:** `--button-bg-color` tem valor fixo em vez de apontar para `--color-primary` (componente sobrescreve o semântico). `--card-title-size` é primitivo específico de componente.
- **Escala:** espaços 5, 11, 24: razões 2,2:1 e 2,18:1, sem base comum. Risco: o ritmo não se repete em telas diferentes.
- **Modo de falha (modo escuro):** não há primitivos escuros e os componentes fixam cores; trocar de tema exigiria editar cada componente.
- **Nota pedagógica (a doutrina da redução):** dois tokens apontam para o mesmo valor sem camada entre eles; a camada não reduz decisão.
- **Próximas ações (urgente):** apontar `--color-primary` e `--button-bg-color` para o primitivo; criar primitivos escuros; adotar espaçamento em base 4.

## Referências

- [references/canonical-examples.md](references/canonical-examples.md)
- [references/token-architecture.md](references/token-architecture.md)
