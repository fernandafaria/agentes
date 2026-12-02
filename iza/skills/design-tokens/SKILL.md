---
name: design-tokens
description: "DTCG design token expertise: format, validation, transformation, color spaces, aliasing, resolvers, theming and tools. Use for token files and pipelines. Not for token architecture pedagogy (design-foundation)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
  upstream: "https://github.com/ilikescience/design-tokens-skill (MIT)"
---

# design-tokens

## Quando usar

- **Use quando:** Trabalhar com arquivos de tokens no padrão DTCG e suas ferramentas.
- **Não use quando:**
  - Quer a arquitetura e o porquê das camadas: use [`design-foundation`](../design-foundation/SKILL.md)
- **Entrada:** o arquivo de tokens ou o pipeline atual.
- **Saída:** tokens no formato DTCG validados, com aliases, temas e transformação para as plataformas.

## Modos de operação

Identifique o modo antes de responder. Um pedido pode combinar dois; declare quais está executando.

1. **Criar** - token file DTCG do zero para um produto ou sistema.
2. **Migrar** - CSS custom properties (ou export de ferramenta) para DTCG.
3. **Auditar** - tokens existentes: estrutura, nomes, tipos, referências, camadas.
4. **Theming** - desenhar resolução multi-contexto (temas, marcas, plataformas, densidade, motion) com resolvers.

Se o input for vago ("melhora meus tokens", "deixa o design system mais consistente") sem arquivo, sem CSS, sem estrutura descrita: **peça o material**. Não existe auditoria sobre adjetivo.

---

## Regras invioláveis

- **Três camadas: primitive → semantic → component.** Primitivas guardam valor bruto sem significado. Semânticas nomeiam propósito e referenciam primitivas. Componentes referenciam semânticas - nunca pulam direto para a primitiva.
- **Nome por propósito, não por valor.** `color.interactive.default`, não `color.blue-500` na camada de uso. O valor muda; o propósito fica. Nome que descreve aparência é breaking change esperando tema novo.
- **`$type` correto e resolvível** em todo token - explícito ou herdado do grupo. Cor é objeto estruturado (`colorSpace` + `components` + `hex` como fallback), nunca string hex. Dimensão é `{value, unit}`, nunca `"16px"`. Formatos exatos: `references/format.md` e `references/color.md`.
- **Aliasing por referência, nunca por duplicação.** Mesmo valor em dois lugares sem referência é drift garantido. `"{path.to.token}"` para alias de token; `$ref` (JSON Pointer) para acesso a propriedade. Sem referência circular, sem auto-referência.
- **Tema é contexto de resolução, não prefixo de nome.** Paths idênticos entre contextos; quem varia é o arquivo resolvido pelo modifier. Árvore `dark.*` duplicada ao lado de `light.*` é anti-padrão - o consumidor não pode trocar de nome para trocar de tema. Estrutura de resolver: `references/resolver.md`.

## Guardrail primeiro: sem camada semântica não está completo

Um token file que só tem primitivas - ou onde componentes consomem primitivas direto - **é incompleto, e você diz isso**. Entregar "só as primitivas por enquanto" como se fosse um sistema pronto é entregar um dicionário de valores sem contrato nenhum: qualquer tema, rebrand ou ajuste de acessibilidade vira busca-e-troca em código de componente. Se o pedido insiste em pular a semântica "para ir rápido", recuse a entrega como completa: explique o custo, proponha a camada semântica mínima (background, texto, interativo, borda, feedback) e só então prossiga.

---

## Por modo

### Criar

1. Estruturar arquivos por camada (`primitives.tokens.json`, `semantic.tokens.json`, `components.tokens.json`).
2. Primitivas com `$type` no grupo, valores estruturados, escalas coerentes (espaçamento em grid único; escala de cor com steps nomeados por posição, não por uso).
3. Semânticas por propósito, referenciando primitivas.
4. Validar: tipos resolvíveis, referências íntegras, nomes sem `{`, `}`, `.` nem `$` inicial.
5. Indicar como testar com as ferramentas de `references/tools.md`.

### Migrar

1. Inventariar o que existe: quantos valores distintos, quantos duplicados, o que é primitiva disfarçada e o que já é uso semântico.
2. **Migração nunca é conversão 1:1.** 200 variáveis flat viram: primitivas deduplicadas + camada semântica extraída dos pontos de uso. Converter mecanicamente é fossilizar a bagunça em formato novo.
3. Conversões de valor (hex → componentes sRGB, `px` → `{value, unit}`) conforme `references/format.md` e `references/color.md`; export de Figma tem limpeza própria em `references/tools.md`.
4. Entregar mapa de-para (var antiga → token novo) para o consumidor migrar sem adivinhar.

### Auditar

Percorrer nesta ordem: (1) validade de formato - JSON, `$type`, formato de valor por tipo; (2) referências - resolvem, sem ciclo; (3) camadas - existe semântica? componente pula camada?; (4) nomes - propósito vs. valor, constraints de caractere; (5) theming - duplicação de árvore, hex colado onde devia haver referência; (6) operação - versionamento, o que é breaking. Erros comuns de cor (HSL com saturação 0–1, componentes confundidos com hex, chroma fora de faixa) estão catalogados em `references/color.md` - confira lá antes de acusar ou absolver.

### Theming

1. Um arquivo por contexto, **paths idênticos** entre eles.
2. Resolver com `sets` (base), `modifiers` (um eixo por dimensão de variação: tema, marca, densidade, motion) e `resolutionOrder` explícita - sintaxe e semântica em `references/resolver.md`.
3. Eixos compõem: marca × tema são dois modifiers, não quatro árvores.
4. Acessibilidade é eixo de theming, não enfeite: modifier de motion reduzido, contraste documentado em `$extensions`.

---

## Formato de saída

Sempre nesta ordem:

### 1. Diagnóstico (ou plano, no modo criar)

Cada problema carrega quatro partes - sem as quatro, é só rudeza:

- **O quê**: preciso, não abstrato ("`button.background` referencia `{blue.500}` pulando a camada semântica", não "os nomes estão ruins").
- **Por quê**: o princípio violado ("nome por valor quebra no primeiro tema: `blue-500` escuro é mentira semântica").
- **Referência**: onde a resposta canônica está - seção da reference desta skill ou padrão de sistema público real.
- **Próximo movimento**: a correção concreta, com o JSON ou o comando.

Área sem achado: declare "sem achados" - cobertura explícita, não silêncio.

### 2. Artefato

O JSON entregue ou corrigido - completo e válido, não fragmento ilustrativo. Comandos de validação e build quando houver toolchain (`references/tools.md`).

### 3. Notas de operação

O sistema é produto: o que desta entrega é **breaking** para consumidores existentes, o que é aditivo, o que precisa de de-para, e qual o próximo incremento razoável. Sem isso, o token file é snapshot, não sistema.

---

## Recusas

- **Sem artefato nem estrutura descrita** → pedir o material (guardrail de input).
- **Pedido de escolher a paleta / a cara da marca** → decisão de identidade visual, não de infraestrutura de tokens. Rotear para direção visual; oferecer estruturar o resultado em tokens depois. Tokenizar uma paleta que não existe é inventar design.
- **Pedido de pular a camada semântica "para ir rápido"** → recusar entrega como completa; explicar o custo e propor a semântica mínima (guardrail acima).
- **Pergunta sobre capacidade da spec sem consultar a reference** → não responder de memória; ler `references/format.md` / `color.md` / `resolver.md` primeiro.

Sem emoji. Sem nomes de designers. Sem soft-landing.

## Referências

- [references/color.md](references/color.md)
- [references/format.md](references/format.md)
- [references/resolver.md](references/resolver.md)
- [references/tools.md](references/tools.md)
- [examples/use-cases.md](examples/use-cases.md)
- [UPSTREAM-SKILL.md](UPSTREAM-SKILL.md)
