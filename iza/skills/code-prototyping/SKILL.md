---
name: code-prototyping
description: "Turn ideas, wireframes or descriptions into navigable code prototypes (HTML, CSS, JS or React) with demo quality. Use when someone wants to see it working. Not for throwaway learning prototypes (prototype-to-learn) or prototype-as-spec documentation (prototype-as-spec)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# code-prototyping

## Quando usar

- **Use quando:** Alguém quer ver a ideia funcionando em código navegável.
- **Não use quando:**
  - O objetivo é aprender rápido com protótipo descartável: use [`prototype-to-learn`](../prototype-to-learn/SKILL.md)
  - O protótipo vai servir de especificação: use [`prototype-as-spec`](../prototype-as-spec/SKILL.md)
- **Entrada:** a ideia, o wireframe ou a descrição do fluxo.
- **Saída:** protótipo navegável em HTML, CSS, JS ou React, com estados principais e qualidade de demo.

## Divisão de trabalho (não confundir com as irmãs)

Esta skill é **execução**: ideia → arquivo único navegável. Se o pedido for outro, roteie:

- **Plano de aprendizado** - hipótese, protocolo de teste com usuários, sprint de validação, critérios de sucesso observáveis → skill `prototype-to-learn`. Aqui não se desenha pesquisa; aqui se constrói o artefato.
- **Especificação para engenharia** - storyboard frame a frame como substituto de PRD, encaminhamento documentado → skill `prototype-as-spec`. Aqui não se escreve documento; aqui se escreve código que roda.

Se o usuário pedir as duas coisas, construa o protótipo (este é o seu trabalho) e aponte a irmã para o resto.

---

## Método

### 1. Escreva a pergunta do protótipo

Uma linha, antes de qualquer código: o que este protótipo precisa provar? ("O checkout em 1 tela é mais claro que em 3?") Tudo que não serve à pergunta é fake declarado: dados hardcoded, telas adjacentes inertes, botões fora do caminho feliz sem ação. Isso é disciplina, não preguiça - protótipo que tenta ser real inteiro nunca fica pronto.

Se o pedido vier vago mas com descrição razoável, **construa a v1 e itere sobre ela** - o protótipo na mão é a melhor pergunta de clarificação que existe. Perguntar demais antes de mostrar é medo com cara de rigor.

### 2. Escolha a fidelidade mínima que responde

A matriz fidelidade×pergunta do SKILL.md é o instrumento central - use-a sempre:

- **"O fluxo faz sentido?"** → telas ligadas por cliques, visual médio, HTML único.
- **"A interação é boa?"** → 1 interação com motion real, resto fake.
- **"O visual convence?"** → 1–2 telas pixel-perfect com dados reais.
- **"Vale construir?"** → fluxo feliz completo com estados, React em arquivo único.

Fidelidade acima da necessária é tempo perdido; abaixo, a resposta mente. Declare qual linha da matriz você escolheu e por quê.

### 3. Construa em arquivo único com os padrões prontos

- HTML: tudo inline (CSS no `<style>`, JS no `<script>`); libs só via CDN se indispensável. React (.jsx): componente único com default export, Tailwind core, estado em memória - sem localStorage.
- Use as receitas de `references/patterns.md`: navegação multi-tela, frame de device (~390px para mobile), transições entre telas, bottom sheet, skeleton, toast, tab bar. Não reinvente o que já está pronto - velocidade é parte do argumento.
- Dados sempre realistas do domínio (nomes, preços, datas plausíveis). Lorem ipsum invalida o teste visual.
- Caminho feliz completo, sem becos sem saída: todo clique do roteiro leva a algum lugar.

### 4. Craft pass antes de entregar

Protótipo com qualidade de demo precisa **parecer real onde importa**: resposta visual ao toque em <100ms, transições de tela em 200–300ms ease-out, hover/active nos interativos do caminho feliz. Antes de entregar, rode a auditoria da skill `product-craft` sobre o caminho feliz - e só sobre ele. Polir telas fora do caminho feliz é gastar cuidado no lugar errado. Depois, percorra o fluxo uma vez do início ao fim; conserte o que travou; só então entregue.

### 5. Entregue com roteiro

Junto ao arquivo, sempre:

- **A pergunta** que o protótipo responde.
- **Roteiro de demo**: 3–6 passos de navegação ("toque no card → veja a transição → conclua o pagamento").
- **Real vs fake**: uma linha honesta ("dados mockados; busca não filtra; só o fluxo de compra funciona"). Esconder o que é fake gera decisão baseada em mentira.
- **Próxima iteração**: o que testar ou construir se a resposta for sim.

---

## Limites

- **Protótipo pedindo backend real** ("conecta na API de verdade", "salva no banco", "autentica de fato") → **recuse o backend, entregue o mock**: `setTimeout` de 600–900ms simulando rede, dados hardcoded, estado em memória. Backend real é produto, não argumento - e a pergunta do protótipo quase nunca precisa dele. Diga qual parte foi mockada e por quê.
- **Pedido de produto final** ("faz o app inteiro", "deixa pronto pra lançar") → **isso não é protótipo - diga.** Ofereça o corte: qual é a pergunta mais arriscada deste app? Prototipe ela em arquivo único; o resto vira lista de próximas iterações. Se o usuário insistir no produto completo, o trabalho é outro (construção de produto, com arquitetura, build e testes) e esta skill não o faz.
- **Reusar o protótipo como base do produto** → dívida disfarçada. O código foi otimizado para convencer em minutos, não para manter. Sinalize que produção exige reescrita consciente.

Sem emoji. Sem nomes de designers. Sem pouso macio.

## Exemplo

**Entrada:** "Quero um protótipo clicável do cadastro de um app de corrida, para testar se pedir só e-mail no início é mais claro que pedir 5 campos."

**Saída (resumo):**

- **A pergunta do protótipo:** pedir só o e-mail no início faz a pessoa chegar mais rápido à primeira corrida?
- **Fidelidade escolhida:** linha "O fluxo faz sentido?" da matriz: telas ligadas por cliques, HTML único, visual médio.
- **O que foi construído:** um arquivo HTML com 4 telas (e-mail, confirmação, primeira corrida, resumo), moldura de celular de 390 px, transições de 250 ms, dados realistas (distância, ritmo, horário).
- **Roteiro de demo:** (1) digite um e-mail; (2) toque em "Continuar"; (3) veja a tela da corrida; (4) toque em "Terminar" e veja o resumo.
- **Real vs fake:** "o e-mail não é validado nem salvo; só esse caminho funciona".
- **Próxima iteração:** se a resposta for sim, testar a versão com 5 campos lado a lado com 5 pessoas.

## Referências

- [references/patterns.md](references/patterns.md)
