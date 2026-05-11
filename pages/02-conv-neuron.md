---
layout: default
---

# La neurona convolucional

En lugar de conectarse a **cada píxel**, una neurona convolucional observa una **pequeña región**, a través de un **filtro** (también llamado kernel).

<div class="two-col">
<div class="left">

### Ideas clave

* **Filtro / Kernel** — una pequeña matriz de pesos (ej. 3×3)
* **Stride (paso)** — cuántos píxeles se desliza en cada paso
* **Canal** — una "capa" de la imagen (R, G, B)
* **Mapa de características** — la salida después de deslizar el filtro

El filtro se desliza a lo largo de la imagen. En cada posición calcula un **producto punto** entre el kernel y la región local → un número en la salida.

<div class="callout info">
Los <em>mismos</em> pesos del filtro se reutilizan en todas las posiciones.<br/>
A esto se le llama uso <strong>compartido de pesos</strong> — la primera gran ganancia en eficiencia.
</div>

</div>
<div class="right">
  <ConvWidget />
</div>
</div>

<style>
.two-col { display: grid; grid-template-columns: 1fr 1fr; gap: 2rem; align-items: start; margin-top: 1rem; }
.callout.info {
  background: rgba(0,229,255,0.07); border-left: 3px solid var(--accent);
  padding: 0.75rem 1rem; border-radius: 4px; font-size: 0.88rem; margin-top: 1rem;
}
</style>
