<template>
  <nav class="navbar">
    <div class="container">
      <div class="navbar-inner">
        <a href="#" class="logo">pixel<span>vault</span></a>
        <ul class="nav-links">
          <li><a href="#productos" @click.prevent="scrollTo('productos')">Productos</a></li>
          <li><a href="#caracteristicas" @click.prevent="scrollTo('caracteristicas')">Características</a></li>
          <li><a href="#contacto" @click.prevent="scrollTo('contacto')">Contacto</a></li>
        </ul>
        <button class="nav-cta" @click="scrollTo('productos')">Ver catálogo</button>
      </div>
    </div>
  </nav>
</template>

<script setup>
const scrollTo = (id) => {
  document.getElementById(id)?.scrollIntoView({ behavior: 'smooth' });
};
</script>
