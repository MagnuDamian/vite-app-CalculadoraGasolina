<script setup lang="ts">
import galonesGasolina from './components/galonesGasolina.vue'
</script>

<template>
  <div class="app-container">
    <galonesGasolina />
  </div>
</template>

<style scoped>
.app-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 2rem;
  background-color: #0f0f11;
  min-height: 100vh;
  color: #ffffff;
}
</style>
