<template>
  <div>
    <h2>{{ judul }}</h2>

    <input v-model="nama" placeholder="Ketik nama kamu" /><br>
    <button @click="tambahKlik">Klik saya: {{ hitung }}</button>

    <!-- v-if -->
    <p v-if="nama.trim()">Halo, {{ nama }}!</p>
    <p v-else>Silakan isi nama kamu dulu.</p>

    <!-- Tambah Hobi -->
    <h3>Hobi kamu:</h3>
    <ul>
      <li v-for="(hobi, index) in hobbies" :key="index">{{ index + 1 }}. {{ hobi }}</li>
    </ul>
    <input v-model="hobiBaru" @keyup.enter="tambahHobi" placeholder="Tambah hobi..."/> <br>
    <button @click="tambahHobi">Tambah Hobi</button>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const judul = 'Gabungan Data Binding, Event, v-if & v-for'
const nama = ref('')
const hitung = ref(0)

function tambahKlik() {
  hitung.value++
}

// Tambah Hobi
const hobbies = ref([])
const hobiBaru = ref('')

function tambahHobi() {
  if (hobiBaru.value.trim()) {
    hobbies.value.push(hobiBaru.value)
    hobiBaru.value = ''
  }
}
</script>

<style scoped>
h2 {
  color: #333;
  margin-bottom: 10px;
}
button {
  margin-top: 10px;
}
li {
  list-style: none;
}
</style>
