<template>
  <section class="stats">
    <div class="container">
      <div class="stats-grid">
        <div v-for="stat in stats" :key="stat.label">
          <div class="stat-number">{{ stat.number }}</div>
          <div class="stat-label">{{ stat.label }}</div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const stats = [
  { number: '500+', label: 'Productos digitales' },
  { number: '12K+', label: 'Clientes satisfechos' },
  { number: '98%', label: 'Valoración positiva' },
  { number: '24/7', label: 'Soporte disponible' },
];
</script>
