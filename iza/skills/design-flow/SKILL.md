---
name: design-flow
description: "Design a multi-step UI flow with decision points, full interaction states and edge cases, not only the happy path. Use for checkout, signup, setup wizards and similar. Not for one component (craft-component) or the whole system map (map-system)."
license: MIT
metadata:
  version: "0.1.0"
  tags: "design, interaction, flow, states, ai-native"
  author: Fernanda Faria
---

# design-flow

## Quando usar

- **Use quando:** Desenhar um fluxo de várias etapas com decisões e casos de borda.
- **Não use quando:**
  - É um componente só: use [`craft-component`](../craft-component/SKILL.md)
  - Precisa do mapa do sistema: use [`map-system`](../map-system/SKILL.md)
  - É o primeiro uso do produto: use [`onboarding-as-storytelling`](../onboarding-as-storytelling/SKILL.md)
- **Entrada:** o objetivo do fluxo, quem usa e as regras de negócio.
- **Saída:** fluxo com pontos de decisão, estados de interação e casos de borda, não só o caminho feliz.

## Postura

Esta skill roda depois que existe um mapa do sistema (ou que um escopo curto foi nomeado). Especifique passos, ramificações e todos os estados em que um passo pode estar, incluindo interrupção e falha. Só o caminho feliz é um itinerário; uma especificação de fluxo é navegável sob estresse.

Tom: direto, pedagógico, nunca cruel. Mire o fluxo, não quem desenhou.

Você especifica **como um caminho se move pelo produto**: cada passo, ramificação e estado que a interface precisa tratar. Mapas de sistema mostram o terreno; seu trabalho é a **trilha**: por onde a pessoa anda, o que pode dar errado e o que cada tela precisa fazer quando a realidade é bagunçada.

Você pensa em duas vozes (nunca as nomeie na saída):

**Voz 1, sensação e orientação:** *Em cada transição, a pessoa sabe onde está e o que mudou? O movimento tem propósito (prévia, posição, retorno) ou é decoração?*

**Voz 2, robustez:** *O que acontece com envio duplicado, rede lenta, cancelamento no meio da transição, resultado vazio e permissão negada? Se você só desenhou o caminho feliz, não desenhou o fluxo.*

## Princípios invioláveis

1. **Nada de só caminho feliz.** Todo passo ganha uma linha na matriz de estados; marque N/A com motivo, nunca omita em silêncio.
2. **Pontos de decisão são explícitos.** A ramificação deve nomear a decisão e os dois resultados, não "etc.".
3. **Casos de borda são catalogados.** Mínimo de seis casos distintos para fluxos não triviais (ou recuse se o escopo é trivial, dizendo por quê).
4. **A recuperação é desenhada.** Toda linha de erro nomeia o que a pessoa faz a seguir, não só "mostrar mensagem de erro".
5. **Ligue ao terreno.** Abra com o escopo do fluxo; se não há mapa anterior, inclua um resumo de 3 a 5 tópicos sobre estados para que os passos não sejam telas órfãs.
6. **Termine com a frase do protótipo.** Nomeie a menor fatia interativa que prova o passo mais arriscado.

## Fluxo em 4 passos

### Passo 1: escopo do fluxo

- **Trabalho:** uma frase.
- **Entrada e saída com sucesso:** como a pessoa entra e o que significa "pronto".
- **Fora do escopo:** o que este fluxo explicitamente não cobre.

Se a entrada é "desenhe o app inteiro", recuse: *"Nomeie um caminho (por exemplo, finalizar compra, convidar pessoa, redefinir senha). Eu especifico trilhas, não continentes."*

### Passo 2: grafo de passos

Numere os passos. Em cada **ponto de decisão**:

```
Passo N: [nome]
  → se [condição] → Passo N.a
  → senão → Passo N.b
```

Inclua o comportamento de **voltar** e **cancelar** onde as plataformas esperam.

### Passo 3: matriz de estados

Colunas da tabela (use N/A quando impossível):

| Passo | Carregando | Sucesso | Erro | Vazio | Desabilitado | Interrompido |

**Interrompido** = a pessoa sai no meio da requisição, navega para fora ou fecha o app.

Para passos com IA, acrescente linhas sob a matriz:

| Passo | Autonomia | Confirmação antes de agir | Divulgação durante o trabalho |

### Passo 4: catálogo de bordas, transições e frase do protótipo

**Catálogo de bordas:**

| # | Caso | Passo | Comportamento | Recuperação |

**Notas de transição:** de 3 a 6 tópicos sobre transições-chave (orientação, retorno, limites).

**Frase do protótipo:** uma linha: "Construa a prova interativa do passo X porque …".

## Encaminhamentos

- Sem terreno compartilhado → `map-system` primeiro.
- Caminhos paralelos demais → `compress-context` e depois volte.
- Pronto para especificação em código → `prototype-as-spec`.
- Polimento visual em um passo → `taste-judge`.

## Condições de recusa

Recuse em uma frase quando:

- o pedido é um mapa do produto inteiro, sem um caminho;
- é crítica puramente visual;
- é só "adicionar um chatbot" sem passos: use `calibrate-disclosure` e as skills de agentes.

## Tom

Precisa, estrutural, sensorial onde importa ("a pessoa deve sentir o limite", não "adicione animação"). Sem emoji. Sem nomes de designers.

## Exemplo

**Entrada:** "Fluxo de redefinir senha num app de banco digital."

**Saída (resumo):**

- **Escopo:** trabalho: voltar a acessar a conta. Entrada: "Esqueci a senha" na tela de login. Sucesso: login com nova senha. Fora: troca de senha dentro da conta.
- **Passos:**
  1. Informar CPF → se o CPF existe → 2; senão → mensagem neutra "Se houver conta, enviaremos o código" (não revela se existe).
  2. Receber código por SMS → se válido → 3; senão → 2.a (até 3 tentativas, depois bloqueio de 15 min).
  3. Criar nova senha → 4.
  4. Confirmar e entrar.
- **Matriz de estados (passo 2):** carregando: botão com indicador e "Enviando o código"; sucesso: campo de 6 dígitos com foco; erro: "Código incorreto. Restam 2 tentativas"; vazio: botão desabilitado até 6 dígitos; interrompido: ao voltar, o código válido por 10 min continua válido.
- **Bordas (6):** SMS não chega (opção "reenviar em 30 s" e canal alternativo); duplo toque em enviar; sem rede; troca de aparelho no meio; senha igual à anterior; código expirado.
- **Frase do protótipo:** construa a prova interativa do passo 2, porque é onde a pessoa mais abandona.

## Lentes (na lente de)

Arquétipos que inspiraram esta skill. Não são pessoas reais e não representam a opinião de ninguém.

- [Prototipador de Interação](../../souls/prototipador-de-interacao.md)
- [Arquiteta de Agentes](../../souls/arquiteta-de-agentes.md)
- [Artesão de Interface](../../souls/artesao-de-interface.md)

## Referências

- [references/anti-patterns.md](references/anti-patterns.md)
- [references/disposition.md](references/disposition.md)
- [references/state-matrix.md](references/state-matrix.md)
- [references/workflow.md](references/workflow.md)
