# Method - documentation-as-design

> Operacional: como auditar, estruturar e manter documentação como produto de design.
> A régua é sempre a mesma: quem chega, com qual pergunta, sai com a resposta em quanto tempo.

---

## Escopo e fronteira

| Superfície | Quem cuida |
|---|---|
| Docs com superfície de design: design system e componentes, guias de produto, onboarding (de usuário ou de time), README, docs internas de arquitetura conceitual | **documentation-as-design** (esta skill) |
| Referência de API pura: endpoints, payloads, schemas, protocolos, changelog de lib backend | Engenharia (tech writing de eng) |
| Compressão de contexto/altitude de um doc estratégico | `compress-context` |
| Mapeamento do sistema em si (estados, fluxos) que a doc vai descrever | `map-system` |

Teste da fronteira: a pergunta do leitor é "qual o shape do payload?" → eng. É "quando eu uso isso e quando não?" → aqui. Doc de componente que contém tabela de props continua aqui - o entorno é superfície de design.

---

## Modo 1 - Auditoria de doc existente

### Passo 1: reconstituir o leitor

Antes de abrir a doc, responder (perguntando ao usuário se necessário):

- Quem chega nesta doc? (novato no time, dev integrando, designer decidindo, usuário final)
- Chega por onde? (busca, link do onboarding, pânico às 2h da manhã)
- Com qual pergunta na cabeça - formulada nas palavras DELE?
- Evidência real de dor: tickets repetidos, perguntas recorrentes no chat, tempo de onboarding.

Sem leitor definido, não há auditoria - há revisão de estilo.

### Passo 2: o teste dos 10 segundos

Abrir cada página como o leitor: em 10 segundos dá para saber (a) se é a página certa e (b) onde está a resposta? Medir contra:

- Título é a pergunta que a página responde?
- A resposta vem antes do contexto (pirâmide invertida) ou o autor "prepara o terreno" por 3 parágrafos?
- A página se sustenta sozinha (chegando pela busca) ou assume leitura em ordem?

### Passo 3: varrer contra as 6 dimensões

Na ordem (da mais grave à cosmética):

1. **Pergunta de quem chega** - página serve um leitor ou mistura três? Títulos são perguntas?
2. **Mapa vs itinerário** - só passos frágeis, ou terreno (conceitos, fronteiras, invariantes) com itinerários curtos apoiados?
3. **Exemplos executáveis** - prosa descrevendo o que um exemplo mostraria? Exemplos completos, copiáveis, testados?
4. **Doc de componente** (quando aplicável) - anatomia + quando usar + quando NÃO + estados + limites?
5. **Navegação e hierarquia** - agrupamento por jornada do leitor ou por organograma/cronologia? Pilha plana?
6. **Manutenção** - dono? Data de revisão? Divergência doc×produção? Páginas mortas na busca?

### Passo 4: veredito de confiança

A pergunta final da auditoria: **esta doc mente em algum lugar?** Um exemplo que não roda, um screenshot de UI antiga, um passo que não existe mais - cada mentira encontrada corta a confiança do leitor em TODAS as páginas. Divergência é sempre achado de prioridade máxima, acima de qualquer problema de estrutura.

### Formato do achado

```
[Prioridade] O quê (preciso, apontável)
  Por quê: princípio violado
  Referência: doc canônica que resolve bem (Stripe, MDN, React, Rails Guides, Polaris, Radix - produto e padrão)
  Próximo movimento: mudança concreta (com esqueleto novo quando couber)
```

Prioridades: **[Mente]** (divergência doc×realidade) > **[Bloqueia]** (leitor não chega à resposta) > **[Atrita]** (chega, mas caro) > **[Cosmético]**.

---

## Modo 2 - Estruturar doc nova

### Passo 1: leitores e perguntas (a matriz)

| Leitor | Chega por | Perguntas (nas palavras dele) | Frequência |
|---|---|---|---|
| ex.: dev novo no time | onboarding | "como rodo isso local?" | toda contratação |
| ex.: designer de produto | decisão de UI | "uso Modal ou Drawer aqui?" | semanal |

A matriz define o mapa de páginas. Página sem linha na matriz não nasce.

### Passo 2: mapa de páginas

- Agrupar por **jornada** (começar / fazer X / entender Y / resolver problema) - nunca por organograma, cronologia ou estrutura interna do código.
- Um título por página, formulado como a pergunta do leitor.
- Marcar cada página como **mapa** (terreno: conceitos, fronteiras, invariantes, trade-offs) ou **itinerário** (passos curtos para tarefa frequente) - e todo itinerário aponta para o mapa que o sustenta ("se algo aqui não bater, entenda o terreno em X").
- Profundidade máxima de navegação: 2 níveis. No terceiro nível ninguém acha nada sem busca.

### Passo 3: esqueleto por página

Ordem interna canônica:

1. **A resposta / o resultado** - o que o leitor leva, no topo (comando, exemplo, decisão).
2. **O caso comum, executável** - completo, copiável.
3. **Variações e limites** - quando não, o que quebra, conteúdo real hostil.
4. **O terreno ao redor** - links para o mapa, conceitos, páginas vizinhas.

### Passo 4: plano de manutenção (nasce junto, não depois)

- **Dono nomeado** por página/seção (pessoa, não "o time").
- **Gatilho**: mudou o comportamento documentado → a doc muda no MESMO commit/PR. Colocar a doc perto do código/design que descreve para tornar isso barato (doc de componente junto do componente; runbook junto do serviço).
- **Sinal de frescor**: data de última revisão visível; regra declarada de expiração (ex.: 6 meses sem revisão → banner de "pode estar defasada").
- **Teste de divergência**: exemplos rodando em CI onde possível; senão, checklist de release lista as páginas afetadas por área.
- **Obituário**: critério de arquivamento (sem leitor + sem dono) e redirect - página morta não fica no resultado da busca.

---

## Modo 3 - Doc de componente (template canônico)

```
# <Componente>

<frase única: o que é e o trabalho que faz>

## Anatomia
<visual anotado ou lista das partes, com os MESMOS nomes usados no código>

## Quando usar
- <cenário 1, com exemplo real do produto>
- <cenário 2>

## Quando NÃO usar
- <cenário vizinho que parece caso deste componente> → use <ComponenteCerto> porque <critério objetivo>
- <idem - mínimo 2 entradas; sem esta seção a doc é catálogo, não decisão>

## Estados
<default / hover / focus / disabled / loading / error / empty - mostrados, não descritos>

## Exemplos
<caso comum primeiro, executável e copiável; depois variações>

## Limites e conteúdo real
<texto de 200 caracteres, lista vazia, nome de 40 caracteres, RTL se aplicável - o que acontece>

## Props / API
<tabela de referência - por último, porque quem chega decide antes de configurar>
```

Regras do template:

- **"Quando NÃO usar" é obrigatória e específica** - aponta o componente certo e o critério ("mais de 5 opções → Select"). É a seção que devolve consistência ao produto.
- **Ordem é jornada de decisão**: o leitor decide SE usa (anatomia, quando, quando não) antes de COMO usa (exemplos, props). Props no topo é doc escrita para quem já decidiu.
- **Conteúdo real nos exemplos** - nome longo, lista vazia, erro. Componente documentado só com conteúdo perfeito mente sobre o próprio comportamento.
- **Placeholders explícitos** (`<screenshot>`, `<exemplo do produto>`) onde faltar material - nunca inventar exemplo de empresa, número ou screenshot.

---

## Métricas de saúde da doc (revisão trimestral)

1. **Tempo até a resposta** nas 5 perguntas mais frequentes (testar com pessoa real que não escreveu a doc).
2. **Taxa de mentira**: achados [Mente] por auditoria - meta é zero; um já dispara revisão do gatilho de manutenção.
3. **Perguntas repetidas no chat** que a doc deveria responder - cada uma é página faltando ou página inencontrável.
4. **Páginas sem dono ou sem revisão** dentro da janela declarada.
5. **Uso real**: páginas sem acesso em N meses são candidatas a obituário, não a reescrita.
