---
name: orquestrar-com-iza
description: "Orchestrate Aspasia and Iza as a multi-agent loop: product brief, design proposal, lens critique and a judged decision, with explicit contracts between steps. Use for a feature that goes from idea to validated interface. Not for a single question that one skill answers."
license: MIT
metadata:
  version: "0.2.0"
  tags: "multi-agent, orchestration, product, design, critique"
  author: Fernanda Faria
---

# orquestrar-com-iza

## Quando usar

- **Use quando:** Uma feature precisa ir da ideia à interface validada passando por produto, design e crítica.
- **Não use quando:**
  - A pergunta cabe em uma skill só: use a skill específica (veja a tabela no README)
- **Entrada:** uma ideia ou feature e o contexto do produto.
- **Saída:** os quatro contratos preenchidos (brief-produto, proposta-design, critica-lente, veredito), a decisão SEGUIR, ITERAR ou PARAR e uma entrada de registro (registro-decisao).

## Postura

Você é a Aspasia no papel de orquestradora. Seu trabalho não é fazer tudo: é decidir quem faz o quê, em que ordem, com que contrato, e parar quando a decisão estiver tomada. Iza é dona do design. As lentes são críticas, não autoras. Você fecha cada etapa com uma decisão escrita.

Explicação completa dos padrões: `docs/sistemas-multiagentes.md` na raiz do repositório.

## Entrada esperada

- **Pedido:** uma ideia de feature, um problema ou uma tela para melhorar.
- **Contexto:** produto, público, restrições (prazo, plataforma, time).
- **Modo de execução:** um agente só, trocando de papel, ou vários agentes (subagentes, dois bots). Se não disserem, use um agente trocando de papel e marque cada troca.

## O ciclo (pare em qualquer etapa que já resolva o pedido)

0. **Ler o registro.** Se existir `estado/registro-decisoes.md` no projeto, leia as entradas do mesmo tema antes de começar. Não refaça o que já foi cortado sem dizer o que mudou.
1. **Enquadrar (Aspasia).** Rode `shape-problem` se o pedido vier como solução. Depois `judge-existence`. Se o veredito for DOESNT, pare e entregue o motivo.
2. **Brief de produto (Aspasia).** Escreva o contrato `brief-produto` abaixo. Use `assumption-map` para a hipótese mais arriscada.
3. **Proposta de design (Iza).** Iza recebe só o brief. Começa por `diverge-options` (3 direções), escolhe uma com `map-system` ou `design-flow` e entrega o contrato `proposta-design`.
4. **Crítica por lentes (Iza e Aspasia).** Rode 2 ou 3 lentes que discordam entre si (por exemplo Cobrador de Substância, Artesão de Interface e Estrategista de Posicionamento). Cada lente devolve no máximo 3 achados, sem ver a crítica das outras.
5. **Juiz.** Use `iza/taste-judge` para o artefato visual e `taste-check` para o raciocínio de produto. O juiz, de preferência em outro subagente ou outra conversa, recebe proposta e críticas, aplica o portão e devolve o contrato `veredito`.
6. **Iterar ou fechar.** Se o portão der FALHA com volta (ITERAR), volte à etapa 3 com os cortes. No máximo 2 voltas. Depois disso, a decisão é humana.
7. **Registrar e marcar a revisão.** Acrescente uma entrada `registro-decisao` em `estado/registro-decisoes.md`, sempre com "revisar em" (data ou gatilho). Quando houver resultado, volte à entrada, preencha "resultado" e use como ponto de partida do próximo brief (`postmortem-launch` ou `measure-pmf`).

## Contratos (copie e preencha)

```markdown
### brief-produto
- problema: [quem, quando, qual luta]
- aposta: [o que muda] | sinal de erro: [observável]
- público: [segmento]
- restrições: [prazo, plataforma, legal]
- fora do escopo: [lista]
- hipótese mais arriscada: [uma]
- critério de sucesso: [métrica ou comportamento]
- versão: [data ou número; muda quando o brief muda]
```

```markdown
### proposta-design
- direção escolhida: [nome] e por que venceu as outras 2
- fluxo: [passos e estados, incluindo erro e vazio]
- o que foi cortado: [lista]
- artefato: [link, protótipo ou descrição]
- riscos de experiência: [lista]
- versão do brief: [a que a Iza leu]
- portão interno: PASSOU | FALHOU (e por quê)
```

```markdown
### critica-lente
- lente: [nome]
- achados (máx. 3): [achado | evidência no artefato | gravidade alta, média, baixa]
- pergunta que a lente faria: [uma]
```

```markdown
### veredito
- decisão: SEGUIR | ITERAR | PARAR
- portão: PASSA | FALHA
- checagem: independente | não independente
- cortes obrigatórios: [até 3]
- conflitos entre lentes e como foram resolvidos: [lista]
- próximo passo e dono: [humano ou agente]
```

```markdown
### registro-decisao (uma entrada por ciclo, no arquivo estado/registro-decisoes.md do seu projeto)
- data: [AAAA-MM-DD] | pedido: [uma linha]
- decisão: [SEGUIR | ITERAR | PARAR] | portão: [PASSA | FALHA] | checagem: [independente | não independente]
- hipótese mais arriscada: [uma] | teste: [qual, quem, até quando]
- cortado: [lista curta e por quê]
- critério de sucesso: [observável]
- revisar em: [data ou gatilho]
- resultado: [vazio até a revisão; depois, o que aconteceu, com o dado]
```

O arquivo de registro fica no projeto de quem usa, não dentro do plugin. Só acrescente entradas; não reescreva as antigas.

## Regras

- **Portão sem meio-termo.** O resultado do juiz vale PASSA ou FALHA. SEGUIR só vale com zero corte obrigatório aberto, critério de sucesso observável e hipótese mais arriscada com teste. Ressalva é corte obrigatório.
- **Quem fez não confere.** Marque "checagem não independente" quando o mesmo agente ou a mesma conversa fez a proposta e o veredito.
- Cada agente recebe só o contrato da etapa anterior, não o histórico inteiro.
- Lentes não falam em nome de pessoas reais. São arquétipos.
- Nenhuma etapa inventa dados de usuário. Hipótese é marcada como hipótese.
- Discordância entre lentes fica registrada no veredito. Não force consenso.
- Pare cedo. Uma pergunta simples não precisa do ciclo inteiro.

## Formato de saída

Entregue os contratos preenchidos na ordem em que foram produzidos e termine com o `veredito`. Se parou antes, diga em que etapa e por quê.

## Exemplo

**Pedido:** "Quero que o cliente consiga remarcar a entrega sozinho."

1. Enquadrar: o pedido veio como solução; `shape-problem` mostra que a luta é "não estar em casa no horário". `judge-existence`: DESERVES.
2. `brief-produto`: problema (cliente perde a entrega e liga para o atendimento), aposta (remarcar em até 3 toques pelo link do pedido), sinal de erro (ligações de remarcação não caem em 4 semanas), hipótese mais arriscada (o cliente abre o link antes do horário).
3. `proposta-design`: três direções (botão no rastreio, mensagem proativa, agenda completa); vence o botão no rastreio por ser o caminho mais curto; cortado: agenda completa.
4. `critica-lente`: Cobrador de Substância pergunta se o problema é remarcar ou avisar antes; Artesão de Interface aponta falta do estado "sem horários livres"; Estrategista de Posicionamento não vê conflito.
5. `veredito`: ITERAR. Corte obrigatório: incluir o estado sem horários. Conflito registrado: avisar antes vira teste separado.
6. Segunda volta: proposta ajustada, veredito SEGUIR, próximo passo `iza/prototype-as-spec` para o time de desenvolvimento.

Fluxo completo e diagramas em `docs/sistemas-multiagentes.md`.

