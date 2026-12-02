# Auditoria final

Data: 2 de dezembro de 2026 (horário de Brasília). Pasta auditada: `/workspace/agentes-publicos/` (304 arquivos, cerca de 1,4 MB). Script: varredura por expressões regulares em todos os arquivos de texto.

## Resultado: nenhuma ocorrência pendente

| Verificação | Ocorrências |
|---|---|
| Nomes de pessoas reais (lista das 41 almas originais + 50 outros nomes citados) | 0 |
| Sobrenomes curtos ambíguos (Norman, Frost, Curtis etc.) fora de contexto permitido | 0 |
| Fernanda / Faria / admfaria fora de autoria e licença | 0 |
| Zé Delivery, Ambev, AB InBev e marcas do grupo | 0 |
| Código e referências internas (runtime, rag, evals, knowledge base, prisma, supabase, openrouter, repo de origem, pesquisas.xlsx) | 0 |
| Padrões de segredo (chaves sk-, ghp_, AKIA, xox, api_key=, ?token=, chaves privadas, SCRAPINGBEE, PERPLEXITY) | 0 |
| E-mails reais | 0 |
| Telefones | 0 |
| Restos de marcação de ferramenta | 0 |
| Travessão (em dash) | 0 |

### O que é permitido (e por quê)
- "Fernanda Faria" só em autoria (`author` nos metadados e manifestos), `LICENSE` e créditos.
- Nomes de autores de terceiros só onde a licença MIT exige: `LICENSE`, `ORIGIN.md` e `UPSTREAM-SKILL.md` das 4 skills de terceiros, e a tabela em `CREDITS.md`.
- "Lenny Rachitsky" e "Lenny's Podcast/Newsletter" só como atribuição (`CREDITS.md`, `fontes/lennys-podcast/`) e como título de publicação.
- Travessões dentro dos `UPSTREAM-SKILL.md` de terceiros ficam como no original, sem alteração.
- Nomes fictícios de exemplo ("Ana Silva", "Sarah Chen") e e-mails de exemplo (`@company.com`) ficam: são personagens de exemplo, não pessoas reais.
- Nomes de empresas e produtos (Linear, Stripe, Superhuman, Slack etc.) ficam como exemplos de mercado.

## Como as pessoas foram tratadas
- As 41 almas originais (pessoas reais, com citações e biografias) **não foram copiadas**. No lugar delas há 38 lentes-arquétipo escritas do zero (16 na Aspasia, 27 na Iza, algumas compartilhadas), sem nomes, citações ou biografias.
- Nas skills, cada nome de pessoa virou o nome da lente correspondente (ex.: "Lente: Artesão Exigente"). Pessoas sem lente viraram descrições neutras (ex.: "a escola de continuous discovery").
- Frases entre aspas nas linhas que citam uma lente perderam as aspas, para não parecerem falas de alguém.
- Seções de fontes e linhagem com nomes de pessoas foram removidas das referências; bios entre parênteses depois de nomes também.
- A abertura da `taste-judge` foi reescrita sem pistas de pessoas reais.

## Exclusões e motivos

**Skills inteiras (2):**
- `aspasia/run-marketing-discovery`: opera o pipeline interno de entrevistas sintéticas (código interno).
- `aspasia/facilitate-discovery-batch`: amarrada ao programa interno de discovery.

**Arquivos excluídos na montagem:**
- `aspasia/skills/facilitate-discovery-batch/ (skill inteira: amarrada ao programa interno de discovery (lotes, sessões sintéticas internas))`
- `aspasia/skills/run-marketing-discovery/ (skill inteira: opera o pipeline interno de entrevistas sintéticas (twins, dispatch, CLI interno))`
- `aspasia/skills/RESEARCH-STACK.md (mapa do stack interno de pesquisa)`
- `iza/skills/ai-experience-design/references/lineage.md`
- `iza/skills/ai-experience-design/references/sources.md`
- `iza/skills/baseline-ui/references/lineage.md`
- `iza/skills/code-prototyping/references/lineage.md`
- `iza/skills/color-data/references/souls.md`
- `iza/skills/color-psychology/references/lineage.md`
- `iza/skills/craft-editorial-rationale/references/lineage.md`
- `iza/skills/craft-small-squad-brief/references/lineage.md`
- `iza/skills/design-foundation/references/lineage.md`
- `iza/skills/design-foundation/references/souls.md`
- `iza/skills/design-review/references/lineage.md`
- `iza/skills/design-storytelling/references/lineage.md`
- `iza/skills/design-tokens/references/lineage.md`
- `iza/skills/documentation-as-design/references/lineage.md`
- `iza/skills/fixing-accessibility/references/lineage.md`
- `iza/skills/fixing-motion-performance/references/lineage.md`
- `iza/skills/fluid-interfaces/references/lineage.md`
- `iza/skills/frontend-design/references/mobbin.md`
- `iza/skills/hig-fluency/references/lineage.md`
- `iza/skills/icon-system/references/lineage.md`
- `iza/skills/inclusive-design/references/lineage.md`
- `iza/skills/RESEARCH-STACK.md (mapa do stack interno de pesquisa)`

**Não trazidos do repositório de origem (nunca entraram):**
- 10 arquivos de linhagem com nomes de pessoas: `iza/skills/{map-system/references/lineage-frost.md, onboarding-as-storytelling, product-craft (2), protect-human-touch, psychology-applied-design/references/souls.md, real-world-constraints, type-as-voice, ux-psychology, workco-ui-ux}/references/lineage*.md`.
- Pastas `evals/` (código de execução e datasets internos), `CHANGELOG.md` (notas internas), `wiring.md` (integração interna), runtime, rag, knowledge base, memória e coordenador.
- As 41 almas originais (substituídas pelas lentes) e a alma pessoal (substituída pela lente "Orquestradora", sem nenhuma marca de cliente ou empregador).
- `pesquisas.xlsx`: nunca usado.

## Contagem
- Aspasia: 24 skills (os 3 rascunhos foram concluídos na v0.3.0 e entrou `orquestrar-com-iza`), 16 lentes, 3 subagentes.
- Iza: 51 skills (47 próprias, 4 de terceiros MIT), 27 lentes, 2 subagentes.

## Links
Todos os links relativos entre arquivos foram verificados: 0 quebrados.

## Revisão v0.3.0 (02/12/2026)
- A lista de nomes da auditoria estava incompleta: sobraram nomes de pessoas reais em 9 arquivos do commit público 59ff004. Foram trocados por descrições neutras nesta versão.
- Nova checagem `nomes_heuristica` (primeiro nome comum seguido de sobrenome) e lista de nomes ampliada.
- Resultado em 312 arquivos: 0 ocorrências em todas as checagens. Links: 0 quebrados.
- Detalhes em `REVISAO-QUALIDADE.md`.

## Revisão v0.4.0 (02/12/2026)
- Seção `## Exemplo` em todas as 71 skills próprias (63 novas, 8 normalizadas). As 4 skills de terceiros ficaram sem mudança de conteúdo.
- Corpo das skills próprias em português, com a descrição em inglês.
- Mesmas checagens da v0.3.0 (pessoas reais, nomes por heurística, marcas vetadas, código interno, segredos, e-mail, telefone, travessão longo): 0 ocorrências. Links: 0 quebrados.
- Detalhes em `REVISAO-QUALIDADE.md`.
