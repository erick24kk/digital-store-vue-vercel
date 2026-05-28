# PixelVault — Vue

Landing page de tienda de productos digitales desarrollada con **Vue 3 + Vite**.

## 🚀 Tecnología
- **Vue 3** con Composition API (`script setup`)
- **Vite** como bundler/dev server
- CSS puro con variables CSS (sin frameworks)
- Directivas Vue: `v-for`, `v-if`, `v-model`, `@click`, `:class`

## 📁 Estructura
```
src/
├── components/
│   ├── Navbar.vue       # Navegación sticky con scroll suave
│   ├── Hero.vue         # Sección principal con CTA
│   ├── Stats.vue        # Barra de estadísticas
│   ├── Products.vue     # Grilla de 6 productos con tarjetas
│   ├── Features.vue     # Sección de beneficios
│   ├── ContactForm.vue  # Formulario con validaciones reactivas
│   └── Footer.vue       # Pie de página con enlaces
├── App.vue              # Componente raíz
├── main.js              # Punto de entrada
└── style.css            # Estilos globales
```

## ▶️ Ejecutar en local
```bash
npm install
npm run dev
```

## 🏗️ Build para producción
```bash
npm run build
```

## ✅ Validaciones del formulario
- Nombre: mínimo 2 caracteres
- Email: formato válido con regex
- Producto: campo obligatorio (select)
- Mensaje: mínimo 10 caracteres
- Reactividad con `reactive()` y `ref()`
- Mensajes de error en tiempo real

## 🌐 Despliegue
Recomendado: Vercel o Netlify
1. Sube el repositorio a GitHub
2. Conecta con Vercel/Netlify
3. Framework preset: Vite
4. Build command: `npm run build`
5. Output directory: `dist`
