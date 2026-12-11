# Changelog

Notas do que entra em cada versão. A etiqueta e o release no GitHub ficam para depois do merge.

## 0.5.0 (2026-12-11)

Refino dos laços entre a Aspasia e a Iza: portão com resultado claro, checagem independente e memória em arquivo. O pacote continua sem agendar nada sozinho.

### O que muda

- O `juiz` aplica um portão de passa ou falha. PASSA (SEGUIR) só com zero corte obrigatório aberto, critério de sucesso observável e hipótese mais arriscada com teste que tem dono e data. FALHA vira ITERAR ou PARAR. Não existe mais "seguir com ressalvas": ressalva é corte obrigatório.
- O veredito diz se a checagem foi independente. Quando o mesmo agente ou a mesma conversa fez a proposta e o veredito, ele marca "checagem não independente".
- Registro de decisões. Cada ciclo fechado vira uma entrada no arquivo `estado/registro-decisoes.md`, no projeto de quem usa, com "revisar em" e um campo de resultado. É um registro à parte, não um quinto contrato do ciclo. A skill `orquestrar-com-iza` ganhou o contrato `registro-decisao`.
- O `brief-produto` passou a ter versão, e a `proposta-design` passou a anotar a versão do brief que a Iza leu. A Iza também roda um portão interno antes de entregar; esse portão não substitui o juiz.
- Novo `docs/lacos.md` com as seis peças de cada laço (gatilho, skill, quem faz, quem confere, portão, memória) e cinco receitas prontas. A estrutura segue o mapa de laços de agente do Aakash Gupta (Product Growth), creditado em `CREDITS.md`.
- A skill `orquestrar-com-iza` subiu para 0.2.0.

### Limites que continuam

- Nada agenda sozinho. Quem dispara um laço é um pedido, uma rotina da ferramenta onde o pacote roda ou uma data vencida no registro.
- As lentes são arquétipos que criticam, não clientes simulados. Não substituem falar com gente de verdade.
- O registro depende de a ferramenta poder gravar arquivo no projeto. Quando não dá, a entrada fica pronta para a pessoa guardar.
- As mudanças desta versão não foram testadas em execução nas ferramentas.
- Os subagentes existem só para o Claude Code.

**EN.** 0.5.0 refines the Aspasia/Iza loops: the judge now applies a pass-or-fail gate (no "ship with caveats"), the verdict states whether the check was independent, each closed round is logged to `estado/registro-decisoes.md` in the user's own project, briefs and proposals carry a version, and a new `docs/lacos.md` maps the six pieces of each loop (credit to Aakash Gupta). It still schedules nothing on its own, and nothing here was run end to end in the tools.

## 0.4.0 (2026-12-10)

Versão de lançamento. As skills já estavam em `main`. Esta nota descreve o pacote inteiro da 0.4.0.

### Skills

- Corpo e títulos das 71 skills próprias em português do Brasil. A descrição no topo de cada `SKILL.md` continua em inglês, porque é o texto que dispara a skill.
- Seção `Exemplo`, com entrada e saída fictícias, nas 71 skills próprias.
- As 4 skills de terceiros seguem sob a licença MIT original, com crédito ao autor. O `SKILL.md` em português é a camada escrita para a Iza. O texto de origem fica em `UPSTREAM-SKILL.md`.
- Correções de conteúdo feitas na passagem para o português. Números de efeito esperado ficam marcados como hipótese a medir.

### Documentação e instalação

- README reescrito no topo: o que são em uma frase, teste em 2 minutos e uma rodada de exemplo da skill `judge-existence`.
- Instalação com um bloco copiável para Claude Code, Cursor, Grok e ChatGPT, conferida com a documentação atual de cada um e com a estrutura deste repositório. O que não foi executado de ponta a ponta está marcado no README.
- Seção "Quem fez", com links para o site.
- Catálogo das 75 skills mantido abaixo do teste.

### O que saiu da raiz

Notas internas de trabalho: `PLANO.md`, `AUDITORIA.md`, `REVISAO-QUALIDADE.md` e o inventário `manifest.json`. Elas não fazem parte do pacote público.

### Limites que continuam

- Vários arquivos em `references/` seguem em inglês. A skill se lê sem eles.
- Link de uma skill para o outro agente (`../../../iza/...` ou `../../../aspasia/...`) só resolve com os dois instalados lado a lado.
- Cinco lentes têm o mesmo nome nos dois agentes. O texto é o mesmo, exceto a lista de skills que citam a lente.

## 0.3.0 (2026-12-02)

Versão pública anterior: guia de sistemas multiagentes (`docs/sistemas-multiagentes.md`), skill `orquestrar-com-iza` e subagentes em `aspasia/agents/` e `iza/agents/`.

**EN.** 0.4.0 is the launch cut: Portuguese skill bodies, an example on every original skill, third-party MIT skills kept with upstream text in `UPSTREAM-SKILL.md`, a README quick test, per-tool install blocks, and internal working notes removed from the repository root. No git tag was created with this changelog.
