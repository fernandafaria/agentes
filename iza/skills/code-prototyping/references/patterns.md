# Padrões de código para protótipos (HTML único)

Blocos reutilizáveis. Adapte livremente - o objetivo é velocidade com aparência sólida.

## Estrutura base + frame de device

```html
<style>
  * { margin:0; box-sizing:border-box; font-family:-apple-system,'SF Pro',Inter,sans-serif; }
  body { background:#e8e8ec; display:flex; justify-content:center; padding:32px; min-height:100vh; }
  .device { width:390px; height:844px; background:#fff; border-radius:48px;
            box-shadow:0 24px 60px rgba(0,0,0,.18); overflow:hidden; position:relative; }
</style>
<div class="device" id="app"></div>
```

## Navegação multi-tela (o coração do protótipo de fluxo)

```html
<style>
  .screen { position:absolute; inset:0; background:#fff; padding:24px;
            transition:transform .28s cubic-bezier(.32,.72,.35,1), opacity .28s; }
  .screen.off-right { transform:translateX(100%); }
  .screen.off-left  { transform:translateX(-30%); opacity:.6; }
</style>
<script>
  const order = ['home','detail','checkout','done'];
  let current = 0;
  function go(i){
    document.querySelectorAll('.screen').forEach((s,idx)=>{
      s.classList.toggle('off-right', idx > i);
      s.classList.toggle('off-left',  idx < i);
    });
    current = i;
  }
  const next = () => go(Math.min(current+1, order.length-1));
  const back = () => go(Math.max(current-1, 0));
</script>
```

## Botão com resposta ao toque

```css
.btn { transition:transform .12s ease, opacity .12s; cursor:pointer; user-select:none; }
.btn:active { transform:scale(.97); opacity:.9; }
```

## Bottom sheet

```css
.sheet { position:absolute; left:0; right:0; bottom:0; background:#fff;
         border-radius:24px 24px 0 0; padding:24px; transform:translateY(105%);
         transition:transform .3s cubic-bezier(.32,.72,.35,1);
         box-shadow:0 -8px 40px rgba(0,0,0,.16); }
.sheet.open { transform:translateY(0); }
.scrim { position:absolute; inset:0; background:rgba(0,0,0,.4); opacity:0;
         pointer-events:none; transition:opacity .3s; }
.scrim.open { opacity:1; pointer-events:auto; }
```

## Skeleton loading

```css
.skel { background:linear-gradient(90deg,#eee 25%,#f5f5f5 50%,#eee 75%);
        background-size:200% 100%; animation:shimmer 1.4s infinite; border-radius:8px; }
@keyframes shimmer { to { background-position:-200% 0; } }
```
Use com `setTimeout` de 600–900ms antes de trocar pelo conteúdo - simula rede e demonstra o estado.

## Toast de confirmação

```css
.toast { position:absolute; bottom:32px; left:50%; transform:translate(-50%, 80px);
         background:#111; color:#fff; padding:12px 20px; border-radius:999px;
         font-size:14px; opacity:0; transition:all .3s cubic-bezier(.32,.72,.35,1); }
.toast.show { transform:translate(-50%, 0); opacity:1; }
```

## Tab bar

```css
.tabbar { position:absolute; bottom:0; left:0; right:0; height:84px; display:flex;
          background:rgba(255,255,255,.92); backdrop-filter:blur(20px);
          border-top:1px solid #eee; padding-bottom:20px; }
.tab { flex:1; display:flex; flex-direction:column; align-items:center; gap:4px;
       padding-top:12px; font-size:10px; color:#999; cursor:pointer; }
.tab.active { color:#111; }
```

## Números que não dançam

```css
.amount { font-variant-numeric: tabular-nums; }
```

## Dicas finais

- Ícones: use emoji ou SVGs inline simples; não carregue icon fonts para protótipo.
- Imagens: gradientes ou `background` sólidos com aspect-ratio correto substituem fotos na v1.
- `prefers-reduced-motion`: em protótipo de entrevista/portfolio, inclua - é sinal de senioridade.
- Teste: abra, percorra o caminho feliz uma vez, conserte o que travou, só então entregue.
