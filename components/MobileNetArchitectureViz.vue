<template>
  <div class="arch-root">
    <!-- Left panel: Network Architecture Pipeline -->
    <div class="pipeline">
      <div class="pipeline-line"></div>
      
      <div 
        class="layer-node" 
        :class="{ active: selectedLayer === 'standard' }"
        @click="selectedLayer = 'standard'"
      >
        <div class="layer-icon" style="background: #a78bfa;">S</div>
        <div class="layer-info">
          <div class="layer-title">Conv. Estándar</div>
          <div class="layer-desc">3×3 Conv, Stride 2</div>
        </div>
      </div>
      
      <div class="repeated-block-indicator">
        <div class="repeat-label">13× Bloque Depthwise</div>
        <div class="block-bracket"></div>
        
        <div 
          class="layer-node" 
          :class="{ active: selectedLayer === 'dw_sep' }"
          @click="selectedLayer = 'dw_sep'"
        >
          <div class="layer-icon" style="background: #00e5ff; color: #111827;">D</div>
          <div class="layer-info">
            <div class="layer-title">Conv. Depthwise</div>
            <div class="layer-desc">Filtro espacial (3×3)</div>
          </div>
        </div>
        
        <div 
          class="layer-node" 
          :class="{ active: selectedLayer === 'dw_sep' }"
          @click="selectedLayer = 'dw_sep'"
          style="margin-top: 0.2rem;"
        >
          <div class="layer-icon" style="background: #00e5ff; color: #111827;">P</div>
          <div class="layer-info">
            <div class="layer-title">Conv. Pointwise</div>
            <div class="layer-desc">Mezcla de canales (1×1)</div>
          </div>
        </div>
      </div>
      
      <div 
        class="layer-node" 
        :class="{ active: selectedLayer === 'pool' }"
        @click="selectedLayer = 'pool'"
      >
        <div class="layer-icon" style="background: #ffd166; color: #111827;">P</div>
        <div class="layer-info">
          <div class="layer-title">Avg Pool</div>
          <div class="layer-desc">Agrupación por promedio</div>
        </div>
      </div>
      
      <div 
        class="layer-node" 
        :class="{ active: selectedLayer === 'fc' }"
        @click="selectedLayer = 'fc'"
      >
        <div class="layer-icon" style="background: #ff6b6b; color: #111827;">F</div>
        <div class="layer-info">
          <div class="layer-title">Capa FC</div>
          <div class="layer-desc">5 clases</div>
        </div>
      </div>
    </div>
    
    <!-- Right panel: Interactive Explorer -->
    <div class="explorer">
      <!-- DW Sep Widget -->
      <transition name="fade" mode="out-in">
        <div v-if="selectedLayer === 'dw_sep'" class="widget-panel" key="dw">
          <h3 class="w-title">Bloque Separable</h3>
          <p class="w-desc">Descubre cómo ahorramos computación al desacoplar el filtrado espacial y la mezcla de canales.</p>
          
          <div class="sliders-grid">
            <div class="slider-group">
              <label><span>Resolución de entrada (D<sub>F</sub>)</span> <span class="v">{{ df }}×{{ df }}</span></label>
              <input type="range" min="7" max="224" step="7" v-model.number="df" />
            </div>
            <div class="slider-group">
              <label><span>Canales de entrada (C<sub>in</sub>)</span> <span class="v">{{ cIn }}</span></label>
              <input type="range" min="32" max="1024" step="32" v-model.number="cIn" />
            </div>
            <div class="slider-group">
              <label><span>Canales de salida (C<sub>out</sub>)</span> <span class="v">{{ cOut }}</span></label>
              <input type="range" min="32" max="1024" step="32" v-model.number="cOut" />
            </div>
          </div>
          
          <div class="stats-board">
            <div class="stat-card standard">
              <div class="sc-title">Conv. Estándar 3×3</div>
              <div class="sc-val">{{ formatNumber(standardCost) }}</div>
              <div class="sc-label">MACs</div>
            </div>
            
            <div class="stat-card efficient">
              <div class="sc-title">Conv. Depthwise</div>
              <div class="sc-val">{{ formatNumber(dwCost) }}</div>
              <div class="sc-label">MACs</div>
            </div>
          </div>
          
          <div class="savings-meter">
            <div class="sm-header">
              <span>Ratio de ahorro</span>
              <span class="sm-percent">{{ percent.toFixed(1) }}%</span>
            </div>
            <div class="sm-track">
              <div class="sm-fill" :style="{ width: percent + '%' }"></div>
            </div>
            <div class="sm-formula">
              Ratio = 1/C<sub>out</sub> + 1/D<sub>K</sub><sup>2</sup> &approx; {{ (1/cOut + 1/9).toFixed(3) }}
            </div>
          </div>
        </div>
        
        <!-- Standard Conv Info -->
        <div v-else-if="selectedLayer === 'standard'" class="widget-panel info-only" key="std">
          <h3 class="w-title">Conv. Estándar</h3>
          <p class="w-desc">La red comienza con una única convolución estándar de 3×3.</p>
          <div class="info-box">
            <h4>¿Por qué no usar un bloque separable aquí?</h4>
            <p>La primera capa recibe la imagen sin procesar, que solo tiene <strong>3 canales (RGB)</strong>. El costo computacional de una convolución estándar es extremadamente bajo cuando C<sub>in</sub> = 3. La sobrecarga de dividirla en operaciones depthwise y pointwise no vale la pena aquí.</p>
          </div>
        </div>
        
        <!-- Pool Info -->
        <div v-else-if="selectedLayer === 'pool'" class="widget-panel info-only" key="pool">
          <h3 class="w-title">Agrupación Promedio Global</h3>
          <p class="w-desc">Aplana las dimensiones espaciales antes de la clasificación.</p>
          <div class="info-box">
            <h4>¿El promedio no destruye la información espacial?</h4>
            <p>Sí, pero en esta etapa (un mapa de características de 7×7), ya no nos importa <em>dónde</em> están ubicadas las características. Solo nos importa <em>qué</em> características están presentes en la imagen (p. ej., "orejas caídas", "pelaje").</p>
            <p>Promediar cada corte de 7×7 colapsa las dimensiones espaciales, dejándonos con un vector 1D puro de 1024 características semánticas, reduciendo drásticamente los parámetros para la capa final.</p>
          </div>
        </div>
        
        <!-- FC Info -->
        <div v-else-if="selectedLayer === 'fc'" class="widget-panel info-only" key="fc">
          <h3 class="w-title">Cabeza de Clasificación</h3>
          <p class="w-desc">La capa final completamente conectada genera puntuaciones brutas (logits), y Softmax las convierte en probabilidades.</p>
          
          <div class="animated-softmax">
            <div v-for="(cls, i) in classes" :key="cls.name" class="class-row">
              <div class="class-name">{{ cls.name }}</div>
              <div class="score-bar-bg">
                <div class="score-bar-fill" :style="{ width: (probs[i] * 100) + '%', background: cls.color }"></div>
              </div>
              <div class="prob-text">{{ (probs[i] * 100).toFixed(1) }}%</div>
            </div>
          </div>
          
          <div class="prediction-box" :style="{ color: topClass.color }">
            <strong>Predicción:</strong> {{ topClass.name }} ({{ (topProb * 100).toFixed(1) }}% de confianza)
          </div>
          
        </div>
      </transition>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

const selectedLayer = ref('dw_sep')

const df = ref(112)
const cIn = ref(64)
const cOut = ref(128)
const dk = 3

const standardCost = computed(() => {
  return dk * dk * cIn.value * cOut.value * df.value * df.value
})

const dwCost = computed(() => {
  const depthwise = dk * dk * cIn.value * df.value * df.value
  const pointwise = cIn.value * cOut.value * df.value * df.value
  return depthwise + pointwise
})

const percent = computed(() => {
  return Math.min(100, (dwCost.value / standardCost.value) * 100)
})

const formatNumber = (num) => {
  if (num >= 1e9) return (num / 1e9).toFixed(2) + 'B'
  if (num >= 1e6) return (num / 1e6).toFixed(2) + 'M'
  if (num >= 1e3) return (num / 1e3).toFixed(2) + 'K'
  return num.toFixed(0)
}

// FC Layer Animation
const classes = [
  { name: 'Margaritas', color: '#ffd166' },
  { name: 'D. de león', color: '#ff6b6b' },
  { name: 'Girasoles', color: '#fca311' },
  { name: 'Tulipanes', color: '#a78bfa' },
  { name: 'Rosas', color: '#ef476f' }
]

const logits = ref([2.1, -1.5, -0.2, 0.8, -1.0])
let intervalId = null

const probs = computed(() => {
  const maxLogit = Math.max(...logits.value)
  const expLogs = logits.value.map(l => Math.exp(l - maxLogit))
  const sumExp = expLogs.reduce((a, b) => a + b, 0)
  return expLogs.map(e => e / sumExp)
})

const topClassIndex = computed(() => {
  let maxIdx = 0
  let maxProb = 0
  probs.value.forEach((p, i) => {
    if (p > maxProb) {
      maxProb = p
      maxIdx = i
    }
  })
  return maxIdx
})

const topClass = computed(() => classes[topClassIndex.value])
const topProb = computed(() => probs.value[topClassIndex.value])

const stepLogits = () => {
  const newLogits = []
  const dominantIdx = Math.floor(Math.random() * classes.length)
  
  for (let i = 0; i < classes.length; i++) {
    if (i === dominantIdx) {
      newLogits.push(3.0 + Math.random() * 2.0) // high score for dominant
    } else {
      newLogits.push(-2.0 + Math.random() * 3.0) // low score for others
    }
  }
  logits.value = newLogits
}

onMounted(() => {
  intervalId = setInterval(stepLogits, 1500)
})

onUnmounted(() => {
  if (intervalId) clearInterval(intervalId)
})
</script>

<style scoped>
.arch-root {
  display: flex;
  gap: 1.2rem;
  margin-top: 0;
  height: 400px;
}

/* Pipeline Styles */
.pipeline {
  position: relative;
  width: 250px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  padding: 0;
}

.pipeline-line {
  position: absolute;
  top: 20px;
  bottom: 20px;
  left: 17px;
  width: 2px;
  background: rgba(255,255,255,0.1);
  z-index: 0;
}

.layer-node {
  position: relative;
  z-index: 1;
  display: flex;
  align-items: center;
  gap: 0.8rem;
  padding: 0.4rem;
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.3s ease;
  background: transparent;
  border: 1px solid transparent;
}

.layer-node:hover {
  background: rgba(255,255,255,0.05);
}

.layer-node.active {
  background: rgba(255,255,255,0.08);
  border: 1px solid rgba(255,255,255,0.15);
  box-shadow: 0 4px 12px rgba(0,0,0,0.2);
}

.layer-icon {
  width: 36px;
  height: 36px;
  flex-shrink: 0;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  color: #111827;
  font-size: 1.1rem;
  box-shadow: 0 0 8px rgba(0,0,0,0.4);
  transition: transform 0.3s ease;
}

.layer-node.active .layer-icon {
  transform: scale(1.1);
}

.layer-info {
  display: flex;
  flex-direction: column;
}

.layer-title {
  font-size: 0.9rem;
  font-weight: 600;
  color: #e2e8f0;
}

.layer-desc {
  font-size: 0.7rem;
  color: #94a3b8;
  line-height: 1.2;
}

.layer-node.active .layer-title {
  color: #fff;
}

/* Repeated Block Styling */
.repeated-block-indicator {
  position: relative;
  margin: 0.1rem 0 0.1rem 28px;
  padding: 0.4rem 0 0.4rem 0.8rem;
  background: rgba(0, 229, 255, 0.03);
  border-radius: 0 8px 8px 0;
}

.block-bracket {
  position: absolute;
  left: 0;
  top: 0;
  bottom: 0;
  width: 8px;
  border-left: 2px dashed rgba(0, 229, 255, 0.4);
  border-top: 2px dashed rgba(0, 229, 255, 0.4);
  border-bottom: 2px dashed rgba(0, 229, 255, 0.4);
  border-radius: 6px 0 0 6px;
}

.repeat-label {
  position: absolute;
  top: -8px;
  right: 10px;
  font-size: 0.65rem;
  color: #00e5ff;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  background: #0d1425;
  padding: 0 4px;
}

/* Explorer Styles */
.explorer {
  flex: 1;
  background: #0d1425;
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 12px;
  padding: 1.2rem;
  position: relative;
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

.widget-panel {
  display: flex;
  flex-direction: column;
  flex: 1;
}

.w-title {
  font-size: 1.1rem;
  color: #fff;
  margin: 0 0 0.4rem 0;
}

.w-desc {
  font-size: 0.8rem;
  color: #94a3b8;
  margin: 0 0 0.8rem 0;
  line-height: 1.3;
}

/* Sliders */
.sliders-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 0.6rem;
  margin-bottom: 0.8rem;
}

.slider-group {
  display: flex;
  flex-direction: column;
  gap: 0.15rem;
}

.slider-group label {
  font-size: 0.75rem;
  color: #cbd5e1;
  display: flex;
  justify-content: space-between;
}

.v {
  color: #00e5ff;
  font-family: monospace;
  font-weight: bold;
}

input[type="range"] {
  width: 100%;
  accent-color: #00e5ff;
  margin: 0;
  height: 4px;
}

/* Stats */
.stats-board {
  display: flex;
  gap: 1rem;
  margin-bottom: 0.8rem;
}

.stat-card {
  flex: 1;
  padding: 0.6rem;
  border-radius: 6px;
  background: rgba(255,255,255,0.03);
  border: 1px solid rgba(255,255,255,0.05);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
}

.stat-card.standard {
  border-top: 3px solid #ff6b6b;
}

.stat-card.efficient {
  border-top: 3px solid #00e5ff;
  background: rgba(0, 229, 255, 0.05);
}

.sc-title {
  font-size: 0.65rem;
  text-transform: uppercase;
  color: #94a3b8;
  letter-spacing: 0.05em;
  margin-bottom: 0.2rem;
}

.sc-val {
  font-size: 1.5rem;
  font-weight: 700;
  font-family: monospace;
  color: #fff;
  margin-bottom: 0.1rem;
}

.stat-card.efficient .sc-val {
  color: #00e5ff;
}

.sc-label {
  font-size: 0.6rem;
  color: #64748b;
}

/* Savings Meter */
.savings-meter {
  margin-top: auto;
}

.sm-header {
  display: flex;
  justify-content: space-between;
  font-size: 0.8rem;
  color: #e2e8f0;
  margin-bottom: 0.3rem;
}

.sm-percent {
  color: #00e5ff;
  font-weight: bold;
  font-family: monospace;
}

.sm-track {
  height: 6px;
  background: rgba(255,255,255,0.1);
  border-radius: 3px;
  overflow: hidden;
  margin-bottom: 0.3rem;
}

.sm-fill {
  height: 100%;
  background: linear-gradient(90deg, #00e5ff, #a78bfa);
  border-radius: 3px;
  transition: width 0.3s ease;
}

.sm-formula {
  font-size: 0.7rem;
  color: #64748b;
  text-align: right;
  font-family: monospace;
}

/* Info Boxes for other panels */
.info-box {
  background: rgba(255,255,255,0.03);
  border: 1px solid rgba(255,255,255,0.08);
  border-radius: 8px;
  padding: 1rem;
  margin-top: 0.5rem;
}

.info-box h4 {
  margin: 0 0 0.5rem 0;
  color: #e2e8f0;
  font-size: 0.9rem;
}

.info-box p {
  margin: 0 0 0.5rem 0;
  color: #94a3b8;
  font-size: 0.8rem;
  line-height: 1.5;
}

/* FC Layer Animation */
.animated-softmax {
  display: flex;
  flex-direction: column;
  gap: 0.6rem;
  margin-top: 0.5rem;
  background: rgba(0,0,0,0.2);
  padding: 1rem;
  border-radius: 8px;
  border: 1px solid rgba(255,255,255,0.05);
}

.class-row {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.class-name {
  width: 85px;
  font-size: 0.8rem;
  color: #e2e8f0;
  text-align: right;
}

.score-bar-bg {
  flex: 1;
  height: 10px;
  background: rgba(255,255,255,0.05);
  border-radius: 5px;
  overflow: hidden;
}

.score-bar-fill {
  height: 100%;
  border-radius: 5px;
  transition: width 0.6s cubic-bezier(0.4, 0, 0.2, 1);
}

.prob-text {
  width: 50px;
  font-size: 0.8rem;
  font-family: monospace;
  color: #cbd5e1;
  text-align: right;
}

.prediction-box {
  margin-top: 1rem;
  padding: 0.8rem;
  border-radius: 6px;
  background: rgba(255,255,255,0.05);
  text-align: center;
  font-size: 0.95rem;
  border: 1px solid rgba(255,255,255,0.1);
  transition: color 0.6s ease;
}

/* Transitions */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.2s ease, transform 0.2s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
  transform: translateY(10px);
}
</style>
