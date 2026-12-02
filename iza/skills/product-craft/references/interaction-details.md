# Detalhes de interação - valores concretos para implementação

Consulte durante a implementação (HTML/CSS/JS/React). Valores testados pela indústria; desvie quando houver razão, não por descuido.

## Motion - tabela de referência

| Interação | Duração | Easing |
|---|---|---|
| Hover, toggle, checkbox | 150ms | ease-out |
| Tooltip, dropdown | 150–200ms | ease-out |
| Modal/sheet abrindo | 250–300ms | ease-out ou spring suave |
| Modal/sheet fechando | 200ms | ease-in |
| Transição de tela/rota | 250–350ms | ease-in-out |
| Elemento seguindo gesto | 0ms (1:1 com o dedo) | - |
| Soltar após gesto | spring (stiffness ~300, damping ~30) | - |
| Toast/notificação | 250ms entrada, 200ms saída | ease-out / ease-in |

Princípios:
- Anime `transform` e `opacity`, nunca `width/height/top/left` (jank). `will-change` com moderação.
- Entrada e saída assimétricas: entrar chama atenção (mais lento), sair não deve atrapalhar (mais rápido).
- Elementos relacionados animam juntos com stagger de 20–40ms, não simultâneos nem em fila lenta.
- `prefers-reduced-motion`: respeite sempre - troque movimento por fade.
- CSS spring aproximado: `transition-timing-function: cubic-bezier(0.175, 0.885, 0.32, 1.1)` para overshoot leve.

## Feedback ao input

- Pressed state: scale(0.97) ou mudança de cor em <50ms no pointerdown, não no click.
- Botão que dispara ação assíncrona: desabilita + spinner interno mantendo largura (nunca troca o texto por spinner menor - o botão "encolhe").
- Ripple/highlight só se o design system pedir; o essencial é a resposta imediata, não o efeito.
- Ações destrutivas: confirmação proporcional ao dano (undo > modal de confirmação, padrão Gmail).

## Estados

- Focus: `outline: 2px solid <cor de ação>; outline-offset: 2px` como base; nunca `outline: none` sem substituto.
- Skeleton: mesma geometria do conteúdo real (altura de linha, raio de borda), shimmer sutil 1.5s, aparece só se o load passar de ~200ms (evita flash).
- Empty state: ilustração opcional, uma frase do que este espaço faz + CTA da primeira ação. Nunca só "Nenhum item encontrado".
- Erro de campo: mensagem abaixo do campo, campo com borda semântica, foco move para o primeiro erro, mensagem diz como corrigir.
- Optimistic UI: aplique a mudança localmente na hora; em caso de falha, reverta com toast explicando + ação de retry.

## Performance percebida

- Orçamento: resposta visual <100ms; operação <1s sem indicador; >1s com indicador; >10s com progresso real e estimativa.
- Nunca dois spinners encadeados (página carrega → spinner some → outro spinner de dados). Um esqueleto cobre tudo.
- Layout shift zero: `aspect-ratio` ou dimensões explícitas em imagens/embeds; fontes com `font-display: swap` + fallback metricamente próximo.
- Transição de navegação mascara latência: comece a animação de saída enquanto os dados chegam.

## Tipografia e pixel

- `font-variant-numeric: tabular-nums` em qualquer número que atualiza (timer, preço, contador).
- Alinhamento óptico: ícones triangulares/assimétricos deslocados 1–2px; texto ao lado de ícone alinhado pela altura-x, não pela caixa.
- Escala de espaçamento única (4 ou 8px); qualquer valor fora da escala precisa de justificativa.
- Truncamento: `text-overflow: ellipsis` + `title`/tooltip com o texto completo; em duas linhas, `-webkit-line-clamp: 2`.
- Ícones da mesma família, mesmo peso de traço, mesmo grid (20 ou 24px). Misturar famílias de ícones é assinatura de amadorismo.

## Toque e teclado

- Área de toque ≥44×44px: expanda com padding ou pseudo-elemento, mantendo o visual compacto.
- Teclado mínimo: Tab/Shift+Tab percorrem tudo em ordem lógica; Enter = ação primária; Esc = fechar/cancelar; setas em listas e menus.
- Atalhos para ações frequentes (padrão Linear): uma letra, sem modificador, quando o contexto permite (ex.: "c" para criar). Documente-os num painel `?`.
- Gesto cancelável: arrastar além do limiar confirma, voltar cancela - e o elemento segue o dedo o tempo todo.
- Scroll: momentum nativo preservado (nunca sequestre o scroll), `overscroll-behavior` para conter modais.

## Som e háptica (mobile)

- Háptica leve em confirmações importantes e limites de gesto; nunca em cada toque.
- Som só com valor informacional real e sempre desligável. Na dúvida, silêncio.
