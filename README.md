# TW-V2 · Recetario con filtros y modal

Aplicación web de recetas desarrollada con **Vue 3** (Composition API y `<script setup>`) y **Tailwind CSS v4**. Permite buscar recetas por nombre o ingrediente, filtrar por categoría y dificultad, ver el detalle en un modal propio, marcar favoritas persistentes en `localStorage`, ajustar raciones con recálculo automático de ingredientes y generar una lista de la compra a partir de las favoritas.

**Autor/a:** Mari Paz Sanz Nadal
**Asignatura:** Diseño de interfaces
**Curso:** DAW
**Código del ejercicio:** TW-V2

---

## Tecnologías utilizadas

- [Vue 3](https://vuejs.org/) con Composition API y `<script setup>`.
- [Vite](https://vitejs.dev/) como bundler y servidor de desarrollo.
- [Tailwind CSS v4](https://tailwindcss.com/) integrado mediante el plugin oficial `@tailwindcss/vite`.
- JavaScript moderno: `ref`, `computed`, `watch`, `defineProps`, `defineEmits`, `v-model` y `v-for`.
- `localStorage` para persistencia de recetas favoritas.
- **Sin archivos CSS propios de componentes**: todo el diseño se maqueta con clases de utilidad de Tailwind.

---

## Requisitos previos

- **Node.js** en versión LTS (≥ 18) y **npm** instalados.
- Editor recomendado: Visual Studio Code.
- Git configurado y cuenta en GitHub o GitLab.

---

## Instalación y ejecución

1. Clona el repositorio:

   ```bash
   git clone https://github.com/[tu-usuario]/tw-v2-[apellido].git
   cd tw-v2-[apellido]
   ```

2. Instala las dependencias:

**bash**

```
npm install
```

3. Arranca el servidor de desarrollo:

**bash**

```
npm run dev
```

4. Genera la build de producción:

**bash**

```
npm run build
npm run preview
```

tw-v2-[apellido]/
├── src/
│ ├── components/
│ │ ├── BaseModal.vue
│ │ ├── RecetaCard.vue
│ │ ├── FiltrosRecetario.vue
│ │ ├── DetalleRecetaModal.vue
│ │ └── ListaCompraModal.vue
│ ├── data/
│ │ └── recetas.json
│ ├── App.vue
│ ├── main.js
│ └── style.css # Solo contiene @import "tailwindcss";
├── index.html
├── package.json
├── vite.config.js  
└── README.md
