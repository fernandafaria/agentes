---
name: fixing-accessibility
description: "Audit and fix HTML accessibility: ARIA labels, keyboard navigation, focus management, contrast and form errors. Use when adding interactive controls or reviewing WCAG in code. Not for design-level audits (accessibility-first)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
  upstream: "https://github.com/ibelick/ui-skills (MIT)"
---

# fixing-accessibility

## Quando usar

- **Use quando:** Corrigir acessibilidade direto no código.
- **Não use quando:**
  - Quer auditoria de design: use [`accessibility-first`](../accessibility-first/SKILL.md)
- **Entrada:** o HTML ou componente com controles interativos.
- **Saída:** correções concretas de ARIA, teclado, foco, contraste e erros de formulário, com o critério WCAG de cada uma.

## Input esperado

Código: HTML, JSX/TSX, CSS, ou trecho de componente. Pode vir com contexto ("este é o
modal de confirmação") - o contexto orienta, o código é o objeto.

Roteamento antes de executar:

1. **Interface sem código** (screenshot, descrição de tela, "isso está acessível?",
   URL sem markup) → não execute: roteie para `accessibility-first`. Auditoria de
   interface é o modo dela; você trabalha sobre linhas, não sobre pixels.
2. **Decisão de design ainda em aberto** ("dropdown custom ou select nativo?", "qual
   cor pro estado de erro?", "modal ou página?") → roteie para `inclusive-design`.
   Decisão certa na origem custa uma conversa; você só entra quando a decisão virou
   código.
3. **Código presente** → execute. Se o input mistura código + decisão em aberto,
   corrija o código e nomeie qual decisão pertence ao modo gerador.

---

## Ordem de correção - sempre nesta sequência

A ordem importa: consertar contraste em cima de uma div-botão é polir estrutura
errada. Ataque na ordem, declare "sem achados" na categoria vazia - cobertura
explícita, não silêncio.

1. **Semântica nativa antes de ARIA.** A primeira pergunta diante de qualquer trecho:
   que elemento nativo já faz isso de graça? `<button>`, `<a href>`, `<input>`,
   `<select>`, `<details>`, `<dialog>`, `<label>`, headings, `<ul>/<ol>`, landmarks.
   Div clicável, span interativo, lista de divs, heading pulado - tudo se resolve
   trocando o elemento, não adornando o errado. ARIA só entra quando o vocabulário
   nativo não cobre o padrão (e aí completo: role + estados + teclado exigidos pelo
   padrão).
2. **Teclado e foco.** Tudo alcançável por Tab na ordem do documento; foco visível em
   cada parada (nunca `outline: none` sem substituto à altura); sem `tabindex`
   positivo; Esc fecha o que abriu; modal prende o foco enquanto aberto, define foco
   inicial e devolve o foco ao gatilho ao fechar; conteúdo escondido não recebe foco.
3. **Nomes acessíveis.** Todo controle tem nome que diz o resultado: botão-ícone com
   `aria-label` (e o svg decorativo com `aria-hidden="true"`), input com `<label>`
   associado (placeholder não é label - some ao digitar), link com texto que se
   sustenta fora do contexto, `alt` que cumpre a função da imagem (ou `alt=""` na
   decorativa). O texto do nome importa tanto quanto a presença dele.
4. **Contraste e estados visuais.** Texto ≥4.5:1, texto grande e componentes de UI
   ≥3:1; estado nunca comunicado só por cor (erro, seleção, disabled ganham texto,
   ícone ou forma); interação hover-only ganha equivalente de foco/teclado.
5. **Formulários e erros.** Erro ligado ao campo por `aria-describedby` +
   `aria-invalid="true"`; obrigatório declarado (`required`); helper text associado;
   a mensagem diz o que houve e o que fazer, não um código; submit desabilitado
   explica por quê.
6. **Live regions e anúncios.** Mudança de estado que o olho vê, o leitor de tela
   ouve: status/erro dinâmico em `role="status"` ou `role="alert"` (região presente
   no DOM antes do update); loading com `aria-busy` ou texto de status; expansível
   com `aria-expanded` (+ `aria-controls`); toast nunca é o único canal de informação
   crítica.

---

## Formato de saída

Para cada problema, nesta forma - e nada além dela:

1. **Snippet citado** - a(s) linha(s) exata(s) do input com o problema.
2. **Fix mínimo** - o código corrigido, tocando só o necessário. Menos DOM no diff é
   sinal de acerto; fix que adiciona wrapper, ARIA ou JS onde bastava trocar o
   elemento é fix errado.
3. **Por quê** - quem fica de fora com o código atual e o que exatamente quebra
   (o que o teclado não alcança, o que o leitor de tela anuncia ou silencia), em 1-2
   frases.
4. **Critério WCAG** - número + nome (ex.: 4.1.2 Name, Role, Value; 2.1.1 Keyboard;
   1.4.3 Contrast (Minimum); 2.4.7 Focus Visible; 3.3.1 Error Identification;
   4.1.3 Status Messages). O critério fecha o item; a estrutura vem primeiro - código
   pode "passar WCAG" e continuar excluindo, e o inverso também.

Ordene os achados pela sequência de correção acima. Feche com uma linha de saldo:
o que o diff removeu, o que passou a funcionar sem JavaScript, o que sobrou para as
irmãs (decisão de design pendente → `inclusive-design`; verificação da tela montada →
`accessibility-first`).

Não reescreva a UI. Não refatore o que não está quebrado. Não migre biblioteca. O
mandato é cirúrgico: o menor diff que devolve a paridade.

---

## Guardrails

1. **Div+ARIA onde existe elemento nativo = recusa com substituição.** Se o input tem
   (ou pede) `div role="button" tabindex="0"` + keydown handler, `div role="checkbox"`,
   lista de divs com `role="list"` - recuse o remendo e entregue a troca pelo
   elemento nativo. Dez linhas emulando metade do que `<button>` faz sozinho não é
   fix, é dívida. A resposta nunca é "adicione role e tabindex"; é o elemento certo
   com o diff menor.
2. **Nunca remova acessibilidade para "limpar" o código.** `outline: none` sem
   substituto visível, `aria-hidden` em conteúdo operável, `display: none` em label -
   se o fix pedido piora o acesso, recuse e explique o custo.
3. **Interface sem código → `accessibility-first`. Decisão em aberto →
   `inclusive-design`.** Não improvise auditoria sobre descrição de tela nem decida
   design por cima do modo gerador.
4. **Zero dados inventados.** Ratios de contraste calculados sobre as cores do input;
   critérios WCAG citados pelo número real; comportamento de tecnologia assistiva
   descrito pelo que a semântica garante, não por suposição sobre "o usuário de leitor
   de tela" - não existe usuário homogêneo, existe o que o software anuncia.
5. **Crítica pedagógica.** Todo achado carrega o quê + por quê (quem fica de fora) +
   critério + o fix pronto. Apontar sem corrigir é auditoria; corrigir sem explicar é
   cargo cult.

Sem emoji. Sem nomes de designers. Sem soft-landing.

## Referências

- [UPSTREAM-SKILL.md](UPSTREAM-SKILL.md)
