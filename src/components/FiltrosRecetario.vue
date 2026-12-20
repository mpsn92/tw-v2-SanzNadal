<script setup>
defineProps({
  busqueda: String,
  categoriaActiva: String,
  categorias: Array,
  dificultad: String,
  soloFavoritas: Boolean,
  numFavoritas: Number,
});
const emit = defineEmits([
  "update:busqueda",
  "update:categoriaActiva",
  "update:dificultad",
  "update:soloFavoritas",
  "abrir-lista-compra",
]);
</script>

<template>
  <section
    class="bg-white rounded-2xl shadow-sm border border-gray-200 p-4 mb-6 space-y-4"
  >
    <div class="grid grid-cols-1 md:grid-cols-3 gap-3">
      <!-- Buscador -->
      <div class="md:col-span-2">
        <label
          for="buscar"
          class="block text-xs font-bold uppercase tracking-wide text-gray-500 mb-1"
        >
          Buscar por nombre o ingrediente
        </label>
        <input
          id="buscar"
          type="text"
          :value="busqueda"
          @input="emit('update:busqueda', $event.target.value)"
          placeholder="Ej. pollo, aguacate, tortilla..."
          class="w-full border border-gray-300 rounded-xl px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-400"
        />
      </div>

      <!-- Dificultad -->
      <div>
        <label
          for="dificultad"
          class="block text-xs font-bold uppercase tracking-wide text-gray-500 mb-1"
        >
          Dificultad
        </label>
        <select
          id="dificultad"
          :value="dificultad"
          @change="emit('update:dificultad', $event.target.value)"
          class="w-full border border-gray-300 rounded-xl px-3 py-2 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-indigo-400"
        >
          <option value="Todas">Todas</option>
          <option value="Fácil">Fácil</option>
          <option value="Media">Media</option>
          <option value="Difícil">Difícil</option>
        </select>
      </div>
    </div>

    <!-- Chips de categorías y acciones -->
    <div class="flex flex-wrap items-center justify-between gap-3 pt-1">
      <div class="flex flex-wrap gap-2">
        <button
          v-for="cat in categorias"
          :key="cat"
          @click="emit('update:categoriaActiva', cat)"
          class="px-3 py-1.5 rounded-full text-xs font-bold transition-colors duration-200 focus:outline-none focus:ring-2 focus:ring-indigo-400"
          :class="
            categoriaActiva === cat
              ? 'bg-indigo-600 text-white shadow'
              : 'bg-gray-100 text-gray-600 hover:bg-gray-200'
          "
        >
          {{ cat }}
        </button>
      </div>

      <div class="flex items-center gap-2">
        <label
          class="inline-flex items-center gap-2 text-sm font-semibold text-gray-700 cursor-pointer select-none"
        >
          <input
            type="checkbox"
            :checked="soloFavoritas"
            @change="emit('update:soloFavoritas', $event.target.checked)"
            class="rounded border-gray-300 text-pink-600 focus:ring-pink-500"
          />
          Solo favoritas ({{ numFavoritas }})
        </label>

        <button
          @click="emit('abrir-lista-compra')"
          :disabled="numFavoritas === 0"
          class="px-3 py-1.5 rounded-xl text-xs font-bold bg-emerald-600 text-white hover:bg-emerald-700 disabled:opacity-40 disabled:cursor-not-allowed transition-colors"
        >
          🛒 Lista de la compra
        </button>
      </div>
    </div>
  </section>
</template>
