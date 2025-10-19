<script setup lang="ts">
import { ref } from "vue";

const features = ref([
  "⚡️ Vite - Lightning fast build tool",
  "🎨 Vue 3 - Progressive JavaScript framework",
  "📘 TypeScript - Type-safe development",
  "🛣️ Vue Router - Official routing solution",
]);
</script>

<template>
  <div class="about">
    <h1>ℹ️ About Page</h1>
    <p>This project includes amazing features:</p>

    <ul class="features">
      <li v-for="feature in features" :key="feature">
        {{ feature }}
      </li>
    </ul>

    <div class="info-card">
      <h2>Getting Started</h2>
      <p>Run <code>npm install</code> to install dependencies</p>
      <p>Run <code>npm run dev</code> to start the development server</p>
    </div>
  </div>
</template>

<style scoped>
.about {
  padding: 2rem;
}

h1 {
  font-size: 3rem;
  margin-bottom: 1rem;
  color: #35495e;
}

h2 {
  font-size: 1.5rem;
  margin-bottom: 1rem;
  color: #42b883;
}

p {
  font-size: 1.2rem;
  margin-bottom: 1.5rem;
}

.features {
  list-style: none;
  padding: 0;
  margin: 2rem 0;
}

.features li {
  font-size: 1.2rem;
  padding: 1rem;
  margin: 0.5rem 0;
  background: #f5f5f5;
  border-radius: 8px;
  transition: all 0.3s;
}

.features li:hover {
  background: #42b883;
  color: white;
  transform: translateX(10px);
}

.info-card {
  background: #f9f9f9;
  padding: 2rem;
  border-radius: 12px;
  margin-top: 2rem;
  border-left: 4px solid #42b883;
}

.info-card p {
  font-size: 1rem;
  margin: 0.5rem 0;
}

code {
  background: #35495e;
  color: #42b883;
  padding: 0.25rem 0.5rem;
  border-radius: 4px;
  font-family: "Courier New", monospace;
}

@media (prefers-color-scheme: dark) {
  .features li {
    background: #2a2a2a;
  }

  .info-card {
    background: #2a2a2a;
  }
}
</style>
