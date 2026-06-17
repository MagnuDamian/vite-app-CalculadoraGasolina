<script setup>
import { ref } from 'vue'

const fechaNacimiento = ref('')
const resultado = ref(null)
const error = ref(false)

const calcularEdad = () => {
  error.value = false
  if (!fechaNacimiento.value) {
    error.value = true
    resultado.value = null
    return
  }

  const nac = new Date(fechaNacimiento.value)
  const hoy = new Date()

  let anios = hoy.getFullYear() - nac.getFullYear()
  if (
    hoy.getMonth() < nac.getMonth() ||
    (hoy.getMonth() === nac.getMonth() && hoy.getDate() < nac.getDate())
  ) anios--

  const meses = Math.floor((hoy - nac) / (1000 * 60 * 60 * 24 * 30.44))
  const dias  = Math.floor((hoy - nac) / (1000 * 60 * 60 * 24))

  resultado.value = { anios, meses, dias }
}
</script>

<template>
  <div class="wrap">
    <div class="card">
      <div class="rgb-bar" />
      <div class="card-body">

        <div class="card-head">
          <div class="icon-wrap">🗓️</div>
          <div>
            <p class="card-title">Calculadora de edad</p>
            <p class="card-sub">Ingresa tu fecha de nacimiento</p>
          </div>
        </div>

        <label class="field-label" for="fecha">Fecha de nacimiento</label>
        <input class="date-input" id="fecha" type="date" v-model="fechaNacimiento" />
        <span v-if="error" class="error-msg">Por favor selecciona una fecha válida.</span>

        <button class="btn" @click="calcularEdad">✦ Calcular mi edad</button>

        <div v-if="resultado" class="result-area">
          <div class="divider" />
          <div class="result-inner">
            <p class="result-label">Tu edad</p>
            <p class="result-num">{{ resultado.anios }}</p>
            <p class="result-suffix">años cumplidos</p>
            <div class="result-accent" />
          </div>
          <div class="stats-row">
            <div class="stat-pill">
              <div class="stat-val">{{ resultado.meses.toLocaleString() }}</div>
              <div class="stat-lbl">meses totales</div>
            </div>
            <div class="stat-pill">
              <div class="stat-val">{{ resultado.dias.toLocaleString() }}</div>
              <div class="stat-lbl">días totales</div>
            </div>
          </div>
        </div>

      </div>
    </div>
  </div>
</template>

<style scoped>
@keyframes rgbSlide {
  0%   { background-position: 0% 50%; }
  50%  { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(10px); }
  to   { opacity: 1; transform: translateY(0); }
}
@keyframes pulse {
  0%, 100% { transform: scale(1); }
  50%       { transform: scale(1.04); }
}

.wrap {
  display: flex;
  justify-content: center;
  padding: 2rem 1rem;
  min-height: 100vh;
  background: #0f0f11;
}
.card {
  width: 100%;
  max-width: 380px;
  background: #18181b;
  border-radius: 20px;
  border: 1px solid #2a2a2e;
  overflow: hidden;
  height: fit-content;
}
.rgb-bar {
  height: 4px;
  background: linear-gradient(90deg, #ff0080, #ff8c00, #ffe000, #00ff88, #00cfff, #7b2fff, #ff0080);
  background-size: 300% 100%;
  animation: rgbSlide 4s linear infinite;
}
.card-body { padding: 1.75rem 1.75rem 2rem; }
.card-head { display: flex; align-items: center; gap: 12px; margin-bottom: 1.75rem; }
.icon-wrap {
  width: 44px; height: 44px;
  border-radius: 12px;
  display: flex; align-items: center; justify-content: center;
  font-size: 20px;
  background: #7b2fff22;
  border: 1px solid #7b2fff33;
}
.card-title  { font-size: 18px; font-weight: 600; color: #fff; margin: 0; }
.card-sub    { font-size: 12px; color: #888; margin: 2px 0 0; }
.field-label {
  display: block; font-size: 12px; font-weight: 500;
  color: #888; text-transform: uppercase; letter-spacing: .05em; margin-bottom: 8px;
}
.date-input {
  width: 100%; padding: 10px 14px; font-size: 15px;
  background: #222226; border: 1px solid #333;
  border-radius: 10px; color: #fff; box-sizing: border-box; outline: none;
  transition: border-color .2s, box-shadow .2s;
}
.date-input:focus { border-color: #7b2fff88; box-shadow: 0 0 0 3px #7b2fff18; }
.error-msg { display: block; font-size: 12px; color: #ff4d6d; margin-top: 6px; }
.btn {
  margin-top: 1.25rem; width: 100%; padding: 11px;
  font-size: 14px; font-weight: 600; border: none; border-radius: 10px;
  cursor: pointer; color: #fff;
  background: linear-gradient(90deg, #7b2fff, #00cfff, #ff0080, #7b2fff);
  background-size: 300% 100%;
  animation: rgbSlide 5s linear infinite;
  transition: opacity .15s, transform .1s;
}
.btn:hover  { opacity: .9; }
.btn:active { transform: scale(.98); }
.divider { height: 1px; background: #2a2a2e; margin: 1.5rem 0; }
.result-area { animation: fadeUp .35s ease; }
.result-inner {
  border-radius: 14px; padding: 1.25rem;
  background: #222226; text-align: center; position: relative; overflow: hidden;
}
.result-accent {
  position: absolute; bottom: 0; left: 0; right: 0; height: 3px;
  background: linear-gradient(90deg, #ff0080, #ff8c00, #ffe000, #00ff88, #00cfff, #7b2fff, #ff0080);
  background-size: 300% 100%;
  animation: rgbSlide 4s linear infinite;
}
.result-label { font-size: 12px; color: #888; letter-spacing: .05em; text-transform: uppercase; margin: 0 0 8px; }
.result-num {
  font-size: 64px; font-weight: 700; line-height: 1; margin: 0;
  background: linear-gradient(90deg, #7b2fff, #00cfff);
  -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text;
  animation: pulse 2.5s ease-in-out infinite;
}
.result-suffix { font-size: 16px; color: #888; margin: 8px 0 0; }
.stats-row { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-top: 12px; }
.stat-pill { background: #222226; border: 1px solid #2a2a2e; border-radius: 10px; padding: 10px 12px; text-align: center; }
.stat-val  { font-size: 18px; font-weight: 600; color: #fff; }
.stat-lbl  { font-size: 11px; color: #666; margin-top: 2px; }
</style>