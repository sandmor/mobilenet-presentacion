<template>
  <div class="perc-wrap">
    <svg viewBox="0 0 460 260" width="100%" class="perc-svg">
      <!-- Input nodes -->
      <g v-for="(inp, i) in inputs" :key="'in' + i">
        <circle
          :cx="colX(0)"
          :cy="nodeY(i, inputs.length)"
          r="18"
          fill="#111827"
          stroke="#00e5ff"
          stroke-width="1.5"
        />
        <text
          :x="colX(0)"
          :y="nodeY(i, inputs.length) + 5"
          text-anchor="middle"
          fill="#00e5ff"
          style="font-size: 11px; font-family: monospace;"
        >
          {{ inp }}
        </text>
      </g>

      <!-- Weights & lines -->
      <g v-for="(inp, i) in inputs" :key="'line' + i">
        <line
          :x1="colX(0) + 18"
          :y1="nodeY(i, inputs.length)"
          :x2="colX(1) - 22"
          :y2="svgH / 2"
          :stroke="lineColor(weights[i])"
          stroke-width="1.5"
          opacity="0.7"
        />
        <!-- weight label -->
        <text
          :x="(colX(0) + 18 + colX(1) - 22) / 2"
          :y="(nodeY(i, inputs.length) + svgH / 2) / 2 - 4"
          text-anchor="middle"
          fill="#ffd166"
          style="font-size: 10px; font-family: monospace;"
        >
          w={{ weights[i].toFixed(2) }}
        </text>
      </g>

      <!-- Sigma node -->
      <circle
        :cx="colX(1)"
        :cy="svgH / 2"
        r="28"
        fill="#1e293b"
        stroke="#ffd166"
        stroke-width="2"
      />
      <text
        :x="colX(1)"
        :y="svgH / 2 + 6"
        text-anchor="middle"
        fill="#ffd166"
        style="font-size: 18px; font-family: monospace;"
      >
        Σ
      </text>

      <!-- Line to activation -->
      <line
        :x1="colX(1) + 28"
        :y1="svgH / 2"
        :x2="colX(2) - 22"
        :y2="svgH / 2"
        stroke="#aaa"
        stroke-width="1.5"
      />
      <text
        :x="(colX(1) + 28 + colX(2) - 22) / 2"
        :y="svgH / 2 - 6"
        text-anchor="middle"
        fill="#64748b"
        style="font-size: 10px; font-family: monospace;"
      >
        z={{ z.toFixed(2) }}
      </text>

      <!-- Activation (ReLU/sigmoid) -->
      <rect
        :x="colX(2) - 22"
        :y="svgH / 2 - 22"
        width="44"
        height="44"
        rx="8"
        fill="#1e293b"
        stroke="#ff6b6b"
        stroke-width="2"
      />
      <text
        :x="colX(2)"
        :y="svgH / 2 + 5"
        text-anchor="middle"
        fill="#ff6b6b"
        style="font-size: 11px; font-family: monospace;"
      >
        ReLU
      </text>

      <!-- Output -->
      <line
        :x1="colX(2) + 22"
        :y1="svgH / 2"
        :x2="colX(3) - 16"
        :y2="svgH / 2"
        stroke="#aaa"
        stroke-width="1.5"
      />
      <circle
        :cx="colX(3)"
        :cy="svgH / 2"
        r="16"
        fill="#111827"
        stroke="#a78bfa"
        stroke-width="1.5"
      />
      <text
        :x="colX(3)"
        :y="svgH / 2 + 5"
        text-anchor="middle"
        fill="#a78bfa"
        style="font-size: 11px; font-family: monospace;"
      >
        {{ out.toFixed(2) }}
      </text>
    </svg>

    <!-- Controls -->
    <div class="controls">
      <div v-for="(w, i) in weights" :key="'ctrl' + i" class="slider-row">
        <label
          >w{{ i + 1 }} <span class="val">{{ w.toFixed(2) }}</span></label
        >
        <input
          type="range"
          min="-2"
          max="2"
          step="0.01"
          :value="w"
          @input="weights[i] = parseFloat($event.target.value)"
        />
      </div>
      <div class="slider-row">
        <label
          >bias <span class="val">{{ bias.toFixed(2) }}</span></label
        >
        <input
          type="range"
          min="-2"
          max="2"
          step="0.01"
          :value="bias"
          @input="bias = parseFloat($event.target.value)"
        />
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from "vue";

const svgW = 460;
const svgH = 260;

const inputs = ref([0.8, 0.3, -0.5, 0.6]);
const weights = ref([0.5, -0.3, 0.9, 0.2]);
const bias = ref(0.1);

const colX = (col) => [50, 180, 320, 420][col];
const nodeY = (i, total) => {
  const spacing = Math.min(50, (svgH - 40) / total);
  const totalH = spacing * (total - 1);
  return svgH / 2 - totalH / 2 + i * spacing;
};
const lineColor = (w) => (w >= 0 ? "#00e5ff" : "#ff6b6b");

const z = computed(() =>
  inputs.value.reduce((s, x, i) => s + x * weights.value[i], bias.value),
);
const out = computed(() => Math.max(0, z.value));
</script>

<style scoped>
.perc-wrap {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
}
.perc-svg {
  background: #0d1425;
  border-radius: 12px;
  border: 1px solid rgba(255, 255, 255, 0.06);
}
.controls {
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
  width: 100%;
  max-width: 460px;
}
.slider-row {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  font-size: 0.75rem;
  color: #94a3b8;
}
.slider-row label {
  width: 85px;
}
.slider-row input[type="range"] {
  flex: 1;
  accent-color: #00e5ff;
}
.val {
  color: #ffd166;
  font-family: monospace;
}
</style>
