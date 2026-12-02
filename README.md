# Aspasia (produto) e Iza (design): agentes públicos

**pt-BR.** Dois agentes de IA que criticam com opinião, em vez de agradar. Aspasia cuida de produto: pergunta se uma ideia merece existir, mede encaixe produto-mercado, posiciona sem jargão e desenha discovery. Iza cuida de design: crítica de gosto, sistemas de design, tipografia, movimento, acessibilidade e UX de IA. Tudo no formato [agentskills.io](https://agentskills.io) (`SKILL.md`), que funciona no Grok Bot, no Claude Code, no Cursor e em qualquer cliente que leia skills. Também dá para usar os dois juntos como um sistema multiagente: veja [docs/sistemas-multiagentes.md](docs/sistemas-multiagentes.md).

**EN.** Two opinionated AI agents. Aspasia covers product (should this exist, PMF, positioning, discovery). Iza covers design (taste critique, design systems, type, motion, accessibility, AI UX). Shipped as [agentskills.io](https://agentskills.io) skills for Grok Bot, Claude Code, Cursor and any skills-aware client. They can also run together as a multi-agent system: see [docs/sistemas-multiagentes.md](docs/sistemas-multiagentes.md) (English summary at the top).

## O que vem no pacote

| Agente | Skills | Lentes (arquétipos) | Subagentes (Claude Code) |
|---|---|---|---|
| Aspasia | 24 | 16 | `aspasia`, `juiz`, `critico-de-lente` |
| Iza | 51 (47 próprias, 4 de terceiros MIT) | 27 | `iza`, `critico-de-lente` |

- `<agente>/skills/<nome>/SKILL.md`: a skill. Cada uma abre com **Quando usar**: quando usar, quando não usar (e qual skill usar no lugar), entrada e saída. Algumas têm `references/`.
- `<agente>/souls/`: lentes, arquétipos escritos do zero que inspiram as skills ("na lente de"). Não são pessoas reais. Cada lente traz um pedido pronto para virar crítico.
- `<agente>/agents/`: subagentes para o Claude Code (orquestradora, designer, juiz e crítico de lente).
- `docs/sistemas-multiagentes.md`: como Aspasia, Iza e as lentes funcionam juntas.
- `REVISAO-QUALIDADE.md`: a revisão de qualidade mais recente, com o que mudou e o que falta.
- `fontes/lennys-podcast/`: atribuição e download das transcrições do Lenny's Podcast (por referência, fora da MIT).

## Skills

### Aspasia (produto)

| Skill | Use quando | Origem |
|---|---|---|
| [`agent-handoff`](aspasia/skills/agent-handoff/SKILL.md) | Um fluxo com agente precisa de pontos claros de passagem para a pessoa e de volta. | própria |
| [`assumption-map`](aspasia/skills/assumption-map/SKILL.md) | Antes de investir em uma aposta, para saber qual hipótese mata tudo se estiver errada. | própria |
| [`benchmark-competitive`](aspasia/skills/benchmark-competitive/SKILL.md) | Antes de posicionar, para saber contra quem e contra o quê o produto compete de verdade. | própria |
| [`calibrate-trust`](aspasia/skills/calibrate-trust/SKILL.md) | Um agente de IA vai agir em nome da pessoa e precisa de níveis de autonomia. | própria |
| [`conduct-discovery-interview`](aspasia/skills/conduct-discovery-interview/SKILL.md) | Durante uma entrevista, ao vivo ou simulada, pergunta a pergunta. | própria |
| [`craft-positioning`](aspasia/skills/craft-positioning/SKILL.md) | Você precisa posicionar um produto, lançamento ou reposicionamento. | própria |
| [`design-evals`](aspasia/skills/design-evals/SKILL.md) | Antes de lançar ou mudar uma feature de IA, para saber se ela piorou. | própria |
| [`design-interview-protocol`](aspasia/skills/design-interview-protocol/SKILL.md) | Antes de entrevistas de discovery, para montar o roteiro. | própria |
| [`distribution-over-build`](aspasia/skills/distribution-over-build/SKILL.md) | O time quer construir mais sem saber como o produto vai chegar nas pessoas. | própria |
| [`facilitate-ritual`](aspasia/skills/facilitate-ritual/SKILL.md) | Um ritual de produto virou teatro e precisa produzir decisão. | própria |
| [`joint-discovery-product`](aspasia/skills/joint-discovery-product/SKILL.md) | Aspasia e Iza analisam a mesma entrevista juntas; esta é a metade de produto. | própria |
| [`judge-existence`](aspasia/skills/judge-existence/SKILL.md) | Alguém traz uma ideia, feature ou aposta e a pergunta é se ela merece existir. | própria |
| [`measure-pmf`](aspasia/skills/measure-pmf/SKILL.md) | Alguém afirma ou pergunta se o produto tem encaixe produto-mercado. | própria |
| [`narrative-strategy`](aspasia/skills/narrative-strategy/SKILL.md) | A empresa precisa de uma tese única que alinhe roadmap, vendas e contratação. | própria |
| [`orquestrar-com-iza`](aspasia/skills/orquestrar-com-iza/SKILL.md) | Uma feature precisa ir da ideia à interface validada passando por produto, design e crítica. | própria |
| [`postmortem-launch`](aspasia/skills/postmortem-launch/SKILL.md) | Depois de um lançamento, experimento ou incidente. | própria |
| [`prd-as-prototype`](aspasia/skills/prd-as-prototype/SKILL.md) | O PM vai escrever uma especificação e ela precisa vir com protótipo testado. | própria |
| [`prioritize-with-rigor`](aspasia/skills/prioritize-with-rigor/SKILL.md) | Um backlog ou roadmap precisa de ordem com raciocínio que dá para defender. | própria |
| [`prompt-as-product`](aspasia/skills/prompt-as-product/SKILL.md) | Um prompt de produção vive sendo ajustado sem versão nem critério. | própria |
| [`shape-problem`](aspasia/skills/shape-problem/SKILL.md) | O pedido chega como solução ou desejo ('usuários querem X') e precisa virar problema com causa. | própria |
| [`stakeholder-update`](aspasia/skills/stakeholder-update/SKILL.md) | Uma decisão ou status precisa chegar à liderança, ao board ou a parceiros. | própria |
| [`synthesize-jtbd-research`](aspasia/skills/synthesize-jtbd-research/SKILL.md) | Depois das entrevistas, para achados de produto com rastro até a fala. | própria |
| [`taste-check`](aspasia/skills/taste-check/SKILL.md) | Avaliar se um documento, texto, feature, demo ou prompt está bom o bastante para sair. | própria |
| [`weigh-tradeoffs`](aspasia/skills/weigh-tradeoffs/SKILL.md) | O time está travado entre duas ou três opções concretas. | própria |

### Iza (design)

| Skill | Use quando | Origem |
|---|---|---|
| [`accessibility-first`](iza/skills/accessibility-first/SKILL.md) | Auditar uma interface pronta contra barreiras de acesso. | própria |
| [`ai-experience-design`](iza/skills/ai-experience-design/SKILL.md) | Porta de entrada para qualquer experiência com IA. | própria |
| [`audit-research-output`](iza/skills/audit-research-output/SKILL.md) | Logo depois da síntese da Aspasia, para extrair sinais de interface. | própria |
| [`baseline-ui`](iza/skills/baseline-ui/SKILL.md) | O código de UI precisa de uma limpeza rápida antes de qualquer refinamento. | terceiros (MIT) |
| [`calibrate-disclosure`](iza/skills/calibrate-disclosure/SKILL.md) | Definir o que a IA mostra sobre confiança, fontes e incerteza. | própria |
| [`code-prototyping`](iza/skills/code-prototyping/SKILL.md) | Alguém quer ver a ideia funcionando em código navegável. | própria |
| [`color-data`](iza/skills/color-data/SKILL.md) | Cor em gráficos e dashboards. | própria |
| [`color-psychology`](iza/skills/color-psychology/SKILL.md) | Escolher paleta ou cor de botão separando evidência de mito. | própria |
| [`compress-context`](iza/skills/compress-context/SKILL.md) | O produto obriga as pessoas a aprender conceitos demais. | própria |
| [`craft-component`](iza/skills/craft-component/SKILL.md) | Um componente importante precisa de todos os estados antes de virar tela. | própria |
| [`craft-editorial-rationale`](iza/skills/craft-editorial-rationale/SKILL.md) | Defender uma decisão de design por escrito para quem discorda. | própria |
| [`craft-integrated-product`](iza/skills/craft-integrated-product/SKILL.md) | Produto novo ou grande redesenho feito por um time integrado. | própria |
| [`craft-small-squad-brief`](iza/skills/craft-small-squad-brief/SKILL.md) | Montar um time pequeno e integrado para um produto. | própria |
| [`design-agent-personality`](iza/skills/design-agent-personality/SKILL.md) | Definir a voz e o tom de um assistente de IA. | própria |
| [`design-flow`](iza/skills/design-flow/SKILL.md) | Desenhar um fluxo de várias etapas com decisões e casos de borda. | própria |
| [`design-foundation`](iza/skills/design-foundation/SKILL.md) | Começar ou consertar a arquitetura de um sistema de design. | própria |
| [`design-review`](iza/skills/design-review/SKILL.md) | Montar ou melhorar a cultura de review de design do time. | própria |
| [`design-ritual`](iza/skills/design-ritual/SKILL.md) | Rodar uma sessão de crítica de design com decisão no final. | própria |
| [`design-storytelling`](iza/skills/design-storytelling/SKILL.md) | Montar case de portfólio ou apresentação de trabalho de design. | própria |
| [`design-tokens`](iza/skills/design-tokens/SKILL.md) | Trabalhar com arquivos de tokens no padrão DTCG e suas ferramentas. | terceiros (MIT) |
| [`diverge-options`](iza/skills/diverge-options/SKILL.md) | No começo de um problema de design, antes de escolher um caminho. | própria |
| [`documentation-as-design`](iza/skills/documentation-as-design/SKILL.md) | Auditar ou reorganizar documentação. | própria |
| [`fixing-accessibility`](iza/skills/fixing-accessibility/SKILL.md) | Corrigir acessibilidade direto no código. | terceiros (MIT) |
| [`fixing-motion-performance`](iza/skills/fixing-motion-performance/SKILL.md) | Animações engasgam, travam ou pesam. | terceiros (MIT) |
| [`fluid-interfaces`](iza/skills/fluid-interfaces/SKILL.md) | Gestos, arrastar, deslizar e transições que precisam parecer nativas. | própria |
| [`frontend-design`](iza/skills/frontend-design/SKILL.md) | Começar uma UI nova com direção visual contida e referências reais. | própria |
| [`handoff-tool-vs-agent`](iza/skills/handoff-tool-vs-agent/SKILL.md) | Decidir se uma capacidade é ferramenta ou agente. | própria |
| [`hig-fluency`](iza/skills/hig-fluency/SKILL.md) | Desenhar app para plataformas Apple com convenções nativas. | própria |
| [`human-centered-probe`](iza/skills/human-centered-probe/SKILL.md) | Entrar em um espaço novo sem solução pronta. | própria |
| [`icon-system`](iza/skills/icon-system/SKILL.md) | Os ícones estão inconsistentes ou é preciso escolher um conjunto. | própria |
| [`inclusive-design`](iza/skills/inclusive-design/SKILL.md) | Criar qualquer interface já pensando em todas as pessoas. | própria |
| [`interface-as-relationship`](iza/skills/interface-as-relationship/SKILL.md) | Microtextos, feedback e voz da interface em sucesso e erro. | própria |
| [`joint-discovery-design`](iza/skills/joint-discovery-design/SKILL.md) | Depois do brief da Aspasia em uma sessão conjunta; esta é a metade de experiência. | própria |
| [`judge-decoration`](iza/skills/judge-decoration/SKILL.md) | Uma tela parece carregada e você quer saber o que é decisão e o que sobrou. | própria |
| [`map-system`](iza/skills/map-system/SKILL.md) | A feature mexe em várias partes do produto e precisa de mapa antes de tela. | própria |
| [`onboarding-as-storytelling`](iza/skills/onboarding-as-storytelling/SKILL.md) | Criar ou revisar onboarding, primeiro uso e ativação. | própria |
| [`product-craft`](iza/skills/product-craft/SKILL.md) | Polir uma interface ou protótipo até o detalhe que separa o ok do excelente. | própria |
| [`prompt-as-interface`](iza/skills/prompt-as-interface/SKILL.md) | Desenhar a experiência que um prompt cria. | própria |
| [`protect-human-touch`](iza/skills/protect-human-touch/SKILL.md) | Ao colocar IA em um fluxo, para decidir o que automatizar, assistir ou proteger. | própria |
| [`protect-restraint`](iza/skills/protect-restraint/SKILL.md) | O escopo ou a interface não para de crescer e alguém precisa defender a ausência. | própria |
| [`prototype-as-spec`](iza/skills/prototype-as-spec/SKILL.md) | Entregar um fluxo para desenvolvimento, com o protótipo como especificação. | própria |
| [`prototype-to-learn`](iza/skills/prototype-to-learn/SKILL.md) | Uma hipótese precisa de evidência antes de investimento. | própria |
| [`psychology-applied-design`](iza/skills/psychology-applied-design/SKILL.md) | Diagnosticar como uma tela existente afeta atenção, confiança e decisão. | própria |
| [`real-world-constraints`](iza/skills/real-world-constraints/SKILL.md) | O produto vai para público amplo, rede ruim, aparelho simples ou vários idiomas. | própria |
| [`synthesize-design-research`](iza/skills/synthesize-design-research/SKILL.md) | Depois das entrevistas, para achados que orientam a experiência. | própria |
| [`taste-judge`](iza/skills/taste-judge/SKILL.md) | Alguém mostra uma tela, protótipo ou apresentação e quer uma crítica de gosto. | própria |
| [`type-as-voice`](iza/skills/type-as-voice/SKILL.md) | Escolher fontes ou montar o sistema tipográfico. | própria |
| [`ux-psychology`](iza/skills/ux-psychology/SKILL.md) | Melhorar conversão, ativação ou retenção sem padrão obscuro. | própria |
| [`ux-research`](iza/skills/ux-research/SKILL.md) | Escolher o método de pesquisa certo para uma decisão. | própria |
| [`weigh-restraint`](iza/skills/weigh-restraint/SKILL.md) | Chegou um pedido de feature e alguém precisa calcular o custo do sim. | própria |
| [`workco-ui-ux`](iza/skills/workco-ui-ux/SKILL.md) | Uma tela, app ou jornada está confusa e precisa ficar simples. | própria |

## Instalar / Install

Repositório / Repo: https://github.com/fernandafaria/agentes

As skills apontam para as lentes (`../../souls/`) e, às vezes, para skills do outro agente (`../../../iza/...`). Por isso, **copie a pasta inteira de cada agente**, não só `skills/`. / Skills link to lenses and to the other agent, so copy whole agent folders, not just `skills/`.

- **Claude Code (marketplace de plugins):**
  ```
  /plugin marketplace add fernandafaria/agentes
  /plugin install aspasia@fernandafaria-agentes
  /plugin install iza@fernandafaria-agentes
  ```
  Instale os dois para os links entre agentes e o fluxo multiagente funcionarem. Os subagentes de `agents/` entram junto. / Install both so cross-agent links and the multi-agent loop work.
- **Cursor:** o Cursor lê skills de `~/.cursor/skills/` (todas as pastas, de forma recursiva) e também de `.cursor/skills/` dentro de um projeto.
  ```
  git clone https://github.com/fernandafaria/agentes
  mkdir -p ~/.cursor/skills
  cp -r agentes/aspasia agentes/iza ~/.cursor/skills/
  ```
  Os nomes das skills são únicos entre os dois agentes, então nada se sobrescreve. / Skill names are unique across both agents.
- **Grok Bot:** peça ao bot para instalar o plugin a partir deste repositório (pastas `aspasia/` e `iza/`, manifesto em `.grok-plugin/plugin.json`), ou peça para ele copiar as duas pastas para as skills dele. Para o fluxo multiagente, veja as duas opções (um bot com as duas skills ou dois bots) no doc de sistemas multiagentes.
- **Outros clientes com skills (agentskills.io):** copie `aspasia/` e `iza/` inteiras para a pasta de skills do cliente. Se o cliente não ler pastas aninhadas, copie cada `skills/<nome>` para o primeiro nível e copie também `souls/` para o lado, mantendo a estrutura.
- **ChatGPT e chats sem skills:** crie um Projeto (ou um GPT) por agente. Nas instruções, cole o corpo do `SKILL.md` da skill principal (por exemplo `judge-existence` ou `taste-judge`). Suba como arquivos os `references/` dessa skill e as lentes que ela cita. / Create one Project or GPT per agent; paste the SKILL.md body as instructions and upload its references and lenses as files.

## Licença / License
MIT, © 2026 Fernanda Faria. Exceções (skills de terceiros MIT e Lenny's Podcast por referência) em [`CREDITS.md`](CREDITS.md). / Exceptions listed in `CREDITS.md`.
