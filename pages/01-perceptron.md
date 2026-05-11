---
layout: default
---

# El Perceptron — El punto de partida

<div class="two-col">
<div class="left">

Un **perceptrón** analiza la **entrada completa** de una sola vez.

* Toma **n** números como entrada
* Multiplica cada uno por un **peso**
* Suma un **sesgo**
* Pasa por una **activación**

$$z = \sum_i w_i x_i + b \qquad \hat{y} = \sigma(z)$$

Bueno para datos estructurados y terrible para imágenes. ¿Por qué?

</div>
<div class="right">
  <PerceptronDiagram />
</div>
</div>

<style>
.two-col { display: grid; grid-template-columns: 1fr 1fr; gap: 2rem; align-items: start; margin-top: 1rem; }
.callout.warn {
  background: rgba(255,107,107,0.1); border-left: 3px solid var(--accent2);
  padding: 0.75rem 1rem; border-radius: 4px; font-size: 0.9rem; margin-top: 1rem;
}
</style>
