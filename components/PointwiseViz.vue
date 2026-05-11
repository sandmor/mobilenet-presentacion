<template>
  <div class="pw-root">
    <div class="section-label">Selecciona un píxel para ver la convolución 1×1 en acción</div>
    <div class="scene">
      <!-- Input channels stack -->
      <div class="stack-wrap">
        <div class="stack-label">Input [5×5×{{ C_IN }}]</div>
        <div class="channel-stack">
          <div
            v-for="(ch, ci) in C_IN" :key="'inch'+ci"
            class="channel-plane"
            :style="{ '--ci': ci, '--total': C_IN, '--spread': spread + 'px' }"
          >
            <div
              v-for="(_, pi) in 25" :key="pi"
              class="pixel"
              :class="{ selected: selectedPixel === pi, highlight: ci === 0 && selectedPixel === pi }"
              :style="{ background: pixelColor(ci, pi) }"
              @click="selectPixel(pi)"
            />
          </div>
        </div>
      </div>

      <!-- Arrow + filter weights -->
      <div class="mid-col">
        <div class="stack-label">Pesos del filtro 1×1</div>
        <div class="filter-col">
          <div
            v-for="(w, i) in weights"
            :key="'w'+i"
            class="fw"
            :style="{ background: wColor(w) }"
          >{{ w.toFixed(2) }}</div>
        </div>
        <div class="arrow">→</div>
      </div>

      <!-- Output dot product -->
      <div class="out-wrap">
        <div class="stack-label">Valor de salida</div>
        <div class="out-box">
          <div class="out-num">{{ (dotP >= 0 ? '+' : '') + dotP.toFixed(3) }}</div>
          <div class="out-eq">
            = <span v-for="(w, i) in weights" :key="i" class="term">
              {{ (pixelVal(i, selectedPixel) >= 0 ? '+' : '') + pixelVal(i, selectedPixel).toFixed(2) }}×{{ (w >= 0 ? '+' : '') + w.toFixed(2) }}<span v-if="i < C_IN-1" class="plus-sign"> + </span>
            </span>
          </div>
        </div>
      </div>
    </div>

    <div class="note">
      Un filtro 1×1 examina <em>todos los {{ C_IN }} canales</em> en la posición ({{ selectedPixel % 5 }}, {{ Math.floor(selectedPixel / 5) }}) → produce 1 número de salida.<br/>
      Apila <strong>C_out</strong> tales filtros → tensor de forma [5, 5, C_out].
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const C_IN = 4
const selectedPixel = ref(12)
const spread = ref(10)

const selectPixel = (pi) => {
  selectedPixel.value = pi
  spread.value = 18
  setTimeout(() => { spread.value = 10 }, 350)
}

// Fake pixel values per channel — deterministic but varied
const pixelVal = (ch, pi) => {
  const seed = (ch * 31 + pi * 17) % 97
  return parseFloat(((seed / 97) * 2 - 1).toFixed(2))
}

// 1×1 filter weights
const weights = ref([0.5, -0.3, 0.8, 0.2])

const dotP = computed(() =>
  weights.value.reduce((s, w, i) => s + w * pixelVal(i, selectedPixel.value), 0)
)

const pixelColor = (ch, pi) => {
  const v = pixelVal(ch, pi)
  const hues = [200, 120, 0, 280]
  const norm = (v + 1) / 2
  return `hsl(${hues[ch]}, 60%, ${15 + norm * 30}%)`
}
const wColor = (w) => {
  if (w > 0) return `hsl(170,60%,${15 + w * 25}%)`
  return `hsl(0,60%,${15 + (-w) * 25}%)`
}
</script>

<style scoped>
.pw-root { display: flex; flex-direction: column; gap: 0.8rem; font-size: 0.8rem; color: #94a3b8; }
.section-label { font-size: 0.7rem; text-transform: uppercase; letter-spacing: 0.1em; color: #64748b; }
.scene { display: flex; align-items: center; gap: 1.2rem; }

.stack-wrap, .out-wrap { display: flex; flex-direction: column; gap: 0.4rem; }
.out-wrap { width: 340px; flex-shrink: 0; }
.stack-label { font-size: 0.7rem; color: #64748b; text-align: center; }
.channel-stack {
  position: relative;
  width: 120px; height: 140px;
}
.channel-plane {
  position: absolute;
  display: grid; grid-template-columns: repeat(5, 18px); gap: 1px;
  top: calc(var(--ci) * calc(var(--spread, 10px) * -1));
  left: calc(var(--ci) * var(--spread, 10px));
  border: 1px solid rgba(255,255,255,0.12);
  border-radius: 3px; overflow: hidden;
  z-index: calc(var(--total) - var(--ci));
  transition: top 0.35s cubic-bezier(0.34, 1.56, 0.64, 1),
              left 0.35s cubic-bezier(0.34, 1.56, 0.64, 1),
              box-shadow 0.35s ease;
  box-shadow: 0 4px 10px rgba(0,0,0,0.2);
}
.pixel {
  width: 18px; height: 18px; cursor: pointer;
  transition: filter 0.3s ease, transform 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
  border: none;
}
.pixel.selected {
  filter: brightness(2.2) drop-shadow(0 0 6px #00e5ff);
  transform: scale(1.12);
}

.mid-col { display: flex; flex-direction: column; align-items: center; gap: 0.5rem; }
.filter-col { display: flex; flex-direction: column; gap: 3px; }
.fw {
  width: 52px; height: 24px; display: flex; align-items: center; justify-content: center;
  border-radius: 4px; font-family: monospace; font-size: 0.78rem; color: #fff;
}
.arrow { font-size: 1.4rem; color: #64748b; }

.out-box {
  background: rgba(0,229,255,0.08); border: 1px solid rgba(0,229,255,0.25);
  border-radius: 8px; padding: 0.6rem 0.9rem; display: flex; flex-direction: column; gap: 0.3rem;
}
.out-num { font-size: 1.6rem; font-weight: 700; color: #00e5ff; font-family: monospace; text-align: center; }
.out-eq { font-size: 0.65rem; color: #64748b; font-family: monospace; line-height: 1.6; text-align: center; }
.term { color: #ffd166; }
.plus-sign { color: #64748b; margin: 0 2px; }

.note {
  font-size: 0.75rem; color: #64748b; background: rgba(255,255,255,0.03);
  border-radius: 6px; padding: 0.6rem 0.9rem; border: 1px solid var(--border);
  line-height: 1.6;
}
</style>