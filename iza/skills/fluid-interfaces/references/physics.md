# Física de interação - implementações em JS puro

Blocos para protótipos HTML. Todos operam em `transform` via `requestAnimationFrame`.

## Spring (o coração de tudo)

```js
// Spring físico: anima de posição+velocidade atuais até target.
// stiffness ~200-400 (rigidez), damping ~22-34 (amortecimento).
// damping baixo = overshoot visível; alto = assenta direto.
function spring(el, { from, velocity = 0, to, stiffness = 300, damping = 28, onUpdate, onDone }) {
  let x = from, v = velocity, last = performance.now(), raf;
  function tick(now) {
    const dt = Math.min((now - last) / 1000, 1 / 30); last = now;
    const Fspring = -stiffness * (x - to);
    const Fdamp = -damping * v;
    v += (Fspring + Fdamp) * dt;
    x += v * dt;
    if (Math.abs(v) < 0.1 && Math.abs(x - to) < 0.1) { x = to; onUpdate(x); onDone?.(); return; }
    onUpdate(x); raf = requestAnimationFrame(tick);
  }
  raf = requestAnimationFrame(tick);
  return () => cancelAnimationFrame(raf); // retorna cancel p/ interrupção
}
```

Uso: `spring({ from: currentY, velocity: gestureVelocity, to: 0, onUpdate: y => sheet.style.transform = \`translateY(${y}px)\` })`.

## Projeção de momentum (decidir destino do flick)

```js
// Onde o movimento pararia com desaceleração natural?
// decelerationRate: 0.998 (normal, iOS UIScrollView) ou 0.99 (rápido)
function project(velocity, decelerationRate = 0.998) {
  return velocity * decelerationRate / (1 - decelerationRate) / 1000;
}
// Decisão: destino = posição_atual + project(velocidade)
// Ex.: sheet em y=300 solto com v=-800px/s → projeção ≈ y - 800*0.499 → fecha? abre?
// Compare a posição PROJETADA (não a atual) com o ponto médio entre estados.
```

## Rubber banding (resistência nas bordas)

```js
// offset além do limite → deslocamento amortecido (fórmula estilo iOS)
function rubberBand(offset, dimension, coeff = 0.55) {
  return (1 - 1 / ((offset * coeff / dimension) + 1)) * dimension;
}
// Uso no drag: se y < min, aplique min - rubberBand(min - y, alturaDoElemento)
```

## Gesto arrastável completo (bottom sheet cancelável)

```js
function draggableSheet(sheet, { openY = 0, closedY = 560, onClose }) {
  let startY, currentY = openY, v = 0, lastY, lastT, cancelAnim;
  const set = y => sheet.style.transform = `translateY(${y}px)`;

  sheet.addEventListener('pointerdown', e => {
    cancelAnim?.();                       // princípio 3: interrompe animação em curso
    startY = e.clientY - currentY; lastY = e.clientY; lastT = performance.now();
    sheet.setPointerCapture(e.pointerId);
  });
  sheet.addEventListener('pointermove', e => {
    if (startY === undefined) return;
    const now = performance.now();
    v = (e.clientY - lastY) / ((now - lastT) / 1000); lastY = e.clientY; lastT = now;
    let y = e.clientY - startY;           // princípio 2: 1:1, sem easing
    if (y < openY) y = openY - rubberBand(openY - y, 300);  // princípio 6
    currentY = y; set(y);
  });
  sheet.addEventListener('pointerup', () => {
    const projected = currentY + project(v);               // princípio 5
    const target = projected > (openY + closedY) / 2 ? closedY : openY;
    cancelAnim = spring(sheet, { from: currentY, velocity: v, to: target,
      onUpdate: y => { currentY = y; set(y); },
      onDone: () => { if (target === closedY) onClose?.(); } });
    startY = undefined;
  });
}
```

## Swipe com confirmação/cancelamento (dismiss de card)

Mesma estrutura: tracking 1:1 no eixo X, na soltura compare projeção com limiar (~40% da largura). Confirma → spring para fora da tela + fade; cancela → spring de volta a 0 com a velocidade atual (nunca "teleporte" de volta).

## Camadas sutis (princípio 8)

```js
// Fundo recua conforme o sheet sobe (progress 0..1)
const progress = 1 - (currentY - openY) / (closedY - openY);
backdrop.style.transform = `scale(${1 - 0.04 * progress})`;
backdrop.style.filter = `blur(${2 * progress}px)`;  // use com moderação; blur é caro
```

## Valores de partida

| Contexto | stiffness | damping | Sensação |
|---|---|---|---|
| Sheet/modal | 300 | 30 | firme, overshoot mínimo |
| Card/lista (dismiss) | 260 | 24 | vivo, overshoot leve |
| Toggle/pequeno | 400 | 28 | rápido, snappy |
| Elemento pesado (tela inteira) | 200 | 26 | com peso |
