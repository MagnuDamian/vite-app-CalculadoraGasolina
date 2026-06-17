<script setup lang="ts">
import { ref } from 'vue'
    //const messague = ref ('hola magnujuda')
    const messague = ref('')
</script>

<template>
    <div id="center">
        <input type="text" v-model="messague" paceholder="escrie algo..."/>
        <h1>uncomponente</h1>   
        <p>{{ messague }}</p>  
    </div>      
</template>