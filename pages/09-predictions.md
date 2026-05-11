---
layout: default
---

# Resultados — Predicciones del Modelo

<div class="subtitle">Ejemplos de clasificación con nuestro modelo MobileNetV1 entrenado sobre 5 clases de flores en 11 epocas</div>

<div class="cards">
  <div class="card">
    <div class="img-wrapper">
      <img :src="'/dandelion.jpg'" alt="Dandelion" />
    </div>
    <div class="card-body">
      <span class="label">Diente de león</span>
      <div class="score-row">
        <div class="bar-track">
          <div class="bar-fill bar-high" style="width: 100.00%"></div>
        </div>
        <span class="score high">100.00 %</span>
      </div>
      <span class="verdict correct">Correcto</span>
    </div>
  </div>

  <div class="card">
    <div class="img-wrapper">
      <img :src="'/rose.jpg'" alt="Roses" />
    </div>
    <div class="card-body">
      <span class="label">Rosas</span>
      <div class="score-row">
        <div class="bar-track">
          <div class="bar-fill bar-mid" style="width: 99.89%"></div>
        </div>
        <span class="score mid">99.89 %</span>
      </div>
      <span class="verdict correct">Correcto</span>
    </div>
  </div>

  <div class="card">
    <div class="img-wrapper">
      <img :src="'/tulip.jpg'" alt="Tulips" />
    </div>
    <div class="card-body">
      <span class="label">Tulipan</span>
      <div class="score-row">
        <div class="bar-track">
          <div class="bar-fill bar-high" style="width: 69.18%"></div>
        </div>
        <span class="score high">69.18 %</span>
      </div>
      <span class="verdict correct">Correcto</span>
    </div>
  </div>
</div>

<style>
.subtitle {
  font-size: 0.85rem;
  color: var(--text-muted);
  margin-bottom: 1.2rem;
}

.cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.5rem;
  margin-top: 0.5rem;
}

.card {
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: 14px;
  overflow: hidden;
  transition: transform 0.35s ease, box-shadow 0.35s ease;
  box-shadow: 0 2px 16px rgba(0, 0, 0, 0.25);
}
.card:hover {
  transform: translateY(-4px) scale(1.02);
  box-shadow:
    0 8px 30px rgba(0, 229, 255, 0.12),
    0 2px 8px rgba(0, 0, 0, 0.3);
  border-color: rgba(0, 229, 255, 0.25);
}

.img-wrapper {
  width: 100%;
  aspect-ratio: 1;
  overflow: hidden;
  background: #060b18;
}
.img-wrapper img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center 70%;
  display: block;
  transition: transform 0.4s ease;
}
.card:hover .img-wrapper img {
  transform: scale(1.05);
}

.card-body {
  padding: 0.8rem 1rem 1rem;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.label {
  font-size: 1.1rem;
  font-weight: 700;
  color: #fff;
  letter-spacing: 0.02em;
}

.score-row {
  display: flex;
  align-items: center;
  gap: 0.6rem;
}

.bar-track {
  flex: 1;
  height: 6px;
  background: rgba(255, 255, 255, 0.08);
  border-radius: 999px;
  overflow: hidden;
}

.bar-fill {
  height: 100%;
  border-radius: 999px;
  transition: width 1.2s cubic-bezier(0.22, 1, 0.36, 1);
}
.bar-high {
  background: linear-gradient(90deg, #00e5ff, #00c853);
}
.bar-mid {
  background: linear-gradient(90deg, #ffd166, #ff9800);
}

.score {
  font-size: 0.85rem;
  font-weight: 700;
  font-variant-numeric: tabular-nums;
  min-width: 3.8rem;
  text-align: right;
}
.score.high {
  color: #00e5ff;
}
.score.mid {
  color: #ffd166;
}

.verdict {
  font-size: 0.7rem;
  font-weight: 600;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}
.verdict.correct {
  color: #00c853;
}
</style>
