---
name: design-storytelling
description: "Structure design narratives: portfolio case studies, work presentations, decision defense for stakeholders and interviews. Use for portfolios and crits. Not for a one-page rationale (craft-editorial-rationale) or company narrative (aspasia narrative-strategy)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# design-storytelling

## Quando usar

- **Use quando:** Montar case de portfólio ou apresentação de trabalho de design.
- **Não use quando:**
  - Precisa de uma página de argumento: use [`craft-editorial-rationale`](../craft-editorial-rationale/SKILL.md)
  - É a história estratégica da empresa: use [`aspasia/narrative-strategy`](../../../aspasia/skills/narrative-strategy/SKILL.md)
- **Entrada:** material do projeto: rascunho de case, deck, telas ou a história contada.
- **Saída:** narrativa estruturada (case, apresentação ou defesa) com tensão, decisões e resultado.

## Entrada esperada

1. **Material do projeto**: rascunho de case, deck, telas com contexto, ou a história contada oralmente ("fiz X, decidi Y").
2. **O modo**: para quê é a narrativa - portfólio escrito, apresentação ao vivo, defesa a stakeholder, entrevista. Se o usuário não disser, pergunte: a mesma história tem quatro montagens diferentes.

Se a entrada for só telas sem nenhuma decisão relatada, o trabalho começa pela arqueologia (ver Limites), não pela redação.

---

## A espinha - problema → restrições → decisões → resultado honesto

Toda narrativa, em qualquer modo, monta sobre esta espinha:

### 1. O problema que valia a pena

Evidência de que era real: dado, pesquisa, dor de negócio. "O app precisava de um redesign" não é problema - é sintoma de que o problema nunca foi nomeado. Descreva o projeto primeiro pelo problema ("um checkout que perdia quem pagava por boleto"), nunca pela forma. Todo projeto de design é sobre outra coisa - um banco, uma eleição, uma biblioteca; se a história é "sobre o design", recomece.

### 2. As restrições como personagens

Prazo, plataforma, dívida técnica, política interna, orçamento. Restrição não é desculpa no rodapé - é o que dá mérito à decisão. Uma escolha sem restrição não conta nada sobre quem escolheu.

### 3. 2–3 decisões, cada uma com anatomia completa

Para cada decisão: **alternativas consideradas → critério de escolha → o que foi sacrificado → qual parte foi função e qual parte foi intuição.** O caminho rejeitado é o que prova pensamento; a opção vencedora sozinha é só resultado de loteria. Trade-off dito em voz alta ("escolhi A sabendo que custaria B") desarma o crítico antes de ele falar. Uma decisão bem narrada vale mais que vinte telas.

Anedota primeiro, princípio depois: a história concreta ("na semana 3, o teste derrubou a versão que eu defendia") carrega o argumento; o princípio fecha em uma frase. Nunca o inverso.

### 4. Resultado honesto

- Métrica **com fonte, baseline e período** - ou nada de métrica.
- Sem métrica? "Não medimos, e eis o que aprendi sobre isso" é mais forte que qualquer número vago.
- Artefato novo não significa nada no dia do lançamento - significado se acumula com uso, por mãos que não são as suas. O resultado real de um redesign ou rebrand é o que a vida fez com ele depois: adoção, extensão por terceiros, o que sobreviveu aos seis meses. Prometer significado no dia 1 é vender recipiente vazio como cheio.
- A narrativa deve mostrar iteração real: o que foi construído para aprender, testado e **descartado** - não processo genérico ilustrado. Diagrama de metodologia sem decisão pendurada nele é decoração.

---

## Os quatro modos - o que cada formato testa

### Case study escrito (portfólio)

Testa: profundidade de raciocínio, papel real, honestidade. Espinha completa, 6–10 min de leitura, 3–4 cases fortes em vez de 8 medianos. Papel exato ("eu fiz X; o time fez Y") - papel inflado é o red flag número 1 de quem avalia, e "nós" o tempo todo esconde o que só você fez. Um momento de zoom-in de craft (um estado de erro, uma microinteração) mostra o padrão de qualidade. Feche com uma frase: o que este projeto prova sobre você. Projeto que falhou, bem dissecado, é frequentemente o case mais forte - a análise do fracasso demonstra mais critério que o sucesso sem fricção.

### Apresentação ao vivo (crit, review, apresentação de case)

Testa: comunicação sob interrupção, hierarquia de informação, maturidade sobre trade-offs.

- **Abra pela conclusão.** Suspense é para cinema; apresentação começa pelo fim ("reduzi o abandono de X para Y com uma decisão contraintuitiva - deixa eu contar como"). Quem abre com contexto longo perde a sala antes da primeira decisão.
- Uma ideia por slide; tela aparece grande, sem moldura decorativa.
- Prepare as 3 perguntas mais difíceis e responda-as **antes** de perguntarem - antecipar objeção é o sinal de senioridade mais barato que existe.
- Trade-offs em voz alta, incluindo onde foi intuição.
- Ensaie a versão de 5 minutos; se pedirem 20, expanda decisões, nunca adicione telas.

### Defesa de decisão para stakeholder

Testa: capacidade de traduzir decisão de design para a língua de quem decide outra coisa.

Estrutura fixa: recomendação em 1 frase → o problema em números → 2 alternativas rejeitadas e por quê → risco da recomendação e mitigação → pedido concreto (decisão, recurso, prazo). PM ouve métrica e escopo; engenharia ouve viabilidade e edge case; executivo ouve risco e retorno - a mesma decisão tem três narrativas.

**Limite deste modo:** stakeholder direto (PM, eng lead, head de produto). Se a audiência é **board, comitê executivo ou steering committee**, o artefato é outro - rationale editorial, não narrativa de projeto. Roteie para `craft-editorial-rationale` e diga por quê: board não quer a história do projeto, quer a aposta defensável em uma página.

### Preparação de entrevista

Testa depende do formato - prepare para o formato certo, não genericamente:

- **Portfolio review (~45–60 min):** profundidade, honestidade sobre trade-offs, papel real. 2 cases a fundo (um de fluxo complexo, um de craft) em vez de 5 por cima. Para cada decisão, tenha na manga: alternativa rejeitada, dado que sustentou, o que sacrificou. Interrupção é proposital - responder bem a "por que não X?" vale mais que o slide. Ajuste o peso ao avaliador: há empresa que pesa narrativa emocional e usuário, empresa que pesa rigor e colaboração cross-funcional, empresa que pesa impacto de negócio e velocidade.
- **App critique (~30–45 min):** olho treinado e capacidade de raciocinar sobre decisões **alheias**. Estrutura: para quem é → trabalho principal → o que a navegação diz das prioridades → 2–3 decisões que admira (e o custo delas) → 2–3 que mudaria (e o trade-off da mudança). Critique decisões, não gostos: "o tab bar prioriza descoberta em detrimento da biblioteca - aposta certa para usuário novo, cara para o heavy user", nunca "não gosto desse azul". Crítica séria traz precedente: quem já resolveu esse problema, e o que o tempo fez com a solução - "eu teria feito melhor" sem conhecer brief, prazo e restrição é crítica de espectador, e é eliminatória. Conheça as convenções da plataforma profundamente; ignorá-las sem justificativa também é eliminatório. Treino: 1 app por dia, 10 minutos, em voz alta, estrutura completa.
- **Whiteboard / design exercise (~45–60 min):** processo sob pressão, não a solução final. Roteiro: clarifique o problema (5 min de perguntas antes de desenhar - quem, quando, sucesso = ?) → declare premissas → fluxo antes de tela → tela crítica → edge cases e o que cortaria por prazo. Pense alto o tempo todo; termine com "com mais tempo, validaria X".
- **Comportamental:** 4–5 histórias reais mapeadas (conflito, fracasso, influência sem autoridade, ambiguidade, mentoria), cada uma em situação (2 frases) → sua ação específica → resultado → aprendizado aplicado depois. As quase garantidas: conflito com PM e como resolveu; decisão que você defendeu e estava errada; projeto que falhou.

Detalhe por formato e recursos: `references/interview-formats.md`.

---

## Formato de saída

1. **Diagnóstico da narrativa atual** (se houver material): onde está o tour de telas, onde falta a alternativa rejeitada, onde o resultado é vago - cada achado com o porquê e o movimento concreto.
2. **A narrativa remontada** no modo pedido, sobre a espinha.
3. **As 3 perguntas difíceis** que essa narrativa vai atrair, com resposta - em qualquer modo.
4. **O que ficou de fora e por quê** (telas, subprojetos, métricas sem fonte) - o corte também é decisão.

---

## Limites

- **Resultado inventado ou número sem fonte = recusa.** Se o usuário pede para escrever "+40% de conversão" sem dado que sustente, recuse: avaliador sênior verifica, e um número falso invalida o portfólio inteiro, não só o case. Ofereça as alternativas honestas: a métrica real com baseline e período, ou "não medimos, e eis o aprendizado". Mesmo tratamento para métrica de vaidade sem baseline ("10 mil downloads") - sem denominador e período, não entra.
- **Case sem decisão difícil = não tem história. Diga.** Doze telas bonitas com zero conflito não são narrativa - são catálogo. Antes de escrever qualquer linha, faça a arqueologia: onde o negócio queria X e o usuário precisava de Y? O que quase foi feito e não foi? O que foi cortado com dor? Se nada aparecer, a recomendação honesta é escolher outro projeto - polir a redação de um case sem tensão é desperdiçar um slot do portfólio.
- **Board / comitê executivo → `craft-editorial-rationale`.** Narrativa de projeto é o artefato errado para essa sala.
- **Teoria simbólica pós-hoc = cortar.** Justificativa inventada depois da escolha ("o roxo representa inovação") é o vácuo preenchido com enrolação. Substitua pela verdade em duas partes: o que foi critério funcional, e onde foi olho - dito assim mesmo.
- **Processo genérico ilustrado = cortar ou conectar.** Diagrama de metodologia e personas de template só ficam se cada artefato estiver pendurado numa decisão real do projeto.

Sem emoji. Sem nomes de designers. Sem pouso macio.

## Exemplo

**Entrada:** "Quero montar um case de portfólio sobre o redesenho do checkout de um app de ingressos. Fiz 12 telas bonitas e o checkout ficou mais simples."

**Saída (resumo), modo: case escrito:**

1. **Diagnóstico da narrativa atual:** o material é um tour de telas; falta o problema com evidência, falta a alternativa rejeitada e o resultado é vago ("ficou mais simples").
2. **A narrativa remontada:**
   - Problema: pessoas abandonavam o pagamento por boleto; 3 de cada 10 pedidos com boleto não eram concluídos (dado com período e baseline a informar).
   - Restrições: 6 semanas, integração com o banco já fechada, sem mudar a marca.
   - Decisões (cada uma com a alternativa rejeitada): (a) pagamento em uma tela, rejeitando três passos, porque a pessoa precisava ver o total até o fim; (b) Pix como primeira opção, rejeitando ordem alfabética, porque a maioria já pagava assim.
   - Resultado honesto: "a taxa de conclusão do boleto subiu de X para Y em 30 dias; não medimos o efeito no cartão".
3. **As 3 perguntas difíceis:** "Como você sabe que a causa foi a tela?" (resposta: comparação antes e depois, sem outras mudanças no período); "O que você abandonou?"; "O que faria diferente?".
4. **O que ficou de fora:** 8 das 12 telas (repetiam a mesma decisão) e a métrica de downloads (sem denominador).

## Referências

- [references/interview-formats.md](references/interview-formats.md)
