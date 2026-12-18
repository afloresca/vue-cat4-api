<script setup>
import { ref } from 'vue'


const nightBackground = '#1e1e1e'
const dayBackground = 'white'

// Reactive theme object
const theme = ref({
  accent: '#42b883',
  fontSize: 18,
  background: nightBackground,
  textColor: 'teal'
})

//toggle night/day theme
const toggleNightDay = () => {
  theme.value.textColor = theme.value.textColor === 'teal' ? 'coral' : 'teal'
  theme.value.background = theme.value.background === nightBackground ? dayBackground : nightBackground
}
</script>

<template>
  <div class="card">
    <p class="message">Exercise 3 - Testing dynamic theme!</p>
    <button @click="toggleNightDay">Toggle Night/Day</button>
  </div>
</template>

<style scoped>
/* Now we are going to use the dynamic theme variables using v-bind */
.card{
  flex: 1;
  background: v-bind('theme.background');

}
.message {
  color: v-bind('theme.textColor');
  font-size: v-bind('theme.fontSize + "px"');
}

button {
  background-color: v-bind('theme.accent');
  color: white;
  border: none;
  padding: 8px 16px;
  cursor: pointer;
}
</style>