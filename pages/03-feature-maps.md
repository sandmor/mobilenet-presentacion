---
layout: default
---

# Mapas de características

Cada filtro produce un **mapa de características** — una cuadrícula 2D de activaciones que muestra _dónde_ el filtro se "activó" fuertemente.

<div class="two-col">
<div class="left">

- Apila muchos filtros → pila de mapas de características = **tensor** `[H, W, C]`
- Cada filtro aprende a detectar un **patrón diferente**: bordes, curvas, texturas…
- Las capas más profundas detectan características más abstractas

<div class="callout info">
Primera capa real de MobileNetV1: <strong>32 filtros</strong> → 32 mapas de características a partir de una imagen RGB.
</div>

### RGB → Múltiples canales

| Entrada            | Forma              |
| ------------------ | ------------------ |
| Imagen RGB         | 224 × 224 × **3**  |
| Después de Conv1   | 112 × 112 × **32** |
| Después de Conv2_dw| 112 × 112 × **32** |

</div>
<div class="right">
  <FeatureMapViz />
</div>
</div>

<style>
.two-col { display: grid; grid-template-columns: 1fr 1fr; gap: 2rem; align-items: start; margin-top: 1rem; }
.callout.info {
  background: rgba(0,229,255,0.07); border-left: 3px solid var(--accent);
  padding: 0.75rem 1rem; border-radius: 4px; font-size: 0.88rem; margin-top: 1rem;
}
table { border-collapse: collapse; margin-top: 0.6rem; font-size: 0.85rem; }
th, td { padding: 0.3rem 0.7rem; border: 1px solid rgba(255,255,255,0.08); }
th { background: rgba(255,255,255,0.04); color: #94a3b8; }
td strong { color: #00e5ff; }
</style>
