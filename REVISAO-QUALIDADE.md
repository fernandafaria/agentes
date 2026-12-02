# Revisão de qualidade (v0.3.0)

Revisão feita em 02/12/2026 sobre o commit público 59ff004. Passei por todas as 75 skills, as 43 lentes, o README, os manifestos de plugin e as instruções de instalação. Abaixo: o que encontrei, o que mudei e o que ainda fica.

## Resumo

| Tema | Achado | O que fiz |
|---|---|---|
| Gatilhos | Descrições misturavam inglês e português, algumas sem dizer quando usar, quase nenhuma dizia quando não usar | Reescrevi as 75 descrições no padrão "faz X. Use quando... Not for... (skill alternativa)" |
| Estrutura | Cada skill abria de um jeito | Toda skill agora abre com **Quando usar**: use quando, não use quando (com link para a skill certa), entrada e saída |
| Entradas e saídas | Mais da metade não dizia o que precisa receber nem o formato da resposta | Entrada e saída explícitas nas 75 |
| Sobreposição | 10 grupos de skills parecidas competiam pelo mesmo pedido | Mapeei os grupos e liguei uma à outra no "não use quando" (tabela abaixo). Não fundi nenhuma: cada uma tem um recorte diferente |
| Nomes repetidos | `synthesize-research` e `joint-discovery` existiam nos dois agentes com o mesmo nome. Ao copiar as duas pastas de skills para o mesmo lugar, uma apagava a outra | Renomeei para `synthesize-jtbd-research` e `joint-discovery-product` (Aspasia) e `synthesize-design-research` e `joint-discovery-design` (Iza), com todos os links atualizados |
| Rascunhos | 3 skills da Aspasia estavam marcadas como rascunho e citavam documentos internos | Reescrevi `facilitate-ritual`, `prioritize-with-rigor` e `prd-as-prototype` inteiras, com formato de saída, recusas e exemplo |
| Exemplos | Várias skills sem exemplo | Acrescentei exemplo nas 3 reescritas e na skill nova de orquestração |
| Nomes de pessoas reais | A auditoria anterior tinha uma lista incompleta. Sobraram nomes de pessoas reais em referências e citações de estudos em 9 arquivos | Troquei por descrições neutras (por exemplo "estudo de 2000", "uma meta-análise de 2010"). A auditoria agora tem uma checagem extra por primeiro nome + sobrenome |
| Erros de conteúdo | `color-data` chamava de "Lei de Hick" o limite da memória de trabalho (Hick é sobre tempo de decisão versus número de opções). `psychology-applied-design` prometia "65% menos carga pela Lei de Miller" | Corrigi as 6 passagens. Números de impacto viraram hipótese a medir |
| Lentes | Consistentes nas 5 camadas, mas sem instrução de uso fora das skills | Cada lente ganhou "Como usar esta lente": quais skills a citam e um pedido pronto para virar crítico. Os dois `souls/README.md` explicam uso como subagente e em debate |
| README | Tabelas com descrições antigas, contagens erradas (Aspasia com 3 rascunhos), status "não publicado" | README regerado a partir das skills: tabelas com "use quando", contagens certas, links para este arquivo e para o doc de sistemas multiagentes |
| Instalação | O README mandava copiar só `skills/*`, o que quebra os links para as lentes e entre agentes. Grok Bot e Cursor tinham uma linha genérica | Instruções por cliente: Claude Code (marketplace), Cursor (`~/.cursor/skills/`, cópia das pastas inteiras), Grok Bot, outros clientes e ChatGPT (Projetos ou GPTs) |
| Manifesto do Claude Code | `skills: "./skills/"` no `plugin.json` do Claude Code repete a pasta padrão, que já é carregada sozinha | Removi o campo só do manifesto do Claude Code. Versão dos plugins: 0.3.0 |

## Grupos de sobreposição e quem faz o quê

| Grupo | Skills | Como separei |
|---|---|---|
| Crítica | `taste-judge`, `judge-decoration`, `design-review`, `design-ritual`, `product-craft`, `baseline-ui`, `aspasia/taste-check` | Gosto visual, elemento por elemento, cultura de review, uma sessão, polimento, limpeza de código, artefato não visual |
| Contenção | `protect-restraint`, `weigh-restraint`, `protect-human-touch` | Interface que cresce, uma feature nova, o que a IA não deve fazer |
| Pesquisa | `synthesize-jtbd-research`, `synthesize-design-research`, `ux-research`, `human-centered-probe`, `audit-research-output`, `design-interview-protocol`, `conduct-discovery-interview`, `joint-discovery-product`, `joint-discovery-design` | Planejar, roteiro, conduzir, sintetizar para produto ou para design, auditar, sessão conjunta |
| Psicologia | `ux-psychology`, `psychology-applied-design` | Desenhar persuasão ética versus diagnosticar uma tela existente |
| Protótipo | `prototype-to-learn`, `prototype-as-spec`, `code-prototyping`, `aspasia/prd-as-prototype` | Aprender, especificar, demonstrar, PRD com protótipo |
| Acessibilidade | `inclusive-design`, `accessibility-first`, `fixing-accessibility`, `real-world-constraints` | Desde o início, auditoria, código, condições reais de uso |
| Movimento | `fluid-interfaces`, `fixing-motion-performance` | Intenção do movimento versus performance |
| Sistemas | `design-foundation`, `design-tokens`, `map-system`, `design-flow`, `craft-component` | Arquitetura de tokens, formato DTCG, mapa do sistema, fluxo, componente |
| UX de IA | `ai-experience-design` (porta de entrada), `calibrate-disclosure`, `handoff-tool-vs-agent`, `aspasia/calibrate-trust`, `aspasia/agent-handoff`, `aspasia/prompt-as-product`, `aspasia/design-evals` | Experiência, transparência, ferramenta ou agente, autonomia, passagem de controle, prompt, avaliação |
| Priorização | `aspasia/weigh-tradeoffs`, `aspasia/prioritize-with-rigor` | Uma decisão entre opções versus ordem de um backlog |

## Novidades

- [`docs/sistemas-multiagentes.md`](docs/sistemas-multiagentes.md): como Aspasia, Iza e as lentes funcionam juntas (papéis, padrões, contratos, exemplo e como rodar em cada ambiente), com resumo em inglês.
- [`aspasia/orquestrar-com-iza`](aspasia/skills/orquestrar-com-iza/SKILL.md): skill de orquestração com o ciclo de 6 etapas e os 4 contratos.
- Subagentes para o Claude Code: `aspasia/agents/` (aspasia, juiz, critico-de-lente) e `iza/agents/` (iza, critico-de-lente).

## O que ainda fica

1. **Idioma misturado.** As descrições estão em inglês (para os clientes acharem a skill) e o "Quando usar" em português. O corpo de muitas skills ainda é em inglês, de outras em português. Decidir se padronizo tudo em um idioma ou mantenho os dois.
2. **Exemplos.** Cerca de 40 skills ainda não têm exemplo de entrada e saída. Próximo passo: um exemplo curto por skill, começando pelas mais usadas.
3. **Plugins separados.** Links entre agentes (`../../../iza/...`) só funcionam com os dois instalados lado a lado. No Claude Code, instalar os dois plugins resolve na maior parte dos casos, mas não testei o caminho em cache de plugins.
4. **Instalação não testada de ponta a ponta** no Grok Bot e no Cursor via plugin. O caminho de cópia para `~/.cursor/skills/` segue a documentação atual do Cursor.
5. **Leis com nome de pessoa.** Mantive nomes de conceitos consagrados (lei de Fitts, lei de Hick, por exemplo) porque são nomes de conceito, não citações nem aval. Se preferir, troco por descrições.
6. **Lentes duplicadas.** Cinco lentes existem nos dois agentes com o mesmo texto, para cada plugin funcionar sozinho. Se uma mudar, a outra precisa mudar junto.
7. **Histórico público.** O commit público anterior ainda contém os nomes que tirei agora. Limpar exige reescrever o histórico do repositório.

## Auditoria

Rodei de novo as checagens (pessoas reais, nomes por heurística, marcas proibidas, código interno, segredos, e-mail, telefone, travessão longo) em 312 arquivos: 0 ocorrências. Links relativos: 0 quebrados.
