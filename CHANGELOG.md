# Changelog

Notas do que entra em cada versão. A etiqueta e o release no GitHub ficam para depois do merge.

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
