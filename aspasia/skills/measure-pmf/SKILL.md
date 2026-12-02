---
name: measure-pmf
description: "Measure product-market fit by segment with two signals: the very-disappointed survey and retention cohorts that flatten. Returns which segment has fit, which is close and what to do next. Use when someone claims or asks about PMF. Not for distribution strategy (distribution-over-build)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# measure-pmf

## Quando usar

- **Use quando:** Alguém afirma ou pergunta se o produto tem encaixe produto-mercado.
- **Não use quando:**
  - O problema é como crescer: use [`distribution-over-build`](../distribution-over-build/SKILL.md)
  - O problema é um lançamento que já aconteceu: use [`postmortem-launch`](../postmortem-launch/SKILL.md)
- **Entrada:** respostas da pesquisa de 'muito desapontado' e/ou curvas de retenção por coorte, por segmento.
- **Saída:** qual segmento tem encaixe, qual está perto, qual não tem e o próximo passo para cada um.

## O que é encaixe produto-mercado (a definição operacional)

Encaixe produto-mercado (PMF) é quando clientes **precisam do seu produto, não só querem**. Na prática:

1. **Pelo menos 40% do seu segmento-alvo ficaria "muito decepcionado" se o produto sumisse.** É o sinal de necessidade.
2. **A curva de retenção por coorte se achatou:** as pessoas não só experimentam, voltam repetidamente.
3. **Os dois sinais são de um segmento de mercado específico**, não do mercado inteiro (você pode ter PMF em empresas grandes e não em pequenas; no Brasil e não na Europa).

PMF não é:

- NPS alto (satisfação não é necessidade);
- taxa de crescimento (crescer sem PMF não se sustenta);
- adoção de função (uso não é retenção);
- marco de investimento (capital não indica atração do mercado).

## A abordagem em duas trilhas

### Trilha 1: sinal de pesquisa (necessidade)

**A pergunta:** "Como você se sentiria se não pudesse mais usar [produto]?"

- Muito decepcionado → sinal de PMF (é isto que se mede).
- Um pouco decepcionado → o produto tem valor, mas é substituível.
- Nada decepcionado → sem sinal de PMF neste segmento.

**Por que funciona:** mede necessidade, não satisfação. Uma pessoa pode estar satisfeita com muitos produtos, mas só *precisa* de um.

**Processo:**

1. Pesquise quem já usa, todo mês ou trimestre.
2. Faça a pergunta única acima.
3. Classifique nas 3 faixas.
4. Calcule o % "muito decepcionado" por segmento (perfil, geografia, caso de uso, faixa de preço, tipo de comprador).
5. Se passa de 40% num segmento, esse segmento tem PMF; abaixo de 40%, falta trabalho.
6. Identifique por que quem não está "muito decepcionado" não está: falta de função? Perfil errado? Onboarding ruim?

### Trilha 2: sinal de retenção (comportamento)

**A métrica:** curva de retenção por coorte na frequência da ação-chave.

- Defina a **ação-chave**: o comportamento que indica que a pessoa teve valor (salvar um item numa rede de inspiração, pedir comida num app de entrega, enviar um e-mail num cliente de e-mail).
- Monte a **curva de retenção por coorte** pela data da primeira compra ou cadastro.
- Plote o % da coorte que repetiu a ação-chave nos dias 7, 30, 60, 90 e 180.
- Compare o formato da curva com a referência da sua categoria.
- Se a curva **achata**, é sinal de retenção de PMF; se **continua caindo**, há descompasso produto-mercado.

**Por que funciona:** retenção revela a verdade que pesquisa de satisfação esconde. É comportamental, não declarativa.

**Processo:**

1. Identifique a ação-chave por produto e segmento.
2. Puxe os dados de coorte todo mês.
3. Acompanhe a curva de retenção.
4. Compare com referências publicadas do seu setor, tratando-as como ordem de grandeza, não como meta.
5. Se a curva achata, há sinal de PMF nesse segmento.

## Como sintetizar as duas trilhas

**Você não precisa que os dois sinais sejam perfeitos.**

- Estágio inicial (semente): o sinal da pesquisa basta (pode não haver histórico para curvas).
- Estágio de crescimento (série A em diante): a retenção é obrigatória; a pesquisa valida em qual segmento focar.
- Estágio tardio (série B em diante): os dois sinais por segmento, orientando a escolha de segmento e as decisões de produto.

**A síntese:**

- Pesquisa = PMF (40% ou mais) E retenção = PMF (achatada) → **confiança no segmento, escale.**
- Pesquisa = PMF E retenção indefinida → **dinâmica de estágio inicial, siga medindo retenção.**
- Retenção = PMF E pesquisa abaixo de 40% → **a retenção de uma coorte está achatando, mas quem chegou depois ainda não sente necessidade; trabalho de onboarding e produto direcionado.**
- Nenhum dos dois = PMF → **ainda sem sinal; reforce a clareza de mercado, talvez seja preciso mudar de rumo.**

## O que fazer com a medição

Com o PMF medido por segmento:

### Priorização de produto

Pergunte: "que funções movem o 'muito decepcionado'?" ou "que funções aumentam a frequência da ação-chave?"

Só entram no roadmap:

- funções que elevam o sinal "muito decepcionado" num segmento abaixo de 40%;
- funções que melhoram a inclinação da curva de retenção num segmento perto de PMF;
- funções que protegem o PMF num segmento que já o tem.

Evite:

- funções que ninguém pede (construir sem sinal);
- funções que soam legais, mas não se ligam ao sinal de PMF;
- funções que diluem o foco do segmento mais próximo de PMF.

### Priorização de go-to-market

Pergunte: "em que segmentos devemos entrar no mercado?" Ordene por:

1. segmentos com mais de 40% "muito decepcionado" (PMF existe, escale aqui);
2. segmentos entre 30 e 40% (reforce com mensagem e correções de função);
3. segmentos abaixo de 20% (precisam de mudança de rumo ou abandono por ora).

### Planejamento de roadmap

Antes de planejar um trimestre, pergunte:

- "O % de PMF se moveu? Em quais segmentos?"
- "As curvas de retenção melhoraram?"
- "Em que segmento devemos entrar a seguir, dado o avanço do PMF?"

Use métricas de PMF (não palpites) para orientar as metas do trimestre.

## Regras

**FAÇA:**

- Meça PMF todo mês ou trimestre, com a mesma metodologia.
- Segmente por dimensões que importam (perfil, geografia, caso de uso, faixa de preço).
- Compare a retenção das suas coortes com referências publicadas.
- Acompanhe a tendência da pesquisa (40% em fevereiro → 45% em abril indica movimento).
- Recalibre a definição de "ação-chave" quando o produto evoluir.
- Nomeie os segmentos que têm e os que não têm PMF.
- Dê peso à pesquisa no início (semente) e à retenção depois (série A em diante).
- Use a medição para matar ideias rápido (se não move o sinal, não construa).

**NÃO FAÇA:**

- Reportar "PMF médio do mercado": sempre segmente.
- Confundir NPS alto com sinal de PMF.
- Pular a pesquisa porque "temos dados de retenção" (a pesquisa revela o porquê da retenção).
- Usar respostas que não são "muito decepcionado" como sinal.
- Afirmar PMF sem mostrar os dados (% da pesquisa, curva de coorte, clareza de segmento).
- Esperar "dado perfeito" para agir (sinal imperfeito vale mais que nenhum sinal).
- Mudar a definição da ação-chave no meio do trimestre sem explicar.
- Lançar go-to-market num segmento com menos de 25% "muito decepcionado".

## Sinais de que está certo

- O time diz de memória quais segmentos têm PMF e quais não têm.
- O roadmap está explicitamente preso a mover sinais de PMF em segmentos específicos.
- A revisão mensal inclui "assim o % de PMF se moveu" e "por quê".
- O orçamento de go-to-market vai para os segmentos com sinal de PMF mais forte.
- Você matou pelo menos uma função neste trimestre porque não movia o sinal.
- Você acompanha curvas de retenção por segmento, não só "geral".
- A pesquisa roda numa cadência previsível (no mínimo mensal).
- O onboarding de quem entra no time inclui "este é o nosso PMF por segmento e é assim que medimos".

## Exclusões

Esta skill NÃO serve para:

- texto de marketing (é clareza operacional, não posicionamento);
- explicar por que concorrentes não têm PMF (foque no seu);
- prever cancelamento sem dados de retenção (meça o observado, não o previsto);
- pesquisas pontuais que não se repetem todo mês (precisa de tendência, não de retrato);
- PMF em verticais onde você ainda não entrou (só meça onde há usuários).

## Como saber que está funcionando

Quando quem fundou consegue mostrar a um visitante os dados da pesquisa ("40% muito decepcionados"), a curva de coorte ("a retenção achata no mês 3") e dizer qual segmento tem PMF ("grandes empresas no Brasil têm, as pequenas estão chegando, ainda não estamos na Europa"), isso é clareza. Clareza vence velocidade sempre.

## Exemplo

**Entrada:** app de reservas de quadras esportivas. Pesquisa com 180 pessoas: 52 "muito decepcionadas" (29%). Por segmento: donos de quadra 41 de 70 (59%), jogadores avulsos 11 de 110 (10%). Retenção na semana 8: donos 58%, achatada desde a semana 5; jogadores 9%, ainda caindo.

**Saída (resumo):**

- Segmento com PMF: donos de quadra. Os dois sinais concordam: 59% muito decepcionados e curva achatada em 58%. Escale.
- Segmento sem sinal: jogadores avulsos (10% e curva caindo). Não entre em go-to-market aqui agora.
- Média geral de 29% esconde a divisão. Não reporte "29% de PMF".
- Próximo passo: perguntar aos 11 jogadores "muito decepcionados" o que os distingue dos outros 99, antes de decidir se há um subsegmento.
- Roadmap: só funções que aumentem a ação-chave dos donos (reservas confirmadas por semana).

## Lentes (na lente de)

Arquétipos que inspiraram esta skill. Não são pessoas reais e não representam a opinião de ninguém.

- [Analista de Retenção](../../souls/analista-de-retencao.md)
- [Engenheiro de PMF](../../souls/engenheiro-de-pmf.md)

## Referências

- [references/anti-patterns.md](references/anti-patterns.md)
- [references/method.md](references/method.md)
