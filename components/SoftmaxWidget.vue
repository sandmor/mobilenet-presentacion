<template>
  <div class="sm-root">
    <div class="section-label">Editar logits (Puntajes FC Crudos)</div>
    <div class="logit-rows">
      <div v-for="(cls, i) in classes" :key="i" class="logit-row">
        <span class="cls-name">{{ cls }}</span>
        <input type="range" min="-3" max="5" step="0.1" v-model.number="logits[i]"/>
        <span class="logit-val">{{ logits[i].toFixed(1) }}</span>
        <div class="prob-bar-wrap">
          <div class="prob-bar" :style="{ width: (probs[i]*100)+'%', background: barColor(i) }" />
          <span class="prob-label">{{ (probs[i]*100).toFixed(1) }}%</span>
        </div>
      </div>
    </div>

    <div class="formula">
      <div class="section-label">Fórmula de Softmax aplicada</div>
      <div class="formula-row" v-for="(cls, i) in classes" :key="'f'+i">
        <span>P({{ cls }}) = e<sup>{{ logits[i].toFixed(1) }}</sup> / Σ =
          {{ expVals[i].toFixed(2) }} / {{ sumExp.toFixed(2) }} =
          <strong :style="{ color: barColor(i) }">{{ (probs[i]*100).toFixed(2) }}%</strong>
        </span>
      </div>
    </div>

    <div class="pred">
      Predicción: <strong>{{ classes[argmax] }}</strong>
      <span class="conf">{{ (probs[argmax]*100).toFixed(1) }}% de confianza</span>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const classes = ['Cat', 'Dog', 'Bird', 'Fish', 'Car']
const logits = ref([2.1, 1.5, -0.5, 0.3, -1.2])

const expVals = computed(() => logits.value.map(z => Math.exp(z)))
const sumExp = computed(() => expVals.value.reduce((a, b) => a + b, 0))
const probs = computed(() => expVals.value.map(e => e / sumExp.value))
const argmax = computed(() => probs.value.indexOf(Math.max(...probs.value)))

const colors = ['#00e5ff', '#ffd166', '#a78bfa', '#ff6b6b', '#34d399']
const barColor = (i) => colors[i % colors.length]
</script>

<style scoped>
.sm-root { display: flex; flex-direction: column; gap: 0.9rem; font-size: 0.78rem; color: #94a3b8; }
.section-label { font-size: 0.7rem; text-transform: uppercase; letter-spacing: 0.1em; color: #64748b; }
.logit-rows { display: flex; flex-direction: column; gap: 0.45rem; }
.logit-row { display: flex; align-items: center; gap: 0.5rem; }
.cls-name { width: 36px; font-size: 0.75rem; }
.logit-row input[type=range] { width: 80px; accent-color: #00e5ff; }
.logit-val { width: 32px; font-family: monospace; font-size: 0.75rem; color: #ffd166; }
.prob-bar-wrap {
  flex: 1; display: flex; align-items: center; gap: 0.4rem;
  background: rgba(255,255,255,0.04); border-radius: 4px; overflow: visible;
  height: 14px; position: relative;
}
.prob-bar { height: 14px; border-radius: 4px; transition: width 0.3s ease; min-width: 2px; }
.prob-label { font-family: monospace; font-size: 0.7rem; color: #e2e8f0; white-space: nowrap; }

.formula {
  background: rgba(255,255,255,0.03); border-radius: 8px; padding: 0.75rem;
  display: flex; flex-direction: column; gap: 0.3rem;
}
.formula-row { font-family: monospace; font-size: 0.72rem; color: #64748b; }
.formula-row strong { font-size: 0.78rem; }

.pred {
  background: rgba(0,229,255,0.08); border: 1px solid rgba(0,229,255,0.2);
  border-radius: 8px; padding: 0.7rem 1rem; font-size: 0.85rem;
  display: flex; align-items: center; gap: 0.7rem;
}
.pred strong { color: #00e5ff; font-size: 1rem; }
.conf { color: #64748b; font-size: 0.75rem; }
</style>