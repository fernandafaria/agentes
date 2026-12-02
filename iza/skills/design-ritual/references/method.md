# Method - design-ritual

> Estrutura completa do ritual de design review em 3 rounds, com script de facilitação,
> papéis, timing e variações por contexto.

---

## O problema que o ritual resolve

Design reviews na maioria dos times sofrem de 5 doenças:

1. **Viraram apresentação.** O designer monta slide, explica decisão, pede "feedback" -
   e recebe "looks good" de volta.
2. **Feedback anônimo.** "O time acha que..." - ninguém sabe quem disse o quê.
3. **Consenso em vez de decisão.** Review termina em "vamos pensar" sem action item concreto.
4. **Evento esporádico.** Monthly review de 2 horas que ninguém lembra o que saiu da anterior.
5. **Crítica cosmética.** Discussão sobre border-radius enquanto o problema é que a hierarquia
   está mentindo sobre o que importa.

O ritual de 3 rounds resolve cada uma delas por design.

---

## Pré-condições

Antes do ritual começar, verifique:

- [ ] Artefato concreto existe (tela, fluxo, spec, protótipo, componente). Não pode ser ideia abstrata.
- [ ] Artefato está visível para todos (Figma, tela compartilhada, PDF, print).
- [ ] Papéis definidos: presenter, participants (3-6 ideal), scribe.
- [ ] Time box: 25 minutos (5 + 15 + 5).
- [ ] Canal de documentação aberto (Notion, doc, Slack thread - onde o scribe escreve).
- [ ] Próximo horário na agenda (daily cadence ideal, mínimo semanal).

---

## Script do facilitador

### Abertura (1 minuto)

> "Isso não é apresentação. Isso não é reunião de aprovação. Isso é um ritual de 3 rounds
> pra desenvolver nosso olho coletivo.
>
> Round 1 - 5 minutos de silêncio. Ninguém fala. O [presenter] não explica nada.
> A gente olha. O trabalho fala por si.
>
> Round 2 - 15 minutos de discussão. Cada pessoa fala por nome, com precisão.
> 'Tá meio estranho' não existe. A gente articula exatamente o que vê.
> O [presenter] só escuta - não defende, não explica.
>
> Round 3 - 5 minutos de decisão. O [presenter] escolhe 3 ações com owner, prazo,
> e critério de done. Não é consenso - é decisão.
>
> [Scribe] documenta tudo. Próxima sessão começa revisando essas 3 ações.
>
> Round 1 começa agora. Silêncio por 5 minutos."

---

### Round 1 - Silent Review (5 minutos)

**Regra de ouro:** Silêncio absoluto. Ninguém digita, ninguém anota no mesmo doc
(anotações pessoais em caderno ok, mas sem compartilhar). O presenter não introduz,
não contextualiza, não justifica.

**O que cada um faz em silêncio:**

1. Deixa o olho pousar naturalmente - onde foi parar primeiro?
2. Identifica **1 coisa que está funcionando** (específica: "o espaçamento entre
   cards cria ritmo de leitura claro", não "tá bonito").
3. Identifica **1 coisa que não está funcionando** (precisa: "o CTA secundário
   tem o mesmo peso visual do primário - o olho não sabe onde clicar").
4. Formula pergunta interna: "o que esse trabalho está tentando dizer?"

**Por que funciona:**
- Elimina o viés de "primeira impressão do presenter". O trabalho é julgado pelo
  que é, não pelo que o presenter diz que é.
- Força o músculo de observação. Designer que não consegue olhar 5 minutos em
  silêncio não está vendo - está reagindo.
- Cria baseline comum. Todo mundo viu a mesma coisa antes de falar.

---

### Round 2 - Discussion (15 minutos)

**Regra de ouro:** Cada pessoa fala por nome. O presenter escuta. Sem defesa.

**Protocolo de fala:**

1. Facilitador chama um participante por vez.
2. Participante diz nome e faz 3 movimentos:
   - "Meu olho foi primeiro para [elemento X]."
   - "O que está funcionando: [observação precisa]."
   - "O que não está funcionando: [observação precisa, com vocabulário]."
3. Depois que todos falaram uma vez, abre-se floor para follow-up.
4. Follow-up é para **construir** sobre observação alheia, não para discordar
   por discordar. "Sobre o que [nome] disse da hierarquia - eu vejo o mesmo
   no fluxo entre a tela A e B. O ritmo quebra na transição."
5. Discordância é bem-vinda e documentada. "Eu discordo sobre o CTA - acho que
   o peso igual é intencional porque as duas ações são iguais em importância."
   O scribe registra: "Divergência: CTA peso - [nome A] vs [nome B]."

**Perguntas-guia que o facilitador pode usar (se a discussão travar):**

- "O que esse trabalho está tentando dizer em uma frase?"
- "Se você apagasse 30% dessa tela, o que sumiria primeiro?"
- "Tem alguma decisão aqui que não tem um nome?"
- "O que acontece se ninguém mexer nisso por 6 meses - ainda funciona?"
- "Qual palavra a gente não tem ainda pra descrever o problema?"

**O que NÃO fazer no Round 2:**
- "Isso aqui é o que o usuário pediu..." (defesa)
- "Mas o prazo era curto..." (justificativa)
- "Todo mundo concorda?" (consenso-seeking)
- "Vamos deixar anônimo pra galera ficar confortável" (anônimo = sem accountability)

---

### Round 3 - Decision (5-10 minutos)

**Regra de ouro:** O presenter decide. Não é votação. Não é consenso. É decisão com nome.

**O presenter:**

1. Digere o que ouviu (1 minuto em silêncio, opcional).
2. Seleciona **exatamente 3** action items do que foi discutido.
3. Para cada um, declara:

```
Ação 1: [o que vai mudar - específico]
  Responsável: [nome]
  Até: [data ou "próxima sessão"]
  Pronto quando: [critério visível e testável]

Ação 2: [o que vai mudar]
  Responsável: [nome]
  Até: [data ou "próxima sessão"]
  Pronto quando: [critério]

Ação 3: [o que vai mudar]
  Responsável: [nome]
  Até: [data ou "próxima sessão"]
  Pronto quando: [critério]
```

4. Explica brevemente por que essas 3 (e não outras): "Escolhi hierarquia, fluxo
   de erro, e microcopy - porque são as 3 com maior alavancagem agora. As
   observações sobre cor e ícone ficam para a próxima."

**Por que 3 e não mais:**
- Mais de 3 vira checklist. Checklist não desenvolve taste.
- 3 ações é o máximo que um designer consegue resolver com qualidade em um ciclo curto.
- Se sobraram observações importantes fora das 3, elas voltam na próxima sessão -
  ou o presenter revisa a priorização.

**Accountability do presenter:**
As 3 ações são o contrato. Na próxima sessão, a primeira coisa que o time faz é
revisar: foram feitas? Se não, por quê? A pergunta não é acusatória ("por que
você não fez?") - é diagnóstica ("o que impediu? A ação era grande demais? O
critério tava vago? Algo mais urgente surgiu?").

---

### Fechamento (1 minuto)

Scribe compartilha o documento com:
- Data, participantes, presenter
- Observations por nome (Round 2)
- Divergências registradas
- 3 action items (Round 3)
- Data da próxima sessão

Facilitador encerra:

> "Próxima sessão [data/hora]. Começamos revisando as 3 ações. Obrigado."

---

## Variações por contexto

### Daily crit (15 minutos)

Versão comprimida:
- Round 1: 3 minutos de silêncio
- Round 2: 8 minutos de discussão (2-3 pessoas falam, não todo mundo)
- Round 3: 3 minutos de decisão (2 ações, não 3)
- Sem scribe formal - o presenter anota as próprias ações

### Deep review (45 minutos)

Para trabalho complexo (arquitetura de informação, fluxo multi-tela, redesign):
- Round 1: 10 minutos de silêncio (precisa de mais tempo pra absorver)
- Round 2: 25 minutos de discussão
- Round 3: 10 minutos de decisão (ainda 3 ações - mas mais profundas)

### Async review (time distribuído)

Quando o time não está no mesmo fuso:
- Presenter posta artefato + link pra doc de observações
- Participantes têm 4 horas pra adicionar observações (com nome) no doc
- Presenter lê tudo, faz Round 3 sozinho - 3 ações postadas no doc
- Sync opcional de 10 minutos pra discutir divergências

---

## Métricas de saúde do ritual

Depois de 5 sessões, avalie:

1. **Tempo médio do Round 1 caindo?** Sinal de que o time está desenvolvendo
   olho mais rápido. Se não caiu, aumentar tempo de silêncio.

2. **Vocabulário expandindo?** O time usa palavras novas? "Peso visual",
   "ritmo", "respiro"? Se não, facilitador força com perguntas específicas.

3. **Ações da sessão anterior sendo feitas?** Taxa de conclusão abaixo de 70%
   indica que as ações estão grandes demais ou os critérios estão vagos.

4. **Participantes falando por iniciativa própria no Round 2?** Se o facilitador
   precisa chamar todo mundo, o time não internalizou o ritual.

5. **Silêncio do Round 1 sendo respeitado?** Se alguém quebrou o silêncio em
   2+ sessões, reforce a regra antes da próxima.
