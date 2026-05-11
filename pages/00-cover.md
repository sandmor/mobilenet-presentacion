---
layout: center
class: text-center
---

<div class="cover-wrap">
  <div class="tag">Deep Learning · Clase Visual</div>
  <h1 class="title">MobileNet<span class="v">V1</span></h1>
  <p class="sub">Análisis desde un solo perceptrón a una red neuronal convolucional eficiente</p>
  <div class="chips">
    <span>Convoluciones</span><span>Mapas de características</span><span>Convoluciones Depthwise</span><span>Softmax</span>
  </div>
</div>

<style>
.cover-wrap {
  display: flex; flex-direction: column; align-items: center; gap: 1.4rem;
}
.tag {
  font-size: 0.75rem; letter-spacing: 0.2em; text-transform: uppercase;
  color: var(--accent); border: 1px solid var(--accent); border-radius: 999px;
  padding: 0.25rem 1rem;
}
.title {
  font-size: 5rem; font-weight: 800; line-height: 1;
  background: linear-gradient(135deg, #fff 30%, var(--accent));
  -webkit-background-clip: text; -webkit-text-fill-color: transparent;
  margin: 0;
}
.v { color: var(--accent); -webkit-text-fill-color: var(--accent); }
.sub { font-size: 1.2rem; color: var(--text-muted); max-width: 520px; margin: 0; }
.chips {
  display: flex; gap: 0.75rem; flex-wrap: wrap; justify-content: center;
}
.chips span {
  background: rgba(0,229,255,0.08); border: 1px solid rgba(0,229,255,0.25);
  border-radius: 6px; padding: 0.3rem 0.75rem; font-size: 0.8rem;
  color: var(--accent);
}
</style>
