<script setup>
defineProps({
  receta: { type: Object, required: true },
  esFavorita: { type: Boolean, default: false },
});
const emit = defineEmits(["abrir", "toggle-favorita"]);
</script>

<template>
  <article
    class="bg-white rounded-2xl shadow-sm border border-gray-200 overflow-hidden flex flex-col hover:shadow-md transition-shadow duration-300"
  >
    <div class="relative">
      <img
        :src="receta.imagen"
        :alt="receta.nombre"
        class="w-full h-44 object-cover"
      />
      <button
        @click="emit('toggle-favorita', receta.id)"
        class="absolute top-2 right-2 w-9 h-9 rounded-full flex items-center justify-center shadow transition-transform duration-200 hover:scale-110 focus:outline-none focus:ring-2 focus:ring-pink-400"
        :class="
          esFavorita
            ? 'bg-pink-500 text-white'
            : 'bg-white/90 text-gray-500 hover:text-pink-500'
        "
        :aria-label="esFavorita ? 'Quitar de favoritas' : 'Añadir a favoritas'"
      >
        {{ esFavorita ? "♥" : "♡" }}
      </button>
    </div>

    <div class="p-4 flex flex-col flex-1">
      <div class="flex flex-wrap gap-1.5 mb-2">
        <span
          class="text-xs font-bold bg-indigo-100 text-indigo-700 px-2 py-0.5 rounded-full"
        >
          {{ receta.categoria }}
        </span>
        <span
          class="text-xs font-semibold bg-gray-100 text-gray-600 px-2 py-0.5 rounded-full"
        >
          ⏱ {{ receta.tiempo }} min
        </span>
        <span
          class="text-xs font-semibold px-2 py-0.5 rounded-full"
          :class="{
            'bg-emerald-100 text-emerald-700': receta.dificultad === 'Fácil',
            'bg-amber-100 text-amber-700': receta.dificultad === 'Media',
            'bg-red-100 text-red-700': receta.dificultad === 'Difícil',
          }"
        >
          {{ receta.dificultad }}
        </span>
      </div>

      <h3 class="font-black text-gray-900 text-lg leading-tight mb-3">
        {{ receta.nombre }}
      </h3>

      <button
        @click="emit('abrir', receta)"
        class="mt-auto w-full py-2 px-4 bg-gray-900 text-white text-sm font-bold rounded-xl hover:bg-indigo-600 transition-colors duration-200 focus:outline-none focus:ring-2 focus:ring-indigo-400"
      >
        Ver receta
      </button>
    </div>
  </article>
</template>
