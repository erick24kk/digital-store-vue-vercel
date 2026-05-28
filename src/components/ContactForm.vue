<template>
  <section class="contact" id="contacto">
    <div class="container">
      <div class="contact-inner">
        <div class="contact-info">
          <div class="section-tag">Contacto</div>
          <h2>¿Tienes alguna pregunta?</h2>
          <p>Estamos aquí para ayudarte a encontrar el producto digital perfecto. Escríbenos y te responderemos en menos de 24 horas.</p>
          <div class="contact-detail">
            <div class="contact-icon">📧</div>
            <div><strong>Email</strong><br />hola@pixelvault.io</div>
          </div>
          <div class="contact-detail">
            <div class="contact-icon">💬</div>
            <div><strong>Chat en vivo</strong><br />Lunes a Viernes, 9am–6pm</div>
          </div>
          <div class="contact-detail">
            <div class="contact-icon">🌎</div>
            <div><strong>Soporte global</strong><br />Español, Inglés, Portugués</div>
          </div>
        </div>

        <div class="form-card">
          <form @submit.prevent="handleSubmit" novalidate>
            <div class="form-row">
              <div class="form-group">
                <label for="nombre">Nombre completo *</label>
                <input id="nombre" v-model="form.nombre" type="text" placeholder="Juan Pérez"
                  :class="{ error: errors.nombre }" @input="clearError('nombre')" />
                <span v-if="errors.nombre" class="field-error">{{ errors.nombre }}</span>
              </div>
              <div class="form-group">
                <label for="email">Correo electrónico *</label>
                <input id="email" v-model="form.email" type="email" placeholder="juan@email.com"
                  :class="{ error: errors.email }" @input="clearError('email')" />
                <span v-if="errors.email" class="field-error">{{ errors.email }}</span>
              </div>
            </div>

            <div class="form-group">
              <label for="producto">Producto de interés *</label>
              <select id="producto" v-model="form.producto" :class="{ error: errors.producto }" @change="clearError('producto')">
                <option value="">— Selecciona un producto —</option>
                <option value="dashboard">Dashboard Pro Kit</option>
                <option value="saas">SaaS Landing Template</option>
                <option value="curso">React Avanzado 2025</option>
                <option value="iconos">Stroke Icons 3K</option>
                <option value="cli">Dev Toolkit CLI</option>
                <option value="color">Color System Pro</option>
                <option value="otro">Otro / Consulta general</option>
              </select>
              <span v-if="errors.producto" class="field-error">{{ errors.producto }}</span>
            </div>

            <div class="form-group">
              <label for="mensaje">Mensaje *</label>
              <textarea id="mensaje" v-model="form.mensaje" placeholder="Cuéntanos en qué podemos ayudarte..."
                :class="{ error: errors.mensaje }" @input="clearError('mensaje')"></textarea>
              <span v-if="errors.mensaje" class="field-error">{{ errors.mensaje }}</span>
            </div>

            <button class="submit-btn" type="submit" :disabled="loading">
              {{ loading ? 'Enviando...' : 'Enviar mensaje →' }}
            </button>

            <div v-if="submitted" class="success-msg">
              ✅ ¡Mensaje enviado con éxito! Te responderemos pronto.
            </div>
          </form>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { reactive, ref } from 'vue';

const form = reactive({ nombre: '', email: '', producto: '', mensaje: '' });
const errors = reactive({ nombre: '', email: '', producto: '', mensaje: '' });
const loading = ref(false);
const submitted = ref(false);

const clearError = (field) => { errors[field] = ''; };

const validate = () => {
  let valid = true;
  errors.nombre = '';
  errors.email = '';
  errors.producto = '';
  errors.mensaje = '';

  if (!form.nombre.trim() || form.nombre.trim().length < 2) {
    errors.nombre = 'El nombre debe tener al menos 2 caracteres.';
    valid = false;
  }
  if (!form.email.trim() || !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email)) {
    errors.email = 'Ingresa un correo electrónico válido.';
    valid = false;
  }
  if (!form.producto) {
    errors.producto = 'Selecciona un producto de tu interés.';
    valid = false;
  }
  if (!form.mensaje.trim() || form.mensaje.trim().length < 10) {
    errors.mensaje = 'El mensaje debe tener al menos 10 caracteres.';
    valid = false;
  }
  return valid;
};

const handleSubmit = () => {
  if (!validate()) return;
  loading.value = true;
  setTimeout(() => {
    loading.value = false;
    submitted.value = true;
    form.nombre = '';
    form.email = '';
    form.producto = '';
    form.mensaje = '';
  }, 1200);
};
</script>
