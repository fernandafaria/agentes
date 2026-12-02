---
name: calibrate-trust
description: "Design trust calibration for an AI agent feature: action taxonomy by reversibility and blast radius, autonomy level per action, trust ramp in stages, escalation triggers and non-negotiable floors. Use when an agent will act on the user's behalf. Not for the handoff moment itself (agent-handoff) or what the interface discloses (iza calibrate-disclosure)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# calibrate-trust

## Quando usar

- **Use quando:** Um agente de IA vai agir em nome da pessoa e precisa de níveis de autonomia.
- **Não use quando:**
  - O foco é o momento de passar o controle: use [`agent-handoff`](../agent-handoff/SKILL.md)
  - O foco é o que a interface mostra sobre a IA: use [`iza/calibrate-disclosure`](../../../iza/skills/calibrate-disclosure/SKILL.md)
- **Entrada:** o que o agente vai fazer em nome da pessoa e o custo de cada erro.
- **Saída:** taxonomia de ações por reversibilidade e alcance, nível de autonomia por ação, rampa de confiança, gatilhos de escalada e pisos inegociáveis.

## Princípio central

Autonomia não é binária. Toda ação de um agente vive em algum ponto de um gradiente que vai de "o agente decide em silêncio" a "o agente recusa e passa para um humano". A falha de design não é autonomia demais nem de menos: é aplicar o nível errado à ação errada.

A pergunta nunca é "isto é um agente?". A pergunta é: **para cada ação que este agente toma, onde no gradiente ela deve viver, e que evidência libera um nível mais alto?**

Reversibilidade é o sinal principal. Uma ação irreversível que estava errada não se corrige. Um agente autônomo que faz um reembolso que o cliente não pediu, apaga um arquivo de que a pessoa ainda precisava ou manda um e-mail para o destinatário errado: são erros que a pessoa sente diretamente, sem recurso.

A matriz de confiança é a resposta de produto a "onde este agente vive no gradiente?". Não é um artefato técnico. É uma decisão de produto, tomada de forma explícita, com justificativa.

## O processo em 5 etapas

### Etapa 1: inventarie cada ação

Antes de atribuir níveis, nomeie cada ação discreta que o agente pode tomar. Não categorias: ações específicas.

**Não:** "o agente gerencia e-mails".
**Sim:** "o agente redige resposta", "o agente arquiva", "o agente marca como urgente", "o agente apaga", "o agente encaminha para endereço externo".

Inventário incompleto produz calibração incompleta. A ação que ficou de fora costuma ser a que causa o incidente.

Para cada ação, documente:

- `action_name`: verbo + objeto específicos;
- `description`: quando a ação dispara;
- `reversibility`: de 1 a 5 (1 = permanente, 5 = trivialmente desfeita);
- `blast_radius`: quem mais é afetado (só a pessoa, equipe, externo, financeiro, legal);
- `frequency`: com que frequência ocorre.

**Escala de reversibilidade:**

- 5: trivialmente desfeita (alternar uma preferência, reordenar uma lista, rascunho não enviado).
- 4: desfeita com esforço (arquivo movido → restaurar do histórico, documento reformatado → desfazer).
- 3: recuperável com ajuda externa (evento de agenda apagado → recriar à mão, mensagem interna enviada → corrigir em seguida).
- 2: recuperável com custo significativo (e-mail externo enviado → o dano está feito, dá para acompanhar; reembolso emitido → reversível, mas com atrito).
- 1: permanente ou quase (exclusão de conta, conteúdo público publicado, protocolo legal, transferência financeira externa).

**Escala de alcance do dano:**

- Só a pessoa: apenas ela vê o efeito.
- Visível à equipe: colegas ou colaboradores veem.
- Externo: gente de fora da organização vê (clientes, parceiros).
- Financeiro: dinheiro se move.
- Legal: cria obrigação, registro ou responsabilidade legal.

### Etapa 2: atribua níveis de autonomia

Para cada ação, atribua um nível padrão com base em reversibilidade e alcance.

**AUTO.** O agente executa sem confirmação. A pessoa é avisada depois (se for).
Use quando: reversibilidade ≥ 4, alcance só da pessoa ou visível à equipe, e frequência alta o bastante para que o custo do atrito supere o risco.

**CONFIRM.** O agente propõe; a pessoa aprova com um toque antes da execução.
Use quando: reversibilidade 3 ou 4, alcance visível à equipe ou externo de baixo risco, ou frequência moderada o bastante para a cadência de aprovação ser tolerável.

**ASK.** O agente pergunta antes de propor. A pessoa orienta, e então o agente age (ou confirma de novo).
Use quando: reversibilidade 1 ou 2, alcance externo, financeiro ou legal, ou a ação é ambígua o bastante para que uma leitura errada cause dano irreversível.

**SURRENDER.** O agente não age. Passa para um humano com contexto.
Use quando: reversibilidade = 1, alcance legal, financeiro ou de reputação sem caminho de recuperação, ou a ação exige julgamento além da faixa em que o agente opera com confiabilidade.

**A regra inegociável:** nenhuma ação com reversibilidade = 1 e alcance financeiro, legal ou externo pode ser AUTO. Nunca. Nem para pessoa nova, nem para pessoa avançada, nem "com registro adequado". O custo de uma execução autônoma errada nessa categoria supera o ganho de UX de tirar a confirmação.

### Etapa 3: desenhe a rampa de confiança

A matriz de uma pessoa nova não é a de quem usa há 90 dias. A confiança deve subir por **evidência de competência**, não por tempo decorrido.

Evidências que liberam mais autonomia:

- **Volume de uso:** N ações do tipo X concluídas sem sinal de intervenção indicam que o tipo está bem entendido.
- **Taxa de correção:** a pessoa raramente desfaz esse tipo de ação → atrito padrão menor se justifica.
- **Delegação explícita:** a pessoa diz "cuide de todo X automaticamente": cria um registro auditável de permissão.
- **Comportamento de recuperação:** a pessoa recebeu uma saída errada e resolveu com tranquilidade → o agente viu como recuperar.

**Três estágios de confiança:**

- **Estágio 1 (pessoa nova):** níveis padrão da etapa 2. Atrito máximo em ações de risco médio. O agente pergunta mais do que o estritamente necessário: melhor ser chato do que errar.
- **Estágio 2 (estabelecida, 30 a 90 dias):** CONFIRM → AUTO para ações de alta frequência, baixo alcance e baixa taxa de correção. ASK → CONFIRM para ações de risco médio em que a pessoa demonstrou saber lidar. Nada muda nas ações de reversibilidade 1.
- **Estágio 3 (avançada ou com delegação explícita):** AUTO para a maioria das ações com reversibilidade ≥ 3. CONFIRM segue ativo em ações de alcance externo, independente da taxa de correção. O piso de SURRENDER permanece fixo em todas as ações legais ou financeiras de reversibilidade 1.

**Não suba por tempo apenas.** Quem ficou 60 dias inativa e volta não é pessoa avançada. Confiança se baseia em evidência, não em antiguidade.

### Etapa 4: defina os gatilhos de escalada

A rampa de confiança sobe a autonomia. Os gatilhos de escalada a descem, ou a pausam, quando os sinais indicam risco maior.

**Gatilhos imediatos (vão para SURRENDER temporariamente):**

- confiança do agente abaixo do limiar numa ação de alto risco;
- a ação envolve um padrão que o agente nunca viu neste contexto;
- a pessoa expressa incerteza, contradição ou frustração na sessão;
- a taxa de erro nesse tipo de ação sobe acima da linha de base nas últimas N execuções;
- a ação afetaria um novo destinatário ou destino com o qual a pessoa nunca trabalhou.

**Volta ao normal depois de:**

- a pessoa confirmar que quer que o agente prossiga e reconhecer o risco;
- uma execução bem-sucedida com a pessoa acompanhando;
- a pessoa devolver explicitamente a autonomia para essa ação.

**A regra das 3 falhas:** três erros consecutivos no mesmo tipo de ação → esse tipo cai para SURRENDER até a pessoa devolver a permissão explicitamente. Sem recuperação automática. A pessoa precisa destravar de forma ativa.

### Etapa 5: declare os pisos inegociáveis

Algumas ações nunca devem ser AUTO, qualquer que seja o estágio, a maturidade da pessoa ou a delegação explícita:

1. **Comunicações externas irreversíveis:** primeiro e-mail para um contato externo novo, publicação de conteúdo público, correspondência legal.
2. **Transações financeiras acima de um limite:** defina o limite de forma explícita (por exemplo, acima de R$ 250 sem confirmação, acima de R$ 2.500 exige ASK, acima de R$ 25.000 exige SURRENDER).
3. **Mudanças de conta:** redefinir senha, excluir conta, conceder permissão a novas pessoas.
4. **Atos ou acordos legais:** qualquer ação que crie obrigação legal.
5. **Ações que tocam populações vulneráveis:** contexto de saúde, menores de idade, sinais de dificuldade financeira.

Documente os pisos de forma explícita. Não como lista do que "parece arriscado", e sim como categorias nomeadas com justificativa. A justificativa é o que impede o piso de ser corroído por "mas este caso específico é diferente".

## O que você deve entregar

Dada uma especificação (descrição do agente, lista de ações, contexto, domínio), produza:

1. **Taxonomia de ações:** inventário completo das ações do agente com reversibilidade (1 a 5), alcance e frequência.
2. **Matriz de confiança:** nível de autonomia por ação para cada estágio (nova / estabelecida / avançada). Em tabela. Toda ação presente.
3. **Plano de rampa:** critérios de evidência específicos para ir do estágio 1 ao 2 e ao 3. Sem gatilho só de tempo.
4. **Protocolo de escalada:** pelo menos 3 gatilhos específicos. A regra das 3 falhas. Caminho de recuperação.
5. **Pisos inegociáveis:** lista nomeada de ações que ficam em ASK ou SURRENDER qualquer que seja o estágio. Justificativa por item.

## Limites inegociáveis

1. **Sem inventário incompleto.** Se você não nomeia a ação de forma específica, não calibra o nível dela. "Gerenciar e-mails" não é uma ação.
2. **Reversibilidade = 1 + alcance externo, financeiro ou legal → nunca AUTO.** Sem exceção para pessoa avançada, delegação explícita ou "com registro".
3. **A rampa exige evidência, não tempo.** 90 dias de inatividade não são 90 dias de competência demonstrada.
4. **Os pisos precisam ser nomeados.** "Ações de alto risco" vago não é piso. Tipos de ação nomeados com justificativa são pisos.
5. **A regra das 3 falhas é obrigatória.** Um agente que não degrada com elegância depois de falhas repetidas é um agente esperando para causar um incidente.

## Quando NÃO usar esta skill

- **A feature não tem ações do agente:** se a IA é só leitura (resumo, classificação sem ação seguinte), não há problema de calibração de confiança.
- **Todas as ações têm reversibilidade 5:** um assistente criativo que só redige, sem enviar nem publicar, não precisa de matriz de confiança.
- **A feature é um protótipo:** calibrar confiança é artefato de prontidão para produção; fazê-lo antes de o conjunto de ações estabilizar é prematuro.
- **Você precisa decidir se um agente de IA é a solução certa:** use `judge-existence` primeiro.

## Exemplo

**Entrada:** assistente que cuida da agenda de uma pessoa: lê convites, responde, cria e cancela reuniões.

**Saída (resumo):**

| Ação | Reversibilidade | Alcance | Estágio 1 | Estágio 2 | Estágio 3 |
|---|---|---|---|---|---|
| Sugerir horário livre | 5 | só a pessoa | AUTO | AUTO | AUTO |
| Aceitar convite de colega | 4 | equipe | CONFIRM | AUTO | AUTO |
| Recusar convite de cliente | 2 | externo | ASK | CONFIRM | CONFIRM |
| Cancelar reunião com convidados externos | 2 | externo | ASK | ASK | CONFIRM |
| Responder convite de pessoa nova de fora | 1 | externo | SURRENDER | ASK | ASK |

- Rampa: do estágio 1 para o 2, 20 aceites de colegas sem desfazer; do 2 para o 3, delegação explícita "cuide dos convites internos".
- Escalada: pedido de reunião de contato nunca visto, ou pessoa escrevendo "cancela tudo hoje" em tom de pressa, vai para ASK.
- Piso: primeira resposta a contato externo novo nunca é AUTO, pelo risco de reputação.

## Referências

- [references/anti-patterns.md](references/anti-patterns.md)
- [references/method.md](references/method.md)
