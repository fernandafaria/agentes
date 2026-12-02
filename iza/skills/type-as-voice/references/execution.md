# Execução - tokens, CSS e checklist

## Tokens de partida (produto digital, base 16px)

```css
:root {
  --font-ui: 'Inter', system-ui, sans-serif;

  /* escala com papéis nomeados */
  --text-caption: 12px;   /* metadados, timestamps */
  --text-label:   14px;   /* labels, secundário, tabelas densas */
  --text-body:    16px;   /* padrão de leitura */
  --text-subtitle:20px;   /* título de seção/card */
  --text-title:   24px;   /* título de tela */
  --text-display: 32px;   /* números-herói, hero */
  --text-hero:    48px;   /* landing */

  /* line-heights pareados */
  --lh-caption: 1.4; --lh-body: 1.5; --lh-subtitle: 1.3;
  --lh-title: 1.2;  --lh-display: 1.1;

  /* cores de texto (sobre claro) */
  --text-primary:   rgba(0,0,0,.88);
  --text-secondary: rgba(0,0,0,.60);
  --text-disabled:  rgba(0,0,0,.38);
}
```

Sobre escuro, inverta com pesos ajustados: texto claro sobre escuro "engorda" - desça meio peso (semibold→medium) ou use rgba(255,255,255,.87/.60/.38).

## Snippets essenciais

```css
/* números que não dançam (dados, tabelas, timers, preços) */
.numeric { font-variant-numeric: tabular-nums; }

/* display apertado */
.display { font-size: var(--text-display); line-height: 1.1;
           letter-spacing: -0.02em; font-weight: 650; }

/* label em caps */
.overline { font-size: 12px; letter-spacing: 0.06em;
            text-transform: uppercase; font-weight: 600; }

/* largura de leitura */
.prose { max-width: 65ch; }

/* truncamento honesto */
.truncate { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.clamp-2 { display: -webkit-box; -webkit-line-clamp: 2;
           -webkit-box-orient: vertical; overflow: hidden; }

/* renderização */
html { -webkit-font-smoothing: antialiased; text-rendering: optimizeLegibility; }

/* fonte carregando sem layout shift */
@font-face { font-family: 'Inter'; src: url(...) format('woff2');
             font-display: swap; }
/* + fallback metricamente próximo via size-adjust se o shift incomodar */
```

## Tipografia responsiva

- Corpo NUNCA abaixo de 16px em mobile (também evita zoom automático do iOS em inputs).
- Escale o display, não o corpo: hero 48→32px entre desktop e mobile; body fica.
- `clamp()` para display fluido: `font-size: clamp(32px, 5vw, 48px)`.
- Dynamic Type/zoom: teste a 200%; use `rem` para tamanhos de texto se o produto é web.

## Hierarquia - receita de emergência

Quando a tela está confusa, aplique nesta ordem até resolver:
1. Reduza para 3 tamanhos visíveis na tela.
2. Título: suba 1 peso e escureça; secundário: desça para --text-secondary.
3. Aproxime cada label do que ele descreve (proximidade > divisores).
4. Delete um nível de hierarquia - geralmente há um a mais.

## Checklist final

1. ≤7 tamanhos no produto inteiro, cada um com papel nomeado?
2. Níveis adjacentes diferem em ≥2 propriedades?
3. Line-height: corpo ≥1.5, títulos ≤1.2?
4. Tracking: negativo no display, positivo em caps pequenos?
5. `tabular-nums` em todo número que muda ou se compara?
6. Linhas de texto ≤75ch?
7. Contraste AA (4.5:1) em TODO texto informativo, inclusive secundário?
8. Sobrevive a texto real (nomes longos, pt-BR +30%) e zoom 2×?
9. Teste final: sem cor e sem imagem, a hierarquia fica de pé?
