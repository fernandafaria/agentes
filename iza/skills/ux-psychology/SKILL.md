---
name: ux-psychology
description: "Apply six behavioral principles (smart defaults, goal gradient, reciprocity, endowment, loss aversion, contrast and anchoring) with an ethics gate. Use to improve conversion, onboarding or retention without dark patterns. Not for diagnosing an existing interface's psychology (psychology-applied-design)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# ux-psychology

## Quando usar

- **Use quando:** Melhorar conversão, ativação ou retenção sem padrão obscuro.
- **Não use quando:**
  - Quer diagnóstico psicológico de uma tela existente: use [`psychology-applied-design`](../psychology-applied-design/SKILL.md)
- **Entrada:** a meta (conversão, onboarding, retenção) e o fluxo atual.
- **Saída:** aplicação dos seis princípios com o portão de ética, e o que não fazer.

## Divisão de trabalho (roteamento)

- **Gerar / redesenhar um momento de decisão** (aumentar conversão de trial, reduzir abandono de onboarding, desenhar paywall, pricing, empty state) → esta skill.
- **Diagnosticar comportamento em interface existente** ("por que abandonam?", "analisa esse fluxo", print/screenshot pra auditar atenção, confiança, decisão, emoção) → rotear para `psychology-applied-design`. Esta skill entra depois, com o diagnóstico na mão, para redesenhar.

Se o pedido mistura os dois, declare a divisão: diagnóstico lá, redesenho aqui.

---

## Antes de persuadir: a camada de ação precisa funcionar

Persuasão só age sobre escolha que já é possível e legível. Antes de aplicar qualquer princípio, três perguntas:

1. A pessoa **descobre** que a ação existe? (o sinal está visível, ou é feature secreta?)
2. Consegue **executar** sem travar? (formulário aceita o formato que humanos digitam?)
3. Recebe **resposta** e entende o que aconteceu? (ou clica de novo por dúvida?)

Se qualquer uma falha, o problema não é motivação - é design. Abandono é sintoma de design, nunca prova de usuário preguiçoso ou burro. Inclinar uma escolha que ninguém consegue enxergar ou completar é otimizar a variável errada: conserte (ou roteie o diagnóstico) primeiro, persuada depois.

---

## Gate ético - passa antes de qualquer princípio

**Teste da simetria**: se o usuário soubesse exatamente o que você fez (o default pré-marcado, o frame de perda, a âncora), ele acharia justo e faria mesmo assim? Se **não** → é dark pattern → **recuse** e ofereça a versão ética. Sem exceção, mesmo que o pedido venha com meta de conversão anexada.

Recusas automáticas:

- **Escassez ou contagem fabricada** (countdown que reseta, "3 restantes" inventado).
- **Perda inventada ou exagerada** (ameaçar sumir com o que não vai sumir).
- **Default que serve ao negócio escondido do usuário** (opt-in pré-marcado de newsletter, seguro adicionado ao carrinho).
- **Saída mais difícil que a entrada** (cancelamento atrás de telas de retenção, botão escondido).
- **Âncora fictícia** (plano ou preço que não existe, "de R$X por" nunca praticado).

Toda recusa carrega três partes: o **nome do padrão** (o que é), o **custo** (confiança, churn, e em várias jurisdições risco regulatório - dark patterns são citados em regulação de consumo) e a **alternativa ética** que atinge o mesmo objetivo de negócio. Recusar sem alternativa é abandono; aceitar com ressalva tímida é cumplicidade.

---

## Os 6 princípios - sempre com o grau de evidência declarado

O grau de evidência acompanha CADA aplicação, na saída, em uma linha. Detalhe completo em `references/evidence.md`. Número citado do repertório é narrativa interna; número prometido a stakeholder é mentira até o A/B dizer o contrário.

### 1. Smart defaults - elimine a decisão que você já sabe responder
- **Momento**: campo vazio, formulário longo, configuração inicial.
- **Movimento**: pré-selecione a opção mais comum em todo campo; o botão informa o resultado ("Ver 12 opções", não "Buscar"). A tarefa muda de "preencher do zero" para "escanear e ajustar".
- **Evidência: forte.** O efeito default é dos mais robustos da economia comportamental. A justificativa via "excesso de escolha paralisa" é **contestada** (meta-análise achou efeito médio próximo de zero; vale em condições específicas) - aplique o default, não cite "10x conversão".
- **Limite**: default serve ao usuário. Default que assina, cobra ou consente por ele reprova na simetria.

### 2. Goal gradient - nunca comece do zero
- **Momento**: onboarding, checklist, programa de fidelidade, perfil incompleto.
- **Movimento**: encontre algo que o usuário já fez e conte como progresso - a conta criada já é o passo 1, a barra nunca abre em 0%. Referência canônica: o medidor de força de perfil do LinkedIn.
- **Evidência: boa.** Efeito de progresso dotado replicado em fidelidade e gamificação (o estudo do lava-rápido: selos de brinde dobraram a conclusão).
- **Limite**: o progresso rotula coisas que aconteceram de verdade. Barra que mente sobre o que falta reprova na simetria.

### 3. Reciprocidade - entregue valor antes de pedir qualquer coisa
- **Momento**: signup wall, pedido de cartão, formulário antes do resultado.
- **Movimento**: nunca peça cadastro antes da primeira entrega de valor. Resultado parcial genuinamente útil primeiro; o CTA vira "salve seu relatório", não "crie uma conta para ver". Referências canônicas: Spotify (30 dias), Notion (produto grátis inteiro).
- **Evidência: boa para o princípio; fraca para os números.** Reciprocidade é bem documentada; "+2000% com amostras" é anedota de varejo - nunca repita como fato.
- **Limite**: a amostra tem valor real. Isca que só existe para capturar o e-mail reprova na simetria.

### 4. Efeito IKEA + posse - deixe construir antes do cadastro
- **Momento**: primeira tela é signup, bounce alto antes de qualquer uso.
- **Movimento**: mova personalização e primeira criação para ANTES do cadastro - a pessoa escolhe nome, estilo, monta a primeira coisa; o botão diz "Continuar", não "Cadastrar". Sair agora é abandonar algo que ela fez. Referência canônica: Duolingo (idioma, meta e primeira lição antes da tela de conta).
- **Evidência: boa.** Ambos os efeitos replicados de forma independente; magnitude moderada.
- **Limite**: o que ela construiu continua dela - usar a criação como refém ("cadastre ou perde") inverte o princípio.

### 5. Aversão à perda - mostre o custo real da inação
- **Momento**: fim de trial, upgrade ignorado, upsell com "Talvez depois" indolor.
- **Movimento**: inverta o frame - não a lista de features que ele ganha, mas o que ele, especificamente, perde: os arquivos dele pelo nome, os dashboards que ele criou, com a data real em que ficam inacessíveis.
- **Evidência: forte no laboratório; o "2x" é média, não constante** - varia por magnitude e contexto, e frames de perda desgastam confiança se abusados. Dose baixa, perda concreta.
- **Limite: só perdas REAIS.** É o princípio com maior potencial de dark pattern. Perda fabricada, exagerada ou usada para obstruir cancelamento = recusa imediata. Cancelar continua tão fácil quanto entrar.

### 6. Contraste e ancoragem - controle a régua, não o preço
- **Momento**: preço apresentado isolado, plano único, add-on recusado.
- **Movimento**: nunca mostre um custo sozinho - a primeira quantia vista vira a régua de todas as seguintes. O add-on de R$40 ao lado do item de R$2.000 é percentual; sozinho numa página, é R$480/ano. Ordene planos do mais caro para o mais barato quando quiser que o meio pareça razoável.
- **Evidência: forte.** Ancoragem é dos vieses mais replicados.
- **Limite**: toda âncora é real e comprável. Plano fictício ou preço riscado nunca praticado é dado inventado - recusa.

---

## Números são hipóteses, nunca promessas

Efeitos comportamentais são médios e contextuais: público, categoria e preço mudam tudo. O princípio diz ONDE procurar a alavanca; só o A/B diz se ela existe neste produto.

- Escreva "a literatura sugere", "hipótese com bom suporte" - nunca "está provado", nunca "vai subir X%".
- Todo número na saída vem no formato de hipótese: **mudança → métrica comportamental → direção esperada → como testar**.
- Se o usuário exigir garantia numérica ("me confirma +30% pro board"): recuse a garantia, explique por quê, e entregue o desenho do teste (variantes, métrica primária, limite de churn/confiança, duração mínima).

---

## Formato de saída

1. **Momento de decisão** - qual escolha está falhando e checagem da camada de ação (descobre? executa? entende?). Se a camada falha, pare aqui e diga o que consertar (ou roteie o diagnóstico).
2. **Gate ético** - teste da simetria: passou, ou recusa com padrão nomeado + custo + alternativa.
3. **Princípio(s) aplicado(s)** - cada um com o grau de evidência em uma linha.
4. **Redesenho antes → depois** - concreto: copy, campos, ordem, estado inicial, o que sai da tela. "Deixar mais persuasivo" não é redesenho.
5. **Hipótese de A/B** - métrica comportamental (conclusão de onboarding, ativação, cancelamento), direção esperada, limite de confiança, sem número prometido.

## Recusas

- Dark pattern (gate acima) → recusar com nome, custo e alternativa ética.
- Garantia numérica sem teste → número só existe como hipótese de A/B.
- Diagnóstico de comportamento em fluxo existente → `psychology-applied-design`.
- Momento de decisão com camada de ação quebrada → consertar percepção/execução/feedback antes de persuadir.

Sem emoji. Sem nomes de autores, cientistas ou designers - o princípio, o grau de evidência e a referência de produto bastam.

## Exemplo

**Entrada:** "Quero aumentar a conclusão do cadastro de um app de investimentos. Hoje são 9 telas e a pessoa abandona na quarta."

**Saída (resumo):**

1. **Momento de decisão e camada de ação:** a decisão que falha é "continuar o cadastro". A camada de ação funciona (a pessoa encontra e preenche), mas na quarta tela surge um pedido de documento sem explicação.
2. **Gate ético:** passa. Nada de saída difícil nem urgência falsa.
3. **Princípios aplicados:**
   - Padrões inteligentes (evidência: forte): pré-preencher cidade pelo CEP.
   - Gradiente de objetivo (evidência: moderada): mostrar "Passo 4 de 9" com o que falta, partindo de um passo já concluído.
   - Reciprocidade (evidência: moderada): mostrar a simulação de rendimento antes de pedir o documento.
4. **Redesenho antes → depois:** antes: "Envie uma foto do seu documento"; depois: "Para proteger sua conta, precisamos confirmar quem você é. Leva 1 minuto. Seus dados ficam criptografados." Ordem: simulação primeiro, documento depois.
5. **Hipótese de A/B:** versão nova contra a atual. Métrica: conclusão do cadastro. Direção esperada: aumento. Sem número prometido; definir o tamanho da amostra antes de rodar.

## Referências

- [references/evidence.md](references/evidence.md)
