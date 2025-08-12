<template>
  <h1>Halo, Vue 3!</h1>
  <p>Ini proyek pertamaku pakai Vue.</p>
  <BelajarDasar/>
</template>

<script setup>
import BelajarDasar from './components/BelajarDasar.vue';


</script>

<style scoped>
h1 {
  color: #42b983;
  text-align: center;
}

.logo {
  height: 6em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
}

.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}

.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}
</style>
