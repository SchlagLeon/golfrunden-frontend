<script setup lang="ts">
import { ref, onMounted } from 'vue'

interface Round {
  roundId: number
  date: string
  courseName: string
  note: string
}

const baseUrl = import.meta.env.VITE_BACKEND_BASE_URL
const rounds = ref<Round[]>([])

const date = ref('')
const courseName = ref('')
const note = ref('')

function loadRounds() {
  const endpoint = baseUrl + '/api/rounds'
  const requestOptions: RequestInit = {
    method: 'GET',
    redirect: 'follow',
  }
  fetch(endpoint, requestOptions)
    .then((response) => response.json())
    .then((result: Round[]) => {
      rounds.value = result
    })
    .catch((error) => console.log('error', error))
}

function saveRound() {
  const endpoint = baseUrl + '/api/rounds'
  const newRound = {
    date: date.value,
    courseName: courseName.value,
    note: note.value,
  }
  const requestOptions: RequestInit = {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(newRound),
  }
  fetch(endpoint, requestOptions)
    .then((response) => response.json())
    .then(() => {
      date.value = ''
      courseName.value = ''
      note.value = ''
      loadRounds()
    })
    .catch((error) => console.log('error', error))
}

onMounted(loadRounds)
</script>

<template>
  <h2>Neue Runde</h2>
  <form @submit.prevent="saveRound">
    <input type="date" v-model="date" required />
    <input type="text" v-model="courseName" placeholder="Golfplatz" required />
    <input type="text" v-model="note" placeholder="Notiz" />
    <button type="submit">Speichern</button>
  </form>

  <h2>Meine Runden</h2>
  <ul>
    <li v-for="round in rounds" :key="round.roundId">
      {{ round.date }}: {{ round.courseName }} ({{ round.note }})
    </li>
  </ul>
</template>
