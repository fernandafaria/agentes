# Componentes iOS - decisão rápida por contexto

Consulta durante design/protótipo. Para o comportamento oficial completo, HIG: https://developer.apple.com/design/human-interface-guidelines/

## Entrada e seleção

| Necessidade | Componente certo | Não use |
|---|---|---|
| Escolher 1 entre 2–5 opções visíveis | Segmented control | Dropdown (é padrão web) |
| Escolher 1 em lista média | Menu (pull-down) ou tela de seleção com push | Picker de roleta fora de datas/números |
| Ligar/desligar | Toggle (aplica na hora, sem botão salvar) | Checkbox (não existe em iOS) |
| Data/hora | Date picker (compacto inline) | Campo de texto com máscara |
| Quantidade pequena | Stepper | Slider (impreciso p/ valores exatos) |
| Valor contínuo (volume, brilho) | Slider | Stepper |
| Busca | Search bar no topo de lista, dispensável | Ícone de lupa que abre tela vazia |

## Apresentação de conteúdo

- **List (inset grouped)**: o layout default de conteúdo estruturado e settings; seções com headers; chevron indica push.
- **Cards**: para conteúdo heterogêneo navegável; raio generoso (12–16pt), sombra sutil OU borda, nunca ambos pesados.
- **Collection/grid**: mídia visual; respeite gutters de 16pt nas margens.
- **Swipe actions em listas**: até 2 ações por lado; destrutiva em vermelho no swipe completo; sempre com alternativa visível (menu/edit) - swipe é atalho, não único caminho.
- **Pull to refresh**: só em feeds com conteúdo novo real.
- **Context menu (long-press)**: ações sobre um item + preview; substitui o antigo 3D Touch.

## Feedback e estado

- **Progress**: determinado (barra) quando há % real; indeterminado (spinner) <10s; skeleton para carregamento de tela.
- **HUD/checkmark breve**: confirmação de ação rápida (copiado, salvo).
- **Badge**: contagem no ícone de aba - só para itens que exigem atenção do usuário, não marketing.
- **Empty state**: título + 1 frase + CTA; iOS nativo usa `ContentUnavailableView` como referência de sobriedade.

## Botões e ações

- Ação primária: filled, na parte inferior em fluxos (zona do polegar), largura generosa.
- Ações de navigation bar: texto para verbos (Done, Save), símbolo para objetos (share, compose); destrutivas nunca na nav bar sem confirmação.
- Destrutivo: vermelho + confirmação proporcional (action sheet "Delete X?" com Cancel).
- Desabilitado vs oculto: desabilite quando o usuário precisa entender por que não pode; oculte quando a ação é irrelevante no contexto.

## Métricas de referência

- Toque mínimo: 44×44pt
- Margens laterais padrão: 16pt (20pt em telas maiores)
- Corner radius: contínuo (squircle); cards 12–16pt, sheets 38pt no topo? - use ~16pt e valide visualmente contra apps do sistema
- Nav bar: 44pt + status bar; tab bar: 49pt + home indicator
- Espaçamento vertical de lista: 44pt+ por linha padrão

## Tipografia (Dynamic Type, tamanhos default)

| Estilo | pt | Uso |
|---|---|---|
| Large Title | 34 | Título de tela raiz |
| Title 1–3 | 28/22/20 | Seções principais |
| Headline | 17 semibold | Destaque em linha de lista |
| Body | 17 | Texto padrão |
| Subheadline | 15 | Secundário |
| Footnote | 13 | Metadados |
| Caption 1–2 | 12/11 | Rótulos mínimos |

## Recursos

- HIG oficial: https://developer.apple.com/design/human-interface-guidelines/
- SF Symbols (app + catálogo): https://developer.apple.com/sf-symbols/
- Figma: comunidade "Apple Design Resources" oficial (iOS/iPadOS UI kit) - use como base de protótipo nativo.
- Para treinar o olho: passe 10 min num app do sistema (Notas, Mapas) identificando cada componente desta lista e por que a Apple o escolheu ali.
