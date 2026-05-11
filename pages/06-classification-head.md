---
layout: default
---

# Cabezal de clasificación — Capa FC + Softmax

Después de todas las convoluciones, MobileNetV1 usa **Global Average Pooling** (Agrupación Promedio Global), luego una **capa completamente conectada (FC)** —un perceptrón clásico— y finalmente **Softmax**.

<div class="two-col">
<div class="left">

### Global Average Pooling (GAP)

Promedia cada mapa de características → un número por canal.

`[7 × 7 × 1024]` → `[1024]`

### Capa FC

Un perceptrón: cada una de las 1000 neuronas de salida está conectada a las 1024 salidas de GAP.

`[1024]` → `[1000]` (una puntuación por clase de ImageNet)

### Softmax

Convierte las puntuaciones brutas (**logits**) en probabilidades que suman 1.

$$P(y=k) = \frac{e^{z_k}}{\sum_j e^{z_j}}$$

</div>
<div class="right">
  <SoftmaxWidget />
</div>
</div>

<style>
.two-col { display: grid; grid-template-columns: 1fr 1fr; gap: 2rem; align-items: start; margin-top: 1rem; }
</style>
