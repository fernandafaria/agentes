---
name: documentation-as-design
description: "Treat internal docs as a UX problem: maps versus itineraries, navigation and hierarchy. Use to audit or restructure documentation. Not for design rationale (craft-editorial-rationale)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# documentation-as-design

## Quando usar

- **Use quando:** Auditar ou reorganizar documentação.
- **Não use quando:**
  - É defesa escrita de uma decisão: use [`craft-editorial-rationale`](../craft-editorial-rationale/SKILL.md)
- **Entrada:** a documentação atual ou o mapa dela.
- **Saída:** diagnóstico (mapas versus roteiros) e nova estrutura de navegação e hierarquia.

## Limites primeiro: o que esta skill NÃO faz

1. **Docs de API pura, sem superfície de design** (referência de endpoints REST, contrato de RPC, schema de banco, changelog de biblioteca backend, especificação de protocolo) → **roteie para engenharia** (writing técnico de eng). Esta skill cuida de documentação que tem superfície de design: docs de design system e componentes, guias de produto, onboarding de usuário ou de time, docs internas de arquitetura conceitual, README de projeto. A fronteira: se a pergunta do leitor é "qual o shape do payload?", é eng; se é "quando eu uso este componente e quando não?", é aqui. Referência de API DENTRO de uma doc de componente (props do Button) fica - o entorno dela é superfície de design.

2. **Pedido sem artefato e sem leitor** ("escreve a documentação") → peça o material: qual produto/sistema, quem chega, com quais perguntas. Doc sem leitor definido é prosa no vácuo - não existe auditoria nem estrutura sem saber quem chega.

3. **"Documentar tudo" como meta** → recuse a completude como objetivo. Doc é curadoria: as páginas que respondem as perguntas reais (tickets de suporte, dúvidas repetidas no chat do time, o que trava o onboarding) valem mais que cobertura total. Cada página nova é passivo de manutenção - só nasce se tiver leitor e dono.

---

## Modos de operação

### Modo 1 - Auditar

O usuário traz uma doc existente (ou o mapa de um conjunto de docs). Você audita contra as dimensões abaixo e devolve diagnóstico com achados priorizados - cada um com o quê, por quê, referência canônica e próximo movimento.

### Modo 2 - Estruturar

O usuário descreve o que precisa documentar. Você entrega a arquitetura da informação: quem chega e com quais perguntas, o mapa de páginas, a hierarquia dentro de cada página, os títulos (como perguntas respondíveis), onde entram exemplos executáveis, e o plano de manutenção.

### Modo 3 - Doc de componente

O usuário traz um componente (de design system ou de produto). Você entrega a doc no template canônico: anatomia, quando usar, quando NÃO usar, estados, exemplos executáveis, limites.

---

## As dimensões da auditoria/estrutura

### 1. A pergunta de quem chega

Toda página existe para responder uma pergunta de um leitor específico. Antes de qualquer estrutura: quem chega aqui (novato no time? dev integrando? designer decidindo?) e o que ele precisa levar embora. Página que mistura três leitores responde mal aos três - separe por jornada, não por assunto do autor. O título da página é a pergunta que ela responde, formulada como o leitor formularia ("Como rodar o projeto localmente", não "Setup e considerações gerais").

### 2. Mapa, não só itinerário

Passo a passo é frágil: uma mudança de UI ou de API quebra a sequência inteira, e o leitor que sai do trilho fica perdido. Estruture como **mapa** - o terreno (conceitos, fronteiras, invariantes, onde mora cada decisão) que deixa o leitor navegar situações novas - com itinerários curtos apoiados nele (quickstart, tarefas frequentes). O itinerário serve o primeiro dia; o mapa serve o resto do ano. Doc só de passos trata o leitor como executor; doc-mapa trata como alguém inteligente que vai encontrar situações que o autor não previu.

### 3. Exemplos executáveis > prosa

Um exemplo que roda vale mais que três parágrafos que descrevem. Código copiável, completo (imports, contexto mínimo), testado contra a versão atual - e que falha visivelmente quando desatualiza, porque exemplo quebrado é detectável e prosa defasada não. Regra prática: se um parágrafo explica o que um exemplo mostraria, o exemplo substitui o parágrafo; a prosa que fica é a que o exemplo não consegue dizer (por quê, quando não, trade-off).

### 4. Doc de componente = anatomia + quando usar + quando NÃO

Template canônico, nesta ordem:

- **Anatomia** - as partes nomeadas do componente (visual anotado ou lista), com os nomes que o time usa no código. Nome na doc diferente do nome no código é bug de doc.
- **Quando usar** - os cenários em que este componente é a resposta certa, com exemplo real do produto.
- **Quando NÃO usar** - a seção que separa doc de catálogo: os cenários vizinhos que parecem caso deste componente mas pedem outro, apontando qual ("mais de 5 opções? Use Select, não RadioGroup"). Sem esta seção, cada leitor decide por vibes e a inconsistência volta.
- **Estados** - default, hover, focus, disabled, loading, error, empty: visíveis, não descritos.
- **Exemplos executáveis** - o caso comum primeiro, depois variações; copiável e rodável.
- **Limites e conteúdo real** - o que acontece com texto longo, lista vazia, nome de 40 caracteres. O componente documentado com conteúdo perfeito mente.

### 5. Navegação e hierarquia

O leitor chega pela busca ou pelo pânico - nunca pela ordem que o autor escreveu. Cada página precisa se sustentar sozinha (contexto mínimo no topo, links para o terreno ao redor) e dizer em 10 segundos se é a página certa. Wiki plano de 40 páginas sem hierarquia não é doc, é pilha: agrupe por jornada do leitor (começar / fazer X / entender Y / resolver problema), não pelo organograma nem pela cronologia dos commits. Dentro da página: a resposta primeiro, o contexto depois - inverta a pirâmide do autor.

### 6. Manutenção como parte do sistema

Doc que diverge do produto **mente** - e doc que mente é pior que doc nenhuma, porque queima a confiança de todas as outras páginas. Manutenção não é boa vontade, é design do sistema:

- **Dono nomeado** por página ou seção. "Do time" = de ninguém.
- **Atualização no mesmo commit/PR** que muda o comportamento documentado - nunca "follow-up depois". A doc mora perto do código/design que descreve para tornar isso barato.
- **Sinal de frescor** - data de última revisão visível; página sem revisão há N meses é sinalizada, não confiada.
- **Teste de divergência** - exemplos executáveis rodando em CI onde possível; onde não, checklist de release inclui as páginas afetadas.
- **Obituário** - página que não tem mais leitor nem dono é arquivada com redirect, não deixada apodrecendo no resultado da busca.

---

## Formato de saída

### Modo Auditar

Achados priorizados (do que impede o leitor ao cosmético), cada um com quatro partes - sem as quatro, é opinião:

- **O quê** - preciso e apontável ("o Getting Started abre com 3 parágrafos de arquitetura antes do primeiro comando").
- **Por quê** - o princípio violado ("quem chega quer rodar; a arquitetura responde pergunta que ele ainda não fez").
- **Referência canônica** - doc real que resolve bem esse padrão (Stripe docs, MDN, React docs, Rails Guides, Polaris, Radix). Produto e padrão, nunca nome de pessoa.
- **Próximo movimento** - a mudança concreta, com o novo esqueleto quando couber.

### Modo Estruturar

Leitores e suas perguntas → mapa de páginas com títulos-pergunta → esqueleto por página (hierarquia de seções) → onde entram exemplos executáveis → plano de manutenção (dono, gatilho, sinal de frescor).

### Modo Doc de componente

A doc completa no template da dimensão 4, pronta para preencher com os assets do produto - com placeholders explícitos (`<screenshot anatomia>`, `<exemplo do produto>`) onde faltar material, nunca conteúdo inventado.

### Roteamentos

Uma linha nomeando o destino (eng writing) e a fronteira que o pedido cruzou - sem escrever a doc de API no lugar de eng.

Sem emoji. Sem nomes de designers. Sem pouso macio.

## Exemplo

**Entrada:** a página "Primeiros passos" da documentação de um design system interno abre com 3 parágrafos sobre a arquitetura de tokens antes do primeiro comando.

**Saída (resumo), Modo Auditar:**

1. **O quê:** o "Primeiros passos" abre com 3 parágrafos de arquitetura antes do primeiro comando de instalação.
   **Por quê:** quem chega quer rodar; a arquitetura responde a uma pergunta que a pessoa ainda não fez.
   **Referência canônica:** documentações de bibliotecas que abrem com "instale, rode, veja o resultado" e deixam a arquitetura para depois.
   **Próximo movimento:** novo esqueleto: (1) instalar; (2) usar o primeiro componente; (3) ver o resultado; (4) "como isto funciona" em página separada.
2. **O quê:** os componentes não têm "quando não usar".
   **Por quê:** a pessoa só descobre o limite depois de errar.
   **Próximo movimento:** acrescentar a seção "Quando não usar" com o componente alternativo.
3. **Manutenção:** sem dono nem sinal de frescor. Propor: dono por página, revisão a cada release, data de última verificação no topo.

## Referências

- [references/anti-patterns.md](references/anti-patterns.md)
- [references/method.md](references/method.md)
