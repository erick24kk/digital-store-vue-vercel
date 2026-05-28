<template>
  <section class="products" id="productos">
    <div class="container">
      <div class="section-header">
        <div class="section-tag">Catálogo</div>
        <h2>Productos más populares</h2>
        <p>Recursos digitales de alta calidad para acelerar tu flujo creativo y de desarrollo.</p>
      </div>
      <div class="products-grid">
        <div class="product-card" v-for="product in products" :key="product.name">
          <div class="product-thumb" :style="{ background: product.bg }">
            {{ product.emoji }}
          </div>
          <div class="product-body">
            <div class="product-category">{{ product.category }}</div>
            <div class="product-name">{{ product.name }}</div>
            <p class="product-desc">{{ product.desc }}</p>
            <div class="product-footer">
              <div class="product-price">
                {{ product.price }} <span class="old">{{ product.old }}</span>
              </div>
              <button class="buy-btn">Comprar</button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const products = [
  { emoji: '🎨', bg: '#f0f0ff', category: 'UI Kit', name: 'Dashboard Pro Kit', desc: '120+ componentes listos para usar en Figma y código React.', price: '$29', old: '$79' },
  { emoji: '⚡', bg: '#fff7ed', category: 'Plantilla', name: 'SaaS Landing Template', desc: 'Landing page completa para tu próximo producto SaaS.', price: '$19', old: '$49' },
  { emoji: '📚', bg: '#f0fdf4', category: 'Curso', name: 'React Avanzado 2025', desc: '40h de contenido sobre hooks, patrones y optimización.', price: '$49', old: '$120' },
  { emoji: '🎯', bg: '#fff0f6', category: 'Icono Pack', name: 'Stroke Icons 3K', desc: '3,000 íconos SVG en 6 estilos para cualquier proyecto.', price: '$15', old: '$40' },
  { emoji: '🔧', bg: '#f0f9ff', category: 'Herramienta', name: 'Dev Toolkit CLI', desc: 'Automatiza flujos de trabajo con scripts listos para producción.', price: '$24', old: '$60' },
  { emoji: '🌈', bg: '#fefce8', category: 'Sistema de diseño', name: 'Color System Pro', desc: 'Paletas semánticas con soporte dark mode y variables CSS.', price: '$12', old: '$35' },
];
</script>
