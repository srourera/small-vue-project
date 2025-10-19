<script setup lang="ts">
import { ref } from "vue";

const count = ref(0);
</script>

<template>
  <div class="home">
    <h1>🏠 Home Page</h1>
    <p>Welcome to your Vue 3 + TypeScript + Vite project!</p>

    <div class="card">
      <button type="button" @click="count++">Count is: {{ count }}</button>
    </div>

    <p class="description">
      This is the home page. Try clicking the counter button above!
    </p>
  </div>
</template>

<style scoped>
.home {
  padding: 2rem;
}

h1 {
  font-size: 3rem;
  margin-bottom: 1rem;
  color: #42b883;
}

p {
  font-size: 1.2rem;
  margin-bottom: 1.5rem;
}

.card {
  padding: 2rem;
  margin: 2rem 0;
}

button {
  font-size: 1rem;
  padding: 0.75rem 1.5rem;
  background: #42b883;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s;
  font-weight: 600;
}

button:hover {
  background: #35495e;
  transform: scale(1.05);
}

.description {
  color: #888;
  font-size: 1rem;
}
</style>
