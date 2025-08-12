<template>
  <div>
    <h2>Latihan Dasar Vue 3</h2>

    <!-- v-model -->
    <input v-model="nama" placeholder="Ketik nama kamu" />
    <p>Halo, {{ nama }}</p>

    <!-- v-if / v-else -->
    <p v-if="nama">Senang bertemu denganmu, {{ nama }}!</p>
    <p v-else>Silakan ketik nama dulu ya...</p>

    <!-- v-for -->
    <ul>
      <li v-for="(item, index) in daftarHobi" :key="index">
        {{ index + 1 }}. {{ item }}
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const nama = ref('')
const daftarHobi = ['Membaca', 'Menulis', 'Ngoding']
</script>

<style scoped>
input {
  padding: 8px;
  margin-bottom: 12px;
  display: block;
}
</style>
