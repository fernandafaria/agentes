# Aspasia e Iza: agentes de IA que discordam de você

A **Aspasia** (produto) e a **Iza** (design) discordam de você: perguntam se a ideia merece existir, apontam o que a mataria e fecham com uma decisão.

75 skills e 43 arquivos de lente (16 na Aspasia, 27 na Iza). São 38 nomes únicos: cinco lentes existem nos dois agentes, com o mesmo texto, e só muda a lista de skills que citam a lente. Licença MIT. Para o Grok Bot, o Claude Code, o Cursor e o ChatGPT.

**EN.** Two opinionated AI agents as open skills ([agentskills.io](https://agentskills.io)): Aspasia for product, Iza for design. 75 skills, 43 lens files, 38 unique names, MIT. For Grok Bot, Claude Code, Cursor and ChatGPT.

## Teste em 2 minutos

1. Instale a Aspasia com um dos blocos de [Instalar](#instalar). Para o ciclo com a Iza, instale os dois. Os links de uma para a outra só resolvem com as duas pastas lado a lado.
2. Cole o prompt abaixo. No Cursor, chame `/judge-existence` antes do texto. No Claude Code, o padrão documentado é `/<plugin>:<skill>`, então `/aspasia:judge-existence`. No Grok, a skill aparece no menu `/`.
3. A resposta precisa trazer um veredito (`DESERVES`, `DOESNT` ou `NEEDS_REFINEMENT`), o raciocínio e o que mudaria a resposta. Se vier só elogio, a skill não rodou.

```text
Aspasia, essa ideia merece existir?

Proposta: um aplicativo para padaria de bairro. A pessoa entra na fila pelo celular, a padaria avisa quando o pão fica pronto e um painel na loja mostra a ordem.
Para quem: padarias com fila na calçada no fim de semana, e quem não quer esperar na rua.
Problema que dizem resolver: a fila presencial, porque tem gente que desiste.
```

## Exemplo de saída

Rodada da skill [`judge-existence`](aspasia/skills/judge-existence/SKILL.md), seguindo o `SKILL.md` e o método em `references/method.md`, no prompt acima. Ideia fictícia, não é cliente e não é caso real. Não foi uma sessão instalada no Grok Bot, no Claude Code, no Cursor ou no ChatGPT. A sua ideia recebe outro veredito. O formato é o da skill: sete pressões e um veredito.

### Parte 1: os pontos de pressão

**Pressão 1. Repetir sem embelezar.** A frase fica como chegou: um aplicativo para a pessoa entrar na fila pelo celular, a padaria avisar quando o pão fica pronto e um painel mostrar a ordem. Não há "plataforma", "com IA" nem "democratizar". A frase se sustenta. Ela ainda não diz qual é a contribuição.

**Pressão 2. Alternativas reais.** A proposta se compara com a fila na calçada. Não diz o que a padaria já faz hoje. O conjunto real é senha de papel, mensagem no WhatsApp ("separa dois pães, chego em dez minutos"), chegar mais cedo, ir embora ou o caixa chamar pelo nome. Lista que só tem "a fila" é conversa interna, não conversa com o balcão.

**Pressão 3. E daí?** "Não espera na rua." E daí? "Não desiste da compra." E daí? "A padaria perde menos venda no sábado." A cadeia chega numa venda, e isso dá para medir. O atributo não chega junto. "Aviso quando o pão fica pronto" é uma mensagem. O WhatsApp já manda mensagem. O atributo não segura peso.

**Pressão 4. Desaparecimento.** Se este aplicativo some amanhã, a padaria volta para a senha e para o WhatsApp na mesma manhã. O cliente não fica travado. Isso é presença, não contribuição.

**Pressão 5. Mudança no mundo.** Esperar na esquina em vez de esperar na calçada muda o lugar da espera. Não passa a existir um comportamento que antes não existia. Avisar que um pão encomendado saiu do forno seria outra proposta. Não é esta.

**Pressão 6. Quem fica de fora.** "Padaria de bairro no fim de semana" é um começo. "Quem não quer esperar na rua" cabe em restaurante, clínica e cartório. A proposta não nomeia quem recusa atender. Sem essa recusa, ela não tem forma.

**Pressão 7. O que se recusa a virar.** Não está dito. O risco é virar aplicativo genérico de fila, programa de fidelidade ou entrega. Sem um "isto não vamos construir", não há espinha.

### Parte 2: o veredito

```text
VEREDITO: DOESNT

RACIOCÍNIO:
O problema (gente que desiste da fila de sábado) pode ser real. A proposta não. Ela repete a senha de papel e o WhatsApp, com um aplicativo e um painel. A cadeia do "e daí?" chega numa venda, mas o aviso de "pão pronto" não faz nada que uma mensagem já não faça. Se o produto sumisse amanhã, o balcão seguiria no mesmo sábado.

O QUE QUEBROU:
A pressão 4, o teste do desaparecimento. A resposta é "usam a senha ou o WhatsApp". As pressões 2, 3, 5, 6 e 7 quebram no mesmo lugar: a alternativa real não foi nomeada, o atributo não se sustenta, a espera só mudou de calçada, nenhum cliente foi recusado e não há um "não vamos construir".

Mate esta proposta. Se voltar, traga outra: padaria que já tira encomenda, aviso de "este pão saiu do forno", e cinco casos em que o WhatsApp falhou e a venda se perdeu. Sem isso, não há o que julgar de novo.
```

## Como funcionam juntas

A Aspasia escreve o brief. A Iza propõe. Duas ou três lentes criticam, cada uma sem ver a crítica da outra. Um juiz fecha com SEGUIR, ITERAR ou PARAR, em no máximo duas voltas. O portão é passa ou falha, sem meio-termo, e cada ciclo fechado vira uma entrada num registro de decisões no seu projeto, com data de revisão. Quem decide é você. Papéis, contratos e um exemplo completo estão em [docs/sistemas-multiagentes.md](docs/sistemas-multiagentes.md). A skill que conduz o ciclo é [`orquestrar-com-iza`](aspasia/skills/orquestrar-com-iza/SKILL.md).

## Instalar

Repositório: https://github.com/fernandafaria/agentes

Copie a pasta inteira de cada agente (`aspasia/` e `iza/`), não só `skills/`. As skills apontam para as lentes em `../../souls/` e, às vezes, para o outro agente. Instale os dois para esses links e para o fluxo multiagente.

Cada bloco abaixo foi conferido com a documentação citada e com os arquivos deste repositório, em 10 de dezembro de 2026. Nenhum foi executado de ponta a ponta no produto.

### Claude Code

A raiz tem [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json), com o nome `fernandafaria-agentes`. Cada agente tem `.claude-plugin/plugin.json`, `skills/<nome>/SKILL.md` e `agents/*.md`, que é o layout de plugin da documentação ([install](https://code.claude.com/docs/en/plugins/install), [components](https://code.claude.com/docs/en/plugins/components)).

Cole numa sessão do Claude Code:

```text
/plugin marketplace add fernandafaria/agentes
/plugin install aspasia@fernandafaria-agentes
/plugin install iza@fernandafaria-agentes
```

No terminal, os mesmos argumentos valem para `claude plugin marketplace add` e `claude plugin install`. Não rodei nenhum dos dois.

### Cursor

A documentação de skills descreve `~/.cursor/skills/` e `.cursor/skills/` como pastas lidas de forma recursiva. O nome da skill é a pasta que contém o `SKILL.md`, não a pasta pai. Por isso a cópia abaixo deixa `judge-existence` achável e mantém `souls/` ao lado, para o texto da skill poder apontar a lente. Fonte: [cursor.com/docs/skills](https://cursor.com/docs/skills). Em 10 de dezembro de 2026 essa URL abre a página de skills da Agents Window.

Não abri o aplicativo do Cursor. Importar o repositório pela tela "From GitHub Repository" exige um `.cursor-plugin/marketplace.json` na raiz. Este repositório não tem esse arquivo. Os manifestos `.cursor-plugin/plugin.json` dentro de `aspasia/` e `iza/` existem, e não bastam para essa tela. O caminho que a documentação cobre sem esse arquivo é a cópia:

```bash
git clone https://github.com/fernandafaria/agentes.git
mkdir -p ~/.cursor/skills
cp -R agentes/aspasia agentes/iza ~/.cursor/skills/
```

Os nomes das skills não se repetem entre os dois agentes, então uma pasta não apaga a outra. Não conferi se o Cursor abre sozinho um link `../../souls/` que fica fora da pasta da skill. O arquivo está no disco, no lugar que o texto indica.

### Grok Bot

O guia de plugins do Grok documenta `grok plugin install` com a forma `dono/repo#subpasta` ([user guide](https://github.com/xai-org/grok-build/blob/main/crates/codegen/xai-grok-pager/docs/user-guide/09-plugins.md)). `aspasia/` e `iza/` são plugins: cada uma tem `skills/` e `.grok-plugin/plugin.json`. A página [Skills, plugins and marketplaces](https://docs.grok.com/build/features/skills-plugins-marketplaces) diz que o Grok também lê plugins no formato do Claude Code. A raiz já tem `.claude-plugin/marketplace.json`.

Não rodei o CLI e não instalei pela interface do Grok Bot. Se o seu uso é só essa tela, trate o comando como não verificado nela.

```bash
grok plugin install fernandafaria/agentes#aspasia --trust
grok plugin install fernandafaria/agentes#iza --trust
```

`--trust` é o que a documentação pede para carregar skills. Só use em repositório que você leu.

### ChatGPT

Dois caminhos oficiais. Nenhum arquivo foi enviado daqui.

Skills, para quem tem ChatGPT Business, Enterprise, Healthcare ou Edu e o workspace libera upload ([Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)): Plugins, aba Skills, Add, Upload. Comece pela pasta `aspasia/skills/judge-existence`, que já traz `SKILL.md` e `references/`. O artigo não diz se o upload é um zip ou a pasta solta. Por isso este passo fica em aberto.

Projeto, para qualquer conta logada ([Projects in ChatGPT](https://help.openai.com/en/articles/10169521-projects-in-chatgpt)): crie um projeto, cole `aspasia/skills/judge-existence/SKILL.md` nas instruções e anexe os `references/` dessa skill e as lentes que ela cita em `aspasia/souls/`.

Use o Projeto. A OpenAI marcou a aposentadoria dos GPTs para 11 de dezembro de 2026 ([aviso](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq)).

### Outros clientes de skills

Se o cliente lê o padrão [agentskills.io](https://agentskills.io), copie `aspasia/` e `iza/` inteiras para a pasta de skills dele. Se ele só enxerga `SKILL.md` no primeiro nível, copie cada `skills/<nome>` e copie também `souls/`, senão o link para a lente quebra.

## O que vem no pacote

| Agente | Skills | Lentes (arquivos) | Subagentes (Claude Code) |
|---|---|---|---|
| Aspasia | 24 | 16 | `aspasia`, `juiz`, `critico-de-lente` |
| Iza | 51 (47 próprias, 4 de terceiros MIT) | 27 | `iza`, `critico-de-lente` |

- `<agente>/skills/<nome>/SKILL.md`: a skill. Cada uma abre com **Quando usar**: quando usar, quando não usar (e qual skill usar no lugar), entrada e saída. Algumas têm `references/`.
- `<agente>/souls/`: lentes, arquétipos escritos do zero que inspiram as skills ("na lente de"). Não são pessoas reais. Cada lente traz um pedido pronto para virar crítico.
- `<agente>/agents/`: subagentes para o Claude Code (orquestradora, designer, juiz e crítico de lente).
- [docs/sistemas-multiagentes.md](docs/sistemas-multiagentes.md): como Aspasia, Iza e as lentes funcionam juntas.
- [docs/lacos.md](docs/lacos.md): as seis peças de cada laço (gatilho, skill, quem faz, quem confere, portão, memória) e receitas prontas.
- [CHANGELOG.md](CHANGELOG.md): o que entrou na 0.5.0.
- [fontes/lennys-podcast/](fontes/lennys-podcast/README.md): atribuição do Lenny's Podcast (por referência, fora da MIT).

A descrição no topo de cada `SKILL.md` está em inglês: é ela que dispara a skill. Vários arquivos em `references/` também estão em inglês. O corpo da skill, em português, se lê sem eles.

## Catálogo das 75 skills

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

## Quem fez

Fernanda Faria. Digo o que trava e redesenho o sistema. Liderei produto e tecnologia no Zé Delivery.

- Para usar agentes no pipeline do time: [fefaria.com/agentes-de-produto](https://fefaria.com/agentes-de-produto?utm_source=github&utm_medium=readme&utm_campaign=agentes)
- Mentoria, para uma decisão sua: [fefaria.com/mentoria](https://fefaria.com/mentoria?utm_source=github&utm_medium=readme&utm_campaign=agentes)
- Consultoria, para a empresa: [fefaria.com/consultoria](https://fefaria.com/consultoria?utm_source=github&utm_medium=readme&utm_campaign=agentes)

## Licença

MIT, © 2026 Fernanda Faria. Exceções (skills de terceiros MIT e Lenny's Podcast por referência) em [`CREDITS.md`](CREDITS.md).

**EN.** MIT © 2026 Fernanda Faria. Third-party MIT skills and the Lenny's Podcast reference are listed in [`CREDITS.md`](CREDITS.md).
