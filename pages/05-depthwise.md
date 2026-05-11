---
layout: default
---

# Convolución Depthwise Separable — El truco de MobileNet

Las convoluciones estándar son costosas. La idea clave de MobileNetV1: **dividir** la convolución en dos pasos más económicos.

<div class="two-col">
<div class="left">

### Convolución estándar 3×3

Un filtro maneja **todos los canales + lo espacial** a la vez.

- Parámetros por filtro: `3 × 3 × C_in`
- `C_out` filtros → `9 × C_in × C_out` parámetros

### Depthwise Separable = Depthwise + Pointwise

**Paso 1 — Depthwise:** un filtro 3×3 _por canal de entrada_ (solo espacial)

**Paso 2 — Pointwise:** convolución 1×1 para mezclar canales

- Parámetros: `9 × C_in + C_in × C_out`
- **Reducción:** ≈ ¡**8–9 veces menos** multiplicaciones!

</div>
<div class="right">
  <DepthwiseViz />
</div>
</div>

<style>
.two-col { display: grid; grid-template-columns: 1fr 1fr; gap: 2rem; align-items: start; margin-top: 1rem; }
</style>
