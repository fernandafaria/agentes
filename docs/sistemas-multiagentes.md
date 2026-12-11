# Aspasia e Iza como sistema multiagente

> **English summary.** Aspasia (product) and Iza (design) work alone, but they work better as a small multi-agent system. Aspasia is the product lead and orchestrator: she frames the problem, writes a product brief and closes each round with a decision. Iza is the design worker: she turns the brief into a design proposal. The lenses in `souls/` become independent critic sub-agents, each one looking at the proposal through one archetype. A separate judge reads the proposal and the critiques, applies a pass-or-fail gate (PASS or FAIL, with no "ship with caveats"), says whether the check was independent, and returns GO, ITERATE or STOP. Agents never share their whole history; they pass four small written contracts: `brief-produto`, `proposta-design`, `critica-lente` and `veredito`. Each closed round is also appended to a separate decision log, `estado/registro-decisoes.md`, in the user's own project, with a review date; it is not a fifth cycle contract, it is the memory between rounds. The loop runs at most twice before a human decides. This document explains the roles, the patterns (orchestrator-worker, handoff, critique debate, judge), the contracts, a full example and how to run it in Claude Code, Cursor, Grok Bot and generic agent frameworks. The ready-to-use orchestration skill is [`aspasia/orquestrar-com-iza`](../aspasia/skills/orquestrar-com-iza/SKILL.md); the six pieces of each loop are in [`docs/lacos.md`](lacos.md); Claude Code sub-agents live in `aspasia/agents/` and `iza/agents/`.

## Por que pensar em vários agentes

Um agente só, com 75 skills, tende a fazer tudo com a mesma voz e a concordar consigo mesmo. Quando separo papéis, ganho três coisas:

1. **Foco.** Cada agente lê só o que precisa para o seu passo.
2. **Crítica de verdade.** Quem critica não foi quem fez, então não tem apego.
3. **Rastro.** Cada passagem deixa um documento curto que eu posso ler, discutir e versionar.

O custo é coordenação. Por isso o sistema é pequeno, tem contratos fixos e para cedo.

## Papéis

| Papel | Quem | Faz | Não faz |
|---|---|---|---|
| Orquestradora e líder de produto | Aspasia | Enquadra o problema, decide se merece existir, escreve o brief, distribui o trabalho, fecha com decisão | Não desenha a interface |
| Design | Iza | Diverge direções, escolhe uma, desenha fluxo e estados, prototipa, corta o que sobra | Não decide se a feature deve existir |
| Críticos | Lentes de `souls/` (arquétipos) | Olham a proposta por um ângulo só e devolvem até 3 achados com evidência | Não decidem e não reescrevem |
| Juiz | Um agente separado (ou a Aspasia, com as skills `taste-judge` e `taste-check`) | Pesa proposta e críticas contra o critério de sucesso do brief | Não reescreve a proposta |
| Humana no circuito | Você | Aprova o brief, desempata depois de 2 voltas, decide lançar | |

As lentes são arquétipos escritos para este pacote. Não são pessoas reais e nenhuma delas fala por alguém.

## Visão geral

```mermaid
flowchart TD
    P[Pedido: ideia, problema ou tela] --> A1[Aspasia: enquadrar<br/>shape-problem + judge-existence]
    A1 -->|DOESNT| X[Parar e explicar o motivo]
    A1 -->|DESERVES| A2[Aspasia: brief-produto<br/>assumption-map]
    A2 --> I1[Iza: proposta-design<br/>diverge-options, design-flow, protótipo]
    I1 --> L1[Lente 1: critica-lente]
    I1 --> L2[Lente 2: critica-lente]
    I1 --> L3[Lente 3: critica-lente]
    L1 --> J[Juiz: veredito<br/>taste-judge + taste-check]
    L2 --> J
    L3 --> J
    J -->|ITERAR, até 2 voltas| I1
    J -->|SEGUIR| S[Próximo passo<br/>prototype-as-spec, prd-as-prototype]
    J -->|PARAR ou 3a volta| H[Decisão humana]
```

## Padrões

### 1. Orquestradora e trabalhadores (orchestrator-worker)

A Aspasia não executa tudo. Ela decide quem faz o quê e em que ordem, e cada trabalhador (Iza, lentes, juiz) roda com um pedido fechado. Regras:

- A orquestradora escreve o pedido de cada trabalhador com: objetivo, entrada (um contrato), formato de saída e limite (por exemplo, "no máximo 3 achados").
- Trabalhadores não conversam entre si. Tudo passa pela orquestradora.
- Se um trabalhador devolver algo fora do contrato, a orquestradora devolve o pedido uma vez. Na segunda falha, segue sem aquela parte e registra.

### 2. Passagem de bastão (handoff): brief, design, crítica

É a sequência principal. Cada passo recebe **só** o contrato do passo anterior, não a conversa inteira.

```mermaid
sequenceDiagram
    participant H as Você
    participant A as Aspasia
    participant I as Iza
    participant L as Lentes
    participant J as Juiz
    H->>A: pedido e contexto
    A->>H: brief-produto (aprovar?)
    H->>A: ok
    A->>I: brief-produto
    I->>A: proposta-design
    A->>L: proposta-design (cada lente em separado)
    L->>A: critica-lente (x3)
    A->>J: brief + proposta + críticas
    J->>A: veredito
    A->>H: veredito e próximo passo
```

Por que só o contrato: o design não deve herdar a discussão de produto inteira, com todas as ideias descartadas. Se a Iza precisa de algo que não está no brief, ela pergunta. Isso revela buraco no brief cedo.

### 3. Debate entre lentes

As lentes rodam em paralelo e **sem ver a crítica das outras**. Isso evita que a primeira crítica contamine as outras. Escolha lentes que olham coisas diferentes:

| Combinação | Quando |
|---|---|
| Cobrador de Substância + Artesão de Interface + Defensor da Inclusão | Tela ou fluxo novo |
| Investigador de Jobs + Engenheiro de PMF + Decisor de Tradeoffs | Aposta de produto antes de desenhar |
| Arquiteta de Agentes + Psicólogo do Uso + Engenheira de Avaliação | Feature de IA que age pela pessoa |
| Curador de Diferenciação + Estrategista de Posicionamento | Algo que precisa se destacar no mercado |

Se quiser um debate de verdade, rode uma segunda rodada curta: cada lente lê os achados das outras e responde só "concordo", "discordo porque..." ou "não é meu ângulo". Uma rodada basta. Não force consenso: conflito é informação para o juiz.

### 4. Juiz

O juiz é separado de quem fez e de quem criticou. Ele julga contra o **critério de sucesso e a hipótese mais arriscada do brief**, não contra gosto pessoal.

- Pesa crítica pela evidência no artefato, não pela quantidade.
- Para artefato visual usa [`iza/taste-judge`](../iza/skills/taste-judge/SKILL.md). Para raciocínio de produto usa [`aspasia/taste-check`](../aspasia/skills/taste-check/SKILL.md).
- Aplica o portão: PASSA ou FALHA, sem meio-termo. PASSA (SEGUIR) só com zero corte obrigatório aberto, critério de sucesso observável e hipótese mais arriscada com teste que tem dono e data. FALHA vira ITERAR, quando dá para consertar com até 3 cortes, ou PARAR, quando o brief não se sustenta. Ressalva é corte obrigatório, não um "seguir assim mesmo".
- Diz se a checagem foi independente. Quando o mesmo agente ou a mesma conversa fez a proposta e o veredito, marca "checagem não independente" no topo.
- Devolve SEGUIR, ITERAR ou PARAR, com até 3 cortes obrigatórios.
- Depois de 2 voltas de ITERAR, a decisão sobe para a humana. Loop infinito de crítica é teatro.

As seis peças de cada laço (gatilho, skill, quem faz, quem confere, portão, memória) e cinco receitas prontas estão em [docs/lacos.md](lacos.md).

### 5. Variações úteis

- **Divergir e convergir.** Iza gera 3 a 5 direções ([`diverge-options`](../iza/skills/diverge-options/SKILL.md)), as lentes criticam todas em uma linha cada, e só a vencedora vai para o ciclo completo.
- **Pesquisa antes.** Aspasia roda [`synthesize-jtbd-research`](../aspasia/skills/synthesize-jtbd-research/SKILL.md) e Iza roda [`audit-research-output`](../iza/skills/audit-research-output/SKILL.md) em cima da mesma síntese antes do brief. Ou as duas fazem [`joint-discovery-product`](../aspasia/skills/joint-discovery-product/SKILL.md) e [`joint-discovery-design`](../iza/skills/joint-discovery-design/SKILL.md) sobre a mesma entrevista.
- **Contenção como portão.** Antes do juiz, Iza roda [`judge-decoration`](../iza/skills/judge-decoration/SKILL.md) ou [`protect-restraint`](../iza/skills/protect-restraint/SKILL.md) na própria proposta.
- **Feature de IA.** Aspasia acrescenta [`calibrate-trust`](../aspasia/skills/calibrate-trust/SKILL.md) e [`design-evals`](../aspasia/skills/design-evals/SKILL.md) ao brief; Iza usa [`ai-experience-design`](../iza/skills/ai-experience-design/SKILL.md) como porta de entrada.

## Contratos entre agentes

Os quatro contratos do ciclo são os mesmos da skill [`orquestrar-com-iza`](../aspasia/skills/orquestrar-com-iza/SKILL.md). Texto simples, curto, que cabe em uma tela.

| Contrato | Quem escreve | Quem lê | Campos |
|---|---|---|---|
| `brief-produto` | Aspasia | Iza, juiz | problema, aposta, sinal de erro, público, restrições, fora do escopo, hipótese mais arriscada, critério de sucesso, versão (data ou número, muda quando o brief muda) |
| `proposta-design` | Iza | Lentes, juiz | direção escolhida e por que venceu, fluxo com estados (incluindo erro e vazio), o que foi cortado, artefato, riscos de experiência, versão do brief que a Iza leu, portão interno (passou ou falhou e por quê) |
| `critica-lente` | Cada lente | Juiz | lente, até 3 achados (achado, evidência, gravidade), pergunta que a lente faria |
| `veredito` | Juiz | Aspasia, você | SEGUIR, ITERAR ou PARAR, portão (PASSA ou FALHA), checagem (independente ou não), cortes obrigatórios, conflitos entre lentes e como foram resolvidos, próximo passo e dono |

Regras que valem para todos:

- Nenhum contrato inventa dado de usuário. Hipótese aparece marcada como hipótese.
- Campo vazio é melhor que campo inventado. Quem recebe um campo vazio pergunta.
- Os contratos ficam salvos (arquivo, documento ou mensagem). São o histórico da decisão.

Além dos quatro contratos do ciclo, a skill `orquestrar-com-iza` traz um registro à parte, o contrato `registro-decisao`. Ele não é um quinto contrato do ciclo: é a memória entre um ciclo e o próximo. Uma entrada por ciclo vai para o arquivo `estado/registro-decisoes.md`, no projeto de quem usa, fora do plugin. Cada entrada traz a decisão, o portão, a checagem, a hipótese mais arriscada e o teste dela, o que foi cortado, o critério de sucesso, um "revisar em" (data ou gatilho) e um campo de resultado, vazio até a revisão. Só se acrescentam entradas; as antigas não se reescrevem. O resultado preenchido vira ponto de partida do próximo brief.

Se o seu framework aceita saída estruturada, os mesmos campos viram um esquema JSON. Exemplo do veredito:

```json
{
  "decisao": "ITERAR",
  "portao": "FALHA",
  "checagem": "independente",
  "cortes_obrigatorios": ["incluir estado sem horários livres"],
  "conflitos": [{"lentes": ["Cobrador de Substância", "Artesão de Interface"], "resolucao": "avisar antes vira teste separado"}],
  "proximo_passo": {"o_que": "nova proposta-design", "dono": "iza"}
}
```

## Exemplo completo: da ideia à interface validada

**Pedido:** "Quero que o cliente consiga remarcar a entrega sozinho."

1. **Aspasia enquadra.** O pedido veio como solução. Com [`shape-problem`](../aspasia/skills/shape-problem/SKILL.md), a luta aparece: a pessoa não vai estar em casa no horário e só descobre tarde. [`judge-existence`](../aspasia/skills/judge-existence/SKILL.md): DESERVES, porque as ligações de remarcação ocupam o atendimento e a entrega perdida custa caro.
2. **Aspasia escreve o brief.**
   - problema: cliente perde a entrega e liga para remarcar;
   - aposta: remarcar em até 3 toques pelo link do pedido;
   - sinal de erro: ligações de remarcação não caem em 4 semanas;
   - público: quem compra para receber em casa;
   - fora do escopo: troca de endereço;
   - hipótese mais arriscada ([`assumption-map`](../aspasia/skills/assumption-map/SKILL.md)): a pessoa abre o link antes do horário;
   - critério de sucesso: 30% das remarcações sem atendimento humano.
   Você aprova.
3. **Iza propõe.** Três direções: botão no rastreio, mensagem proativa na véspera, agenda completa. Vence o botão no rastreio, o caminho mais curto. Fluxo com estados: horários livres, sem horários, erro de rede, confirmação. Cortado: agenda completa. Artefato: protótipo navegável com [`code-prototyping`](../iza/skills/code-prototyping/SKILL.md).
4. **Lentes criticam, em paralelo.**
   - Cobrador de Substância: "O problema é remarcar ou avisar antes?" (média).
   - Artesão de Interface: falta o estado "sem horários livres"; hoje a tela fica vazia (alta).
   - Defensor da Inclusão: os horários são botões pequenos demais para toque (média).
5. **Juiz decide.** ITERAR. Cortes obrigatórios: estado sem horários, alvos de toque maiores. Conflito registrado: "avisar antes" vira um teste separado, fora deste escopo.
6. **Segunda volta.** Iza ajusta e roda [`judge-decoration`](../iza/skills/judge-decoration/SKILL.md). Juiz: SEGUIR. Próximo passo: Aspasia fecha o [`prd-as-prototype`](../aspasia/skills/prd-as-prototype/SKILL.md) com teste de 5 pessoas, e Iza entrega o [`prototype-as-spec`](../iza/skills/prototype-as-spec/SKILL.md) para desenvolvimento.

## Como rodar em cada ambiente

### Claude Code (subagentes)

1. Instale os dois plugins (veja o README).
2. Os subagentes entram junto: `aspasia`, `iza`, `juiz` e `critico-de-lente` (um em cada plugin, com as lentes daquele agente).
3. Na conversa principal, peça: "Use o subagente aspasia para rodar o orquestrar-com-iza nesta ideia: ...". A conversa principal faz o papel de orquestradora e chama `iza`, depois dois ou três `critico-de-lente` em paralelo (diga qual lente cada um usa) e por fim o `juiz`.
4. Cada subagente tem contexto próprio, então a regra "só o contrato anterior" acontece naturalmente.

### Cursor

- Instale as duas pastas em `~/.cursor/skills/` (README).
- **Modo simples:** no chat do agente, peça "rode o orquestrar-com-iza" e deixe o agente trocar de papel, marcando cada troca (Aspasia, Iza, Lente, Juiz).
- **Modo com contexto separado:** abra uma conversa nova para cada papel e cole só o contrato anterior. Dá mais trabalho e dá crítica mais honesta.
- Os arquivos de `agents/` são para o Claude Code. No Cursor, use o corpo deles como pedido inicial de cada conversa.

### Grok Bot

Duas formas:

- **Um bot com os dois plugins.** O bot faz o papel de Aspasia e delega Iza, lentes e juiz para subagentes, passando só o contrato de cada passo. É a forma mais simples e a que eu recomendo para começar.
- **Dois bots.** Um bot "Aspasia" com o plugin aspasia e um bot "Iza" com o plugin iza, numa conversa em grupo com você (se o seu plano tiver conversas em grupo). A Aspasia posta o brief, a Iza responde com a proposta, a Aspasia chama as lentes e o juiz. Você aprova o brief e desempata.

Nos dois casos, peça para salvar os contratos como páginas ou arquivos, para ter o histórico da decisão.

### Frameworks genéricos

O desenho não depende de framework. Em qualquer um:

- Cada papel vira um agente com: as instruções da skill correspondente (o corpo do `SKILL.md`), a lente quando for crítico, e um esquema de saída igual ao contrato.
- A orquestradora é um passo de código ou um agente que chama os outros em sequência, com as lentes em paralelo.
- Guarde os contratos em um estado compartilhado (um dicionário, um banco, arquivos).
- Limite de voltas (2) e limite de achados (3) ficam no código, não só no texto.

Opções conhecidas, só como referência: OpenAI Agents SDK (handoffs), LangGraph (grafo com estado), CrewAI (papéis e tarefas), AutoGen e Google ADK. Use a que o seu time já conhece; o que importa são os papéis e os contratos.

## Cuidados

- **Pare cedo.** Pergunta simples não precisa do ciclo. A skill certa resolve.
- **Custo.** Cada lente é uma chamada a mais. Três lentes e duas voltas já é bastante.
- **Eco.** Se todas as lentes concordam sempre, elas estão parecidas demais. Troque a combinação.
- **Dado inventado.** Agente que não tem dado tende a inventar. Os contratos pedem evidência, e o juiz deve recusar achado sem evidência.
- **Pessoas reais.** As lentes são arquétipos. Nunca diga que uma pessoa aprovou ou criticou algo.
