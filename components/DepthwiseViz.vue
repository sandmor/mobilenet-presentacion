<template>
  <div class="dw-root">
    <div class="tabs">
      <button :class="{ active: mode === 'standard' }" @click="mode = 'standard'">Convolución Estándar</button>
      <button :class="{ active: mode === 'depthwise' }" @click="mode = 'depthwise'">Separable en Profundidad</button>
    </div>

    <!-- Cost comparison -->
    <div class="cost-bar-wrap">
      <div class="cost-row">
        <span class="cost-label">Operaciones</span>
        <div class="bar-track">
          <div
            class="bar"
            :class="mode"
            :style="{ width: mode === 'standard' ? '100%' : `${100/ratio}%` }"
          />
        </div>
        <span class="cost-num" :class="mode">{{ mode === 'standard' ? stdOps.toLocaleString() : dwOps.toLocaleString() }}</span>
      </div>
      <div class="ratio-note" v-if="mode === 'depthwise'">
        ≈ <strong>{{ ratio.toFixed(1) }}× fewer</strong> multiply-adds
      </div>
    </div>

    <!-- Architecture diagram -->
    <div class="arch">
      <!-- Standard -->
      <div v-if="mode === 'standard'" class="standard-arch">
        <div class="layer-label">Entrada [{{ H }}×{{ W }}×{{ C_IN }}]</div>
        <div class="flow-arrow">↓ {{ C_OUT }} filtros de forma (3×3×{{ C_IN }})</div>
        <div class="op-box std">
          3×3 Conv<br/>
          <span class="dims">{{ C_OUT }} × (3×3×{{ C_IN }}) = {{ stdParams }} parametros</span>
        </div>
        <div class="flow-arrow">↓</div>
        <div class="layer-label">Salida [{{ H }}×{{ W }}×{{ C_OUT }}]</div>
      </div>

      <!-- Depthwise Separable -->
      <div v-else class="dw-arch">
        <div class="layer-label">Entrada [{{ H }}×{{ W }}×{{ C_IN }}]</div>
        <div class="flow-arrow">↓ {{ C_IN }} filtros de forma (3×3×1)</div>
        <div class="op-box dw">
          Depthwise 3×3<br/>
          <span class="dims">{{ C_IN }} × (3×3) = {{ dwParams1 }} parametros</span>
        </div>
        <div class="flow-arrow">↓ [{{ H }}×{{ W }}×{{ C_IN }}]</div>
        <div class="op-box pw">
          Pointwise 1×1<br/>
          <span class="dims">{{ C_OUT }} × {{ C_IN }} = {{ dwParams2 }} parametros</span>
        </div>
        <div class="flow-arrow">↓</div>
        <div class="layer-label">Salida [{{ H }}×{{ W }}×{{ C_OUT }}]</div>
      </div>
    </div>

    <!-- Sliders -->
    <div class="sliders">
      <div class="slider-row">
        <label>C_in <span class="val">{{ C_IN }}</span></label>
        <input type="range" min="1" max="64" v-model.number="C_IN"/>
      </div>
      <div class="slider-row">
        <label>C_out <span class="val">{{ C_OUT }}</span></label>
        <input type="range" min="1" max="128" v-model.number="C_OUT"/>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const mode = ref('standard')
const H = 28; const W = 28
const C_IN = ref(16)
const C_OUT = ref(32)

const stdParams = computed(() => C_OUT.value * 3 * 3 * C_IN.value)
const dwParams1 = computed(() => C_IN.value * 9)
const dwParams2 = computed(() => C_OUT.value * C_IN.value)
const dwParams = computed(() => dwParams1.value + dwParams2.value)

const stdOps = computed(() => stdParams.value * H * W)
const dwOps = computed(() => (dwParams1.value + dwParams2.value) * H * W)
const ratio = computed(() => stdOps.value / dwOps.value)
</script>

<style scoped>
.dw-root { display: flex; flex-direction: column; gap: 0.8rem; font-size: 0.8rem; color: #94a3b8; }
.tabs { display: flex; gap: 0.5rem; }
.tabs button {
  background: rgba(255,255,255,0.04); border: 1px solid rgba(255,255,255,0.1);
  color: #94a3b8; border-radius: 6px; padding: 0.3rem 0.8rem; cursor: pointer; font-size: 0.78rem;
}
.tabs button.active.standard { background: rgba(255,107,107,0.15); border-color: #ff6b6b; color: #ff6b6b; }
.tabs button.active.depthwise { background: rgba(0,229,255,0.15); border-color: #00e5ff; color: #00e5ff; }

.cost-bar-wrap { background: rgba(255,255,255,0.03); border-radius: 8px; padding: 0.7rem 1rem; }
.cost-row { display: flex; align-items: center; gap: 0.7rem; }
.cost-label { font-size: 0.72rem; color: #64748b; width: 80px; }
.bar-track { flex: 1; height: 16px; background: rgba(255,255,255,0.06); border-radius: 999px; overflow: hidden; }
.bar { height: 100%; border-radius: 999px; transition: width 0.5s ease, background 0.3s; }
.bar.standard { background: #ff6b6b; }
.bar.depthwise { background: #00e5ff; }
.cost-num { font-family: monospace; font-size: 0.85rem; font-weight: 600; width: 70px; text-align: right; }
.cost-num.standard { color: #ff6b6b; }
.cost-num.depthwise { color: #00e5ff; }
.ratio-note { font-size: 0.75rem; color: #64748b; text-align: center; margin-top: 0.3rem; }
.ratio-note strong { color: #00e5ff; }

.arch { background: rgba(255,255,255,0.03); border-radius: 8px; padding: 0.8rem; min-height: 160px; }
.standard-arch, .dw-arch { display: flex; flex-direction: column; align-items: center; gap: 0.3rem; }
.layer-label { font-size: 0.78rem; color: #c4b5fd; font-family: monospace; }
.flow-arrow { font-size: 0.72rem; color: #64748b; }
.op-box {
  padding: 0.5rem 1.2rem; border-radius: 6px; text-align: center;
  font-size: 0.8rem; font-weight: 600; line-height: 1.5;
}
.op-box.std { background: rgba(255,107,107,0.12); border: 1px solid rgba(255,107,107,0.4); color: #ff6b6b; }
.op-box.dw { background: rgba(0,229,255,0.08); border: 1px solid rgba(0,229,255,0.3); color: #00e5ff; }
.op-box.pw { background: rgba(167,139,250,0.1); border: 1px solid rgba(167,139,250,0.3); color: #c4b5fd; }
.dims { font-size: 0.7rem; color: #64748b; font-weight: 400; font-family: monospace; }

.sliders { display: flex; flex-direction: column; gap: 0.35rem; }
.slider-row { display: flex; align-items: center; gap: 0.6rem; font-size: 0.75rem; color: #64748b; }
.slider-row label { width: 60px; }
.slider-row input[type=range] { flex: 1; accent-color: #00e5ff; }
.val { color: #ffd166; font-family: monospace; }
</style>