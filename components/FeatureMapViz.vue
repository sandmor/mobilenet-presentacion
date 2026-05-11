<template>
  <div class="fm-root">
    <div class="section-label">Elige un tipo de filtro:</div>
    <div class="filter-tabs">
      <button
        v-for="f in filters" :key="f.name"
        :class="{ active: activeFilter === f.name }"
        @click="activeFilter = f.name"
      >{{ f.name }}</button>
    </div>

    <div class="row">
      <!-- Input image -->
      <div class="col">
        <div class="section-label">Entrada (8×8 grayscale)</div>
        <div class="pixel-grid" :style="gridStyle(8)">
          <div v-for="(v, i) in IMAGE" :key="i" class="pixel" :style="{ background: `rgb(${v},${v},${v})` }"></div>
        </div>
      </div>
      <!-- Filter kernel -->
      <div class="col">
        <div class="section-label">Filtro (3×3)</div>
        <div class="kernel-grid">
          <div v-for="(v,i) in currentFilter.kernel" :key="i" class="kc"
            :style="{ background: kColor(v), color: Math.abs(v) > 0.3 ? '#fff' : '#555' }">
            {{ v.toFixed(1) }}
          </div>
        </div>
        <div class="kernel-desc">{{ currentFilter.desc }}</div>
      </div>
      <!-- Feature map -->
      <div class="col">
        <div class="section-label">Feature Map</div>
        <Transition name="grid-fade" mode="out-in">
          <div class="pixel-grid" :style="gridStyle(6)" :key="activeFilter">
            <div v-for="(v, i) in outputValues" :key="i" class="pixel fm-pixel" :style="{ background: grayColor(v) }"></div>
          </div>
        </Transition>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

// 8×8 sample image (grayscale 0-255)
const IMAGE = [
  200,200,200,200, 50, 50, 50, 50,
  200,200,200,200, 50, 50, 50, 50,
  200,200,200,200, 50, 50, 50, 50,
  200,200,200,200, 50, 50, 50, 50,
  180,180,  5,  5,180,180,  5,  5,
  180,180,  5,  5,180,180,  5,  5,
  100,120,140,160,180,200,220,240,
  240,220,200,180,160,140,120,100,
]
const N = 8

const filters = [
  {
    name: 'Borde Vertical',
    kernel: [-1,0,1, -1,0,1, -1,0,1],
    desc: 'Detecta transiciones verticales'
  },
  {
    name: 'Borde Horizontal',
    kernel: [-1,-1,-1, 0,0,0, 1,1,1],
    desc: 'Detecta transiciones horizontales'
  },
  {
    name: 'Nitidez',
    kernel: [0,-1,0, -1,5,-1, 0,-1,0],
    desc: 'Realza bordes y detalles'
  },
  {
    name: 'Desenfoque',
    kernel: [1/9,1/9,1/9, 1/9,1/9,1/9, 1/9,1/9,1/9],
    desc: 'Promedia los píxeles vecinos'
  },
]
const activeFilter = ref('Borde Vertical')
const currentFilter = computed(() => filters.find(f => f.name === activeFilter.value))

const kColor = (v) => {
  if (v > 0.5) return `hsl(170,70%,${20 + v*25}%)`
  if (v < -0.5) return `hsl(0,70%,${20 + (-v)*25}%)`
  return '#1e293b'
}

const outputValues = computed(() => {
  const K = 3
  const outN = N - K + 1
  const k = currentFilter.value.kernel
  const out = []
  for (let r = 0; r < outN; r++) {
    for (let col = 0; col < outN; col++) {
      let s = 0
      for (let dr = 0; dr < K; dr++)
        for (let dc = 0; dc < K; dc++)
          s += IMAGE[(r + dr) * N + (col + dc)] * k[dr * K + dc]
      out.push(s)
    }
  }
  const mn = Math.min(...out), mx = Math.max(...out)
  return out.map(v => {
    const norm = (v - mn) / (mx - mn + 1e-9)
    return Math.round(norm * 255)
  })
})

const grayColor = (gray) => `rgb(${gray},${Math.round(gray * 0.8)},${Math.round(gray * 1.2)})`

const gridStyle = (n) => ({
  display: 'grid',
  gridTemplateColumns: `repeat(${n}, ${176/n}px)`,
  gridTemplateRows: `repeat(${n}, ${176/n}px)`,
})
</script>

<style scoped>
.fm-root { display: flex; flex-direction: column; gap: 0.75rem; }
.section-label { font-size: 0.7rem; color: #64748b; text-transform: uppercase; letter-spacing: 0.1em; margin-bottom: 0.3rem; }
.filter-tabs { display: flex; gap: 0.4rem; flex-wrap: wrap; }
.filter-tabs button {
  background: rgba(255,255,255,0.04); border: 1px solid rgba(255,255,255,0.1);
  color: #94a3b8; border-radius: 6px; padding: 0.25rem 0.7rem; cursor: pointer; font-size: 0.75rem;
}
.filter-tabs button.active {
  background: rgba(0,229,255,0.15); border-color: #00e5ff; color: #00e5ff;
}
.row { display: flex; gap: 1rem; align-items: flex-start; }
.col { display: flex; flex-direction: column; align-items: center; }
.pixel-grid { border-radius: 6px; border: 1px solid rgba(255,255,255,0.08); overflow: hidden; width: 176px; height: 176px; }
.pixel { width: 100%; height: 100%; }

.grid-fade-enter-active,
.grid-fade-leave-active {
  transition: all 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
}
.grid-fade-enter-from,
.grid-fade-leave-to {
  opacity: 0;
  transform: scale(0.95);
}

.kernel-grid { display: grid; grid-template-columns: repeat(3, 44px); gap: 2px; }
.kc {
  width: 44px; height: 44px; display: flex; align-items: center; justify-content: center;
  border-radius: 4px; font-size: 0.75rem; font-family: monospace;
  transition: all 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
}
.kernel-desc { font-size: 0.7rem; color: #64748b; text-align: center; margin-top: 0.4rem; max-width: 140px; }
</style>