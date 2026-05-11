---
layout: default
---

# Convolución 1×1 — Pointwise

Una **convolución 1×1** parece trivial, pero es una de las ideas más poderosas en el aprendizaje profundo.

<div class="two-col">
<div class="left">

**No** observa a los vecinos espaciales — observa **todos los canales en un solo píxel**.

### Qué hace

- Entrada: `[H, W, C_in]`
- Filtro: `[1, 1, C_in]` — un número por canal de entrada
- Salida: `[H, W, 1]` por filtro

Usar `C_out` filtros → salida `[H, W, C_out]`

### Por qué se usa en MobileNetV1

Después de cada convolución **depthwise**, una convolución 1×1 **pointwise** **mezcla los canales** — aprendiendo las relaciones entre canales sin el costo espacial.

<div class="callout accent">
Introducida a gran escala por el artículo de <strong>Inception (GoogLeNet)</strong> como un "cuello de botella"
</div>

</div>
<div class="right">
  <PointwiseViz />
</div>
</div>

<style>
.two-col { display: grid; grid-template-columns: 1fr 1fr; gap: 2rem; align-items: start; margin-top: 1rem; }
.callout.accent {
  background: rgba(167,139,250,0.08); border-left: 3px solid #a78bfa;
  padding: 0.75rem 1rem; border-radius: 4px; font-size: 0.85rem; margin-top: 1rem;
}
</style>
