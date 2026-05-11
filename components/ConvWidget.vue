<template>
  <div class="conv-root">
    <div class="top-panels">
      <!-- Left: Input Patch -->
      <div class="panel">
        <div class="section-label">Región de entrada ({{ SIZE }}×{{ SIZE }})</div>
        <div class="grid-wrap">
          <div class="grid" :style="gridStyle(SIZE)">
            <div
              v-for="(val, idx) in input"
              :key="'inp'+idx"
              class="cell"
              :class="{ highlight: isHighlighted(idx) }"
              :style="{ background: valToColor(val) }"
              @click="cycleVal(idx); resetAnim()"
            >{{ val }}</div>
          </div>
          <!-- Animated kernel overlay -->
          <div class="kernel-overlay" :style="kernelOverlayStyle" />
        </div>
      </div>

      <!-- Right: Feature Map & Filter -->
      <div class="panel right-panel">
        <div>
          <div class="section-label">Feature Map ({{ OUT }}×{{ OUT }})</div>
          <div class="feature-map-container" :style="featureMapContainerStyle">
            <TransitionGroup tag="div" class="grid feature-map-grid" :style="featureMapGridStyle" name="grid-pop">
              <div
                v-for="item in outputMapWithCoords"
                :key="item.key"
                class="cell out-cell-wrapper"
                :class="{ active: item.idx === activeOut }"
                :style="{ gridColumn: item.c + 1, gridRow: item.r + 1 }"
                @click="jumpToCell(item.idx)"
              >
                <Transition name="pop">
                  <div 
                    v-if="item.val !== null" 
                    class="out-cell-inner"
                    :style="{ background: outColor(item.val) }"
                  >
                    {{ item.val.toFixed(1) }}
                  </div>
                </Transition>
              </div>
            </TransitionGroup>
          </div>
        </div>

        <div class="filter-stride-row">
          <div>
            <div class="section-label">Filtro (3×3)</div>
            <div class="grid" :style="gridStyle(3)">
              <div
                v-for="(w, i) in kernel"
                :key="'k'+i"
                class="cell kernel-cell"
                @click="cycleKernel(i)"
              >{{ w }}</div>
            </div>
          </div>
          
          <div>
            <div class="section-label">Stride</div>
            <div class="stride-control cell" @click="cycleStride">
              {{ stride }}
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Controls -->
    <div class="anim-row">
      <button @click="toggleAnim">{{ animating ? '⏸ Pausar' : '▶ Animar' }}</button>
      <div class="result-row">
        <span class="pos-label" v-if="hasStarted">Pos: ({{ row }}, {{ col }})</span>
        <span class="pos-label" v-else>Ready</span>
        <div style="width: 1px; height: 16px; background: rgba(255,255,255,0.2); margin: 0 0.5rem;"></div>
        <span class="section-label" style="margin:0; letter-spacing: normal;">Val:</span>
        <div class="result-val">{{ hasStarted ? dotProduct.toFixed(2) : '-' }}</div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onUnmounted } from 'vue'

const SIZE = 6
const K = 3
const stride = ref(1)
const OUT = computed(() => Math.floor((SIZE - K) / stride.value) + 1)

const input = ref([
  2,1,0,3,1,2,
  1,3,2,1,0,1,
  0,2,1,2,3,0,
  3,1,0,1,2,1,
  1,2,3,0,1,2,
  0,1,2,1,0,3,
])

const kernel = ref([1,0,-1, 1,0,-1, 1,0,-1])

const CELL = 36
const GAP = 3

const row = ref(0)
const col = ref(0)
const hasStarted = ref(false)

const gridStyle = (n) => ({
  display: 'grid',
  gridTemplateColumns: `repeat(${n}, ${CELL}px)`,
  gap: `${GAP}px`,
})

const maxO = Math.floor((SIZE - K) / 1) + 1

const featureMapContainerStyle = computed(() => {
  return {
    width: `${maxO * CELL + (maxO - 1) * GAP}px`,
    height: `${maxO * CELL + (maxO - 1) * GAP}px`,
  }
})

const featureMapGridStyle = computed(() => ({
  display: 'grid',
  gridTemplateColumns: `repeat(${maxO}, ${CELL}px)`,
  gridTemplateRows: `repeat(${maxO}, ${CELL}px)`,
  gap: `${GAP}px`,
}))

// Which input indices are under the kernel
const highlighted = computed(() => {
  const set = new Set()
  if (!hasStarted.value) return set
  for (let dr = 0; dr < K; dr++)
    for (let dc = 0; dc < K; dc++)
      set.add((row.value * stride.value + dr) * SIZE + (col.value * stride.value + dc))
  return set
})
const isHighlighted = (idx) => highlighted.value.has(idx)

// Kernel overlay position
const kernelOverlayStyle = computed(() => {
  if (!hasStarted.value) {
    return {
      left: `0px`,
      top: `0px`,
      width: `${3 * CELL + 2 * GAP}px`,
      height: `${3 * CELL + 2 * GAP}px`,
      opacity: 0,
      transform: 'scale(0.8)'
    }
  }
  return {
    left: `${col.value * stride.value * (CELL + GAP)}px`,
    top: `${row.value * stride.value * (CELL + GAP)}px`,
    width: `${3 * CELL + 2 * GAP}px`,
    height: `${3 * CELL + 2 * GAP}px`,
    opacity: 1,
    transform: 'scale(1)'
  }
})

const dotProduct = computed(() => {
  if (!hasStarted.value) return 0
  let sum = 0
  for (let dr = 0; dr < K; dr++)
    for (let dc = 0; dc < K; dc++)
      sum += input.value[(row.value * stride.value + dr) * SIZE + (col.value * stride.value + dc)] * kernel.value[dr * K + dc]
  return sum
})

const activeOut = computed(() => hasStarted.value ? row.value * OUT.value + col.value : -1)

// Compute full output map with coords
const outputMapWithCoords = computed(() => {
  const map = []
  for (let r = 0; r < OUT.value; r++) {
    for (let c = 0; c < OUT.value; c++) {
      let val = null
      if (hasStarted.value) {
        if (r < row.value || (r === row.value && c <= col.value)) {
          let sum = 0
          for (let dr = 0; dr < K; dr++)
            for (let dc = 0; dc < K; dc++)
              sum += input.value[(r * stride.value + dr) * SIZE + (c * stride.value + dc)] * kernel.value[dr * K + dc]
          val = sum
        }
      }
      map.push({
        key: `cell-${r}-${c}`,
        r, c,
        idx: r * OUT.value + c,
        val
      })
    }
  }
  return map
})

const valToColor = (v) => {
  const norm = v / 3
  return `hsl(${210 - norm * 60}, 60%, ${15 + norm * 20}%)`
}
const outColor = (v) => {
  const norm = Math.max(-4, Math.min(4, v)) / 4
  if (norm >= 0) return `hsl(170, 70%, ${15 + norm * 30}%)`
  return `hsl(0, 70%, ${15 + (-norm) * 30}%)`
}

const vals = [0, 1, 2, 3, -1]
const cycleVal = (idx) => {
  const cur = vals.indexOf(input.value[idx])
  input.value[idx] = vals[(cur + 1) % vals.length]
  resetAnim()
}

const kernelPresets = [1, 0, -1, 2, 0, -2, 1, 0, -1]
const cycleKernel = (i) => {
  const opts = [-1, 0, 1, 2]
  const cur = opts.indexOf(kernel.value[i])
  kernel.value[i] = opts[(cur + 1) % opts.length]
  resetAnim()
}

const strides = [1, 2, 3]
const cycleStride = () => {
  const cur = strides.indexOf(stride.value)
  stride.value = strides[(cur + 1) % strides.length]
  resetAnim()
}

const animating = ref(false)
let timer = null

const resetAnim = () => {
  if (animating.value) {
    animating.value = false
    clearInterval(timer)
  }
  hasStarted.value = false
  row.value = 0
  col.value = 0
}

const toggleAnim = () => {
  if (!animating.value && row.value === OUT.value - 1 && col.value === OUT.value - 1) {
    row.value = 0
    col.value = 0
  }
  animating.value = !animating.value
  hasStarted.value = true
  if (animating.value) {
    timer = setInterval(() => {
      if (row.value === OUT.value - 1 && col.value === OUT.value - 1) {
         animating.value = false
         clearInterval(timer)
         return
      }
      col.value++
      if (col.value >= OUT.value) { col.value = 0; row.value++ }
    }, 500)
  } else {
    clearInterval(timer)
  }
}

const jumpToCell = (idx) => {
  animating.value = false
  if (timer) clearInterval(timer)
  hasStarted.value = true
  
  row.value = Math.floor(idx / OUT.value)
  col.value = idx % OUT.value
}

onUnmounted(() => clearInterval(timer))
</script>

<style scoped>
.conv-root {
  display: flex; flex-direction: column; gap: 1.2rem;
  font-size: 0.78rem; color: #94a3b8; user-select: none;
}
.top-panels {
  display: flex; gap: 1.5rem; align-items: flex-start;
}
.panel { display: flex; flex-direction: column; gap: 0.6rem; }
.right-panel { gap: 1.2rem; }
.filter-stride-row { display: flex; gap: 1.5rem; }

.section-label { font-size: 0.72rem; color: #64748b; text-transform: uppercase; letter-spacing: 0.1em; }
.grid-wrap { position: relative; display: inline-flex; }
.cell {
  width: 36px; height: 36px; display: flex; align-items: center; justify-content: center;
  border-radius: 4px; cursor: pointer; font-size: 0.8rem; color: #e2e8f0;
  border: 1px solid rgba(255,255,255,0.06); transition: all 0.15s;
}
.cell.highlight { border-color: rgba(0,229,255,0.5); }
.kernel-cell { background: rgba(255,209,102,0.12) !important; border-color: #ffd166 !important; color: #ffd166; }
.stride-control { background: rgba(74,222,128,0.12) !important; border-color: #4ade80 !important; color: #4ade80; font-weight: 700; font-size: 1rem; }
.out-cell-wrapper {
  background: #0d1425; 
  border-color: rgba(167,139,250,0.2); 
  position: relative;
  overflow: hidden;
  cursor: pointer;
}
.out-cell-wrapper.active {
  border-color: #a78bfa !important;
  box-shadow: 0 0 8px rgba(167,139,250,0.4);
}
.out-cell-inner {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #c4b5fd;
  font-weight: 600;
  border-radius: 4px;
}
.grid-pop-enter-active,
.grid-pop-leave-active {
  transition: all 0.35s cubic-bezier(0.34, 1.56, 0.64, 1) !important;
}
.grid-pop-enter-from,
.grid-pop-leave-to {
  transform: scale(0.5);
  opacity: 0;
}
.pop-enter-active,
.pop-leave-active {
  transition: all 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
}
.pop-enter-from,
.pop-leave-to {
  transform: scale(0.5);
  opacity: 0;
}
.kernel-overlay {
  position: absolute; border: 2px solid #00e5ff; border-radius: 4px;
  pointer-events: none; transition: all 0.35s ease;
  box-shadow: 0 0 12px rgba(0,229,255,0.3);
}
.anim-row { display: flex; align-items: center; gap: 1rem; }
.anim-row button {
  background: rgba(0,229,255,0.1); border: 1px solid rgba(0,229,255,0.3);
  color: #00e5ff; border-radius: 6px; padding: 0.3rem 0.8rem;
  cursor: pointer; font-size: 0.8rem;
}
.anim-row button:hover { background: rgba(0,229,255,0.2); }
.pos-label { color: #64748b; font-family: monospace; font-size: 0.8rem; }
.result-row { display: flex; align-items: center; gap: 0.4rem; }
.result-val { font-size: 1.2rem; font-weight: 700; color: #00e5ff; font-family: monospace; }
</style>