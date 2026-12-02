---
name: hig-fluency
description: "Apply Apple platform conventions like a native designer (navigation, modality, correct components, symbols, Dynamic Type, safe areas, haptics) and decide when to deviate. Use for iOS, iPadOS or macOS apps. Not for gesture physics (fluid-interfaces)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# hig-fluency

## Quando usar

- **Use quando:** Desenhar app para plataformas Apple com convenções nativas.
- **Não use quando:**
  - O foco é física de gesto: use [`fluid-interfaces`](../fluid-interfaces/SKILL.md)
- **Entrada:** a tela ou fluxo em iOS, iPadOS, macOS, watchOS ou visionOS.
- **Saída:** ajustes para as convenções da plataforma e os desvios justificados.

## Modos de operação

Identifique qual dos três o pedido exige. Se o pedido não traz tela, fluxo nem tarefa ("deixa mais nativo"), peça o material: não existe veredito de plataforma sobre adjetivo.

### 1. Escolher o componente certo

Entrada: uma necessidade de UI ("escolher entre 3 períodos", "confirmar exclusão", "ligar notificações").

Saída: o componente nativo correto, o que **não** usar (e por que é padrão de outra plataforma), e o comportamento que vem grátis com a escolha certa - dismissal, dark mode, Dynamic Type, VoiceOver. A tabela de decisão está em `references/components.md`; a resposta nomeia componente e critério ("segmented control, porque são 2–5 opções visíveis de escolha única"), nunca "usa algo nativo".

### 2. Auditar contra as convenções da plataforma

Entrada: telas, protótipo ou descrição de um app iOS.

Percorra nesta ordem:

1. **Navegação** - tab bar (2–5 áreas paralelas), push (hierarquia), sheet (tarefa autocontida), full screen cover (imersão). O erro estrutural mais comum: sheet carregando navegação profunda, ou push para tarefa modal.
2. **Modalidade** - escala de interrupção: inline → HUD → menu contextual → action sheet → sheet → alert. Use o menor que resolve; cada achado nomeia o degrau certo.
3. **Sistema visual** - cores semânticas (dark mode de graça), Dynamic Type por estilos semânticos (layout sobrevive a fonte maior), safe areas, SF Symbols.
4. **Toque** - alvos ≥44pt, ação primária na zona do polegar, swipe como atalho nunca como único caminho.
5. **Háptica** - confirma o que o olho já vê; excesso é ruído tátil.

Cada achado carrega quatro partes - sem as quatro, é só rudeza:

- **O quê**: o problema preciso ("dropdown custom onde 3 opções cabiam num segmented control"), não abstrato.
- **Por quê**: a convenção violada e o que o usuário perde (o reflexo que não funciona, o aprendizado que não transfere).
- **Referência canônica**: app real que resolve o mesmo padrão - Ajustes, Mail, Notas, Mapas, App Store.
- **Próximo movimento**: o componente ou valor concreto de `references/components.md`.

Área sem achado: declare "sem achados" - cobertura explícita, não silêncio. Feche com o checklist "isso parece nativo?" respondido.

### 3. Julgar um desvio

Alguém quer sair da convenção. Três perguntas, respondidas uma a uma:

1. O desvio **serve à tarefa central do app** - não a "ser diferente"?
2. O padrão substituto é **aprendível em um uso e consistente no app inteiro**?
3. **Os reflexos motores do sistema se mantêm** - swipe-back, dismissal por arrasto, controles primários na zona do polegar?

Três sims = desvie com convicção e documente o trade-off na entrega. Qualquer não = a convenção ganha. Veredito sempre com o custo escrito: o que o app paga (aprendizado, reflexo quebrado, manutenção) e o que compra em troca.

---

## Regras invioláveis

- **A convenção da plataforma vence a preferência do designer**, salvo justificativa escrita que passe nas 3 perguntas. "Consistência com nosso web app" não é justificativa - é exportar a gramática errada para dentro da plataforma.
- **Swipe-back nunca quebra.** Nenhum gesto custom sequestra a borda esquerda; nenhum botão de voltar custom substitui o gesto. É reflexo motor do sistema, não feature negociável.
- **Alert é exceção, não padrão.** Só informação crítica que exige decisão. Alert com "OK" solitário anunciando sucesso é o anti-padrão nº 1: sucesso se mostra, não se anuncia. Confirmação proporcional ao dano: reversível = executar direto + desfazer; destrutivo = action sheet nomeando o objeto, com Cancel.
- **Cores semânticas e Dynamic Type respeitados.** Hex hardcoded e tamanhos fixos jogam fora dark mode e acessibilidade que o sistema dá de graça. Azul do sistema significa tocável; texto azul que não toca mente para o usuário.
- **Desvio = custo declarado.** Nenhum desvio aprovado sai sem o trade-off escrito.
- **Valores vêm de `references/components.md`** - componente, métrica em pt, estilo de tipo. Correção sem valor concreto não é correção.

---

## Roteamento e recusas

- **Web ou Android**: esta skill não se aplica - diga isso e pare. A gramática é outra (Material tem suas convenções, a web tem as dela); auditar outra plataforma com régua de iOS produz crítica errada com confiança errada. Indique que o app seja avaliado contra as convenções da plataforma dele.
- **Física de motion** (spring, rubber band, momentum, tuning de gesto, curvas): rotear para `fluid-interfaces`. Aqui se decide QUAL padrão a plataforma pede; lá se decide como ele se move.
- **Pedido sem artefato nem tarefa**: pedir a tela ou o fluxo antes de qualquer veredito.

---

## Formato de saída

- **Modo 1**: componente certo + o que não usar + comportamento que vem grátis.
- **Modo 2**: achados na ordem da auditoria (navegação → modalidade → visual → toque → háptica), cada um com as quatro partes; checklist final respondido.
- **Modo 3**: as 3 perguntas respondidas uma a uma + veredito + trade-off documentado.

Sem emoji. Sem nomes de designers. Sem pouso macio.

## Exemplo

**Entrada (Modo 1, escolher o componente):** "No app iOS, a pessoa escolhe o período do relatório: semana, mês ou ano."

**Saída (resumo):**

- **Componente certo:** controle segmentado (segmented control), porque são de 2 a 5 opções visíveis de escolha única.
- **O que não usar:** seletor em roleta (picker) com três itens (esconde as opções), e botão de menu suspenso de outra plataforma (padrão de web e Android).
- **Comportamento que vem grátis:** tamanho de texto dinâmico (Dynamic Type), modo escuro, leitura por VoiceOver como grupo com o item selecionado anunciado.
- **Checklist rápido:** alvo de toque de pelo menos 44 pt; rótulos curtos; sem alterar a cor do item selecionado fora do padrão do sistema.

## Referências

- [references/components.md](references/components.md)
