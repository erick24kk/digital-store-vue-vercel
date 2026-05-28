<template>
  <section class="features" id="caracteristicas">
    <div class="container">
      <div class="section-header">
        <div class="section-tag">Beneficios</div>
        <h2>¿Por qué elegirnos?</h2>
        <p>Compramos a creadores verificados y te garantizamos calidad en cada producto.</p>
      </div>
      <div class="features-grid">
        <div class="feature-card" v-for="f in features" :key="f.title">
          <div class="feature-icon">{{ f.icon }}</div>
          <h3>{{ f.title }}</h3>
          <p>{{ f.desc }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const features = [
  { icon: '🔐', title: 'Licencia de por vida', desc: 'Paga una vez y accede para siempre. Sin suscripciones ni cargos ocultos.' },
  { icon: '📦', title: 'Actualizaciones incluidas', desc: 'Recibe todas las actualizaciones futuras del producto de forma gratuita.' },
  { icon: '💬', title: 'Soporte prioritario', desc: 'Respuesta en menos de 24h de nuestro equipo de expertos.' },
  { icon: '🔄', title: 'Garantía 30 días', desc: 'Si no estás satisfecho, te devolvemos el dinero sin preguntas.' },
];
</script>
