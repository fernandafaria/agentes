# Revisão de qualidade (v0.3.0 e v0.4.0)

Revisão feita em 02/12/2026 sobre o commit público 59ff004. Passei por todas as 75 skills, as 43 lentes, o README, os manifestos de plugin e as instruções de instalação. Abaixo: o que encontrei, o que mudei e o que ainda fica.

## v0.4.0: exemplos e idioma único (02/12/2026)

Segunda rodada, em cima do commit b5684de (histórico já reescrito). Mexi no corpo das skills; as descrições em inglês, os nomes das skills, os links e os rótulos de veredito ficaram como estavam.

| Tema | O que fiz |
|---|---|
| Exemplos | Toda skill própria tem agora uma seção `## Exemplo` com entrada e saída fictícias e genéricas (clínica veterinária, padaria, app de bicicletas, app de notas, coworking). 63 skills ganharam exemplo; 8 já tinham e foram normalizadas para o mesmo título (4 estavam como "Exemplo curto"). Nenhum exemplo usa nome de pessoa real, marca de cliente ou citação atribuída a alguém. Falas de entrevistas nos exemplos vêm marcadas como fictícias |
| Idioma | O corpo de todas as 71 skills próprias está em português do Brasil, com os títulos também. A descrição de cada `SKILL.md` segue em inglês, porque é ela que dispara a skill. 52 corpos foram reescritos do inglês (20 da Aspasia, 32 da Iza); os demais só tiveram títulos e termos soltos traduzidos. Mantive em inglês termos de ofício que se dizem assim (hover, focus, easing, mise en place, painkiller, vitamin) e os rótulos de veredito que os contratos e os links usam (por exemplo `WELL_SHAPED`, `CHOSEN`, `LEFTOVER`, `AUTOMATE`) |
| Voz | "IA" em vez de "AI" nos corpos; sem travessão longo; sem "ex-"; sem palavras de moda. Nomes próprios de personas de exemplo foram trocados por papéis (por exemplo "gerente de marketing, 34 anos") |
| Conteúdo corrigido na tradução | `craft-positioning` dizia "5 movimentos" e listava 4: agora lista 5. `assumption-map` não tinha corpo (só lentes e referências): escrevi o método completo a partir de `references/method.md`. `accessibility-first` citava "2.4.7 Foco visível" como nível A (é AA), tinha percentuais de população sem fonte e uma amostra de cor ligada a "escolher tamanho": corrigi. `color-data` dava "1% de daltonismo": troquei por cerca de 8% dos homens e 0,5% das mulheres. Números de efeito esperado (+60% de insight, taxa de conclusão de 72 a 77%, retorno estimado) viraram hipóteses a medir em `color-data`, `psychology-applied-design` e `prototype-to-learn`. Marcas de institutos de pesquisa em exemplos de `benchmark-competitive` viraram "Instituto Alfa/Gama" |
| Terceiros | `baseline-ui`, `design-tokens`, `fixing-accessibility` e `fixing-motion-performance` não receberam exemplo: o `ORIGIN.md` de cada uma diz "importado sem modificação" e a licença MIT pede que o texto de origem siga intacto. O texto original em inglês está em `UPSTREAM-SKILL.md` |
| Versão | Plugins, `manifest.json` e `marketplace.json` em 0.4.0 (os quatro formatos de manifesto de cada agente) |
| Auditoria | As checagens rodaram de novo depois das mudanças: 0 ocorrências em pessoas reais, nomes por heurística, marcas vetadas, código interno, segredos, e-mail, telefone e travessão. Links relativos: 0 quebrados |

## v0.3.0: resumo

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

1. **Referências ainda em inglês.** O corpo das skills está todo em português, mas os arquivos de `references/` (155 arquivos, cerca de 16 mil linhas) seguem em inglês ou misturados. Traduzir tudo é um trabalho à parte. As skills se leem sozinhas sem eles.
2. **Terceiros.** O `ORIGIN.md` das 4 skills de terceiros agora descreve a tradução e a adaptação do `SKILL.md` para português, com o texto original em inglês em `UPSTREAM-SKILL.md`. Licença MIT e créditos ao autor original seguem intactos. Continua em aberto se um exemplo entra num arquivo separado, sem mexer no texto do upstream.
3. **Plugins separados.** Links entre agentes (`../../../iza/...`) só funcionam com os dois instalados lado a lado. No Claude Code, instalar os dois plugins resolve na maior parte dos casos, mas não testei o caminho em cache de plugins.
4. **Instalação não testada de ponta a ponta** no Grok Bot e no Cursor via plugin. O caminho de cópia para `~/.cursor/skills/` segue a documentação atual do Cursor.
5. **Leis com nome de pessoa.** Mantive nomes de conceitos consagrados (lei de Fitts, lei de Hick, por exemplo) porque são nomes de conceito, não citações nem aval. Se preferir, troco por descrições.
6. **Lentes duplicadas.** Cinco lentes existem nos dois agentes com o mesmo texto, para cada plugin funcionar sozinho. Se uma mudar, a outra precisa mudar junto.
7. **Commit antigo em cache.** O histórico foi reescrito (main = b5684de), mas o commit 59ff004 pode seguir acessível pelo SHA completo no GitHub. O pedido de limpeza ao suporte está redigido em `github-purge-request.md` (fora do repositório, não enviado).

## Auditoria (v0.3.0)

Rodei de novo as checagens (pessoas reais, nomes por heurística, marcas proibidas, código interno, segredos, e-mail, telefone, travessão longo) em 312 arquivos: 0 ocorrências. Links relativos: 0 quebrados.

Na v0.4.0, mesmas checagens depois de acrescentar os exemplos e traduzir os corpos: 0 ocorrências; links relativos: 0 quebrados.
