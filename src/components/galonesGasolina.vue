<script setup lang="ts">
import { ref, computed } from 'vue'

const galones = ref<number | ''>('')
const PRECIO = 3.31

const totalDolares = computed(() => {
  if (galones.value === '' || galones.value <= 0) return '0.00'
  return (galones.value * PRECIO).toFixed(2)
})
</script>

<template>
  <div>
    <h2>Calculadora de Gasolina los MagnuJuda´s</h2>
    <p>Precio por galón: $3.31</p>
    
    <div>
      <label for="galones">Galones de gasolina: </label>
      <input 
        id="galones" 
        type="number" 
        v-model.number="galones" 
        placeholder="0" 
        min="0"
      />
    </div>
    
    <div style="margin-top: 12px;">
      <span>Costo Total: </span>
      <strong>${{ totalDolares }}</strong>
    </div>
  </div>
</template>
