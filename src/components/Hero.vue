<template>
  <section class="hero">
    <div class="container">
      <div class="hero-content">
        <div>
          <div class="hero-badge">🚀 Más de 500 recursos digitales</div>
          <h1>
            Potencia tu trabajo con <em>activos digitales</em> de primera clase
          </h1>
          <p>
            Plantillas, UI kits, cursos y herramientas premium diseñadas para
            diseñadores, desarrolladores y creativos modernos.
          </p>
          <div class="hero-buttons">
            <button class="btn-primary" @click="scrollTo('productos')">Explorar productos</button>
            <button class="btn-outline" @click="scrollTo('contacto')">Contáctanos</button>
          </div>
        </div>
        <div class="hero-visual">
          <div class="hero-card-mock">
            <div class="mock-tag">⭐ Más vendido</div>
            <div class="mock-title">UI Kit Pro — Dashboard</div>
            <div class="mock-price">$29 <span>$79</span></div>
            <div class="mock-bar"><div class="mock-bar-fill"></div></div>
            <div class="mock-meta">68 unidades vendidas de 100</div>
            <button class="mock-btn">Comprar ahora →</button>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const scrollTo = (id) => {
  document.getElementById(id)?.scrollIntoView({ behavior: 'smooth' });
};
</script>
