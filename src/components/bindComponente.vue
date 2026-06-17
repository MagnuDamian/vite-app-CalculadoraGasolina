<script setup>
import { ref } from 'vue'

const messague = ref('hola mundo')

const count = ref(0)

function increment() {
    count.value++
}
</script>

<template>
    <div id="center">
        <h1>{{ messague }}</h1>
        <button @click="increment">contar</button>
        <p>
            El contador es:
            {{ count }}
        </p>
    </div>
</template>

<style scoped>
#center {
    color: blue;
}

button {
    background-color: green;
    color: white;
}
</style>