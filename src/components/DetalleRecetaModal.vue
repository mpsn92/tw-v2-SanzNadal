<script setup>
import { ref, computed, watch } from "vue";
import BaseModal from "./BaseModal.vue";

const props = defineProps({
  receta: { type: Object, required: true },
  esFavorita: { type: Boolean, default: false },
});
const emit = defineEmits(["close", "toggle-favorita"]);

const raciones = ref(props.receta.racionesBase);

watch(
  () => props.receta,
  (nueva) => {
    raciones.value = nueva.racionesBase;
  },
);

const factor = computed(() => raciones.value / props.receta.racionesBase);

const formatearCantidad = (cantidad) => {
  const resultado = cantidad * factor.value;
  return Number.isInteger(resultado) ? resultado : resultado.toFixed(1);
};
</script>

<template>
  <BaseModal :titulo="receta.nombre" @close="emit('close')">
    <img
      :src="receta.imagen"
      :alt="receta.nombre"
      class="w-full h-56 object-cover rounded-xl mb-4"
    />

    <div class="flex flex-wrap items-center justify-between gap-3 mb-4">
      <div class="flex flex-wrap gap-2">
        <span
          class="text-xs font-bold bg-indigo-100 text-indigo-700 px-2.5 py-1 rounded-full"
        >
          {{ receta.categoria }}
        </span>
        <span
          class="text-xs font-semibold bg-gray-100 text-gray-600 px-2.5 py-1 rounded-full"
        >
          ⏱ {{ receta.tiempo }} min
        </span>
        <span
          class="text-xs font-semibold bg-amber-100 text-amber-700 px-2.5 py-1 rounded-full"
        >
          {{ receta.dificultad }}
        </span>
      </div>

      <button
        @click="emit('toggle-favorita', receta.id)"
        class="px-3 py-1.5 rounded-full text-xs font-bold transition-colors"
        :class="
          esFavorita
            ? 'bg-pink-500 text-white'
            : 'bg-gray-100 text-gray-700 hover:bg-pink-100'
        "
      >
        {{ esFavorita ? "♥ En favoritas" : "♡ Añadir a favoritas" }}
      </button>
    </div>

    <!-- Selector de raciones -->
    <div
      class="flex items-center justify-between bg-gray-50 border border-gray-200 rounded-xl p-3 mb-5"
    >
      <span class="text-sm font-bold text-gray-700">Raciones:</span>
      <div class="flex items-center gap-3">
        <button
          @click="raciones = Math.max(1, raciones - 1)"
          class="w-8 h-8 rounded-lg bg-white border border-gray-300 font-black text-gray-700 hover:bg-gray-100 focus:outline-none focus:ring-2 focus:ring-indigo-400"
        >
          -
        </button>
        <span class="font-black text-lg w-6 text-center">{{ raciones }}</span>
        <button
          @click="raciones++"
          class="w-8 h-8 rounded-lg bg-white border border-gray-300 font-black text-gray-700 hover:bg-gray-100 focus:outline-none focus:ring-2 focus:ring-indigo-400"
        >
          +
        </button>
      </div>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
      <!-- Ingredientes escalados -->
      <div>
        <h4 class="font-black text-gray-900 mb-2">Ingredientes</h4>
        <ul class="space-y-2">
          <li
            v-for="(ing, i) in receta.ingredientes"
            :key="i"
            class="flex justify-between text-sm border-b border-gray-100 pb-1"
          >
            <span class="text-gray-700">{{ ing.nombre }}</span>
            <span class="font-bold text-indigo-700">
              {{ formatearCantidad(ing.cantidad) }} {{ ing.unidad }}
            </span>
          </li>
        </ul>
      </div>

      <!-- Pasos -->
      <div>
        <h4 class="font-black text-gray-900 mb-2">Elaboración</h4>
        <ol class="space-y-3">
          <li
            v-for="(paso, i) in receta.pasos"
            :key="i"
            class="flex gap-3 text-sm text-gray-700"
          >
            <span
              class="shrink-0 w-6 h-6 rounded-full bg-indigo-600 text-white text-xs font-bold flex items-center justify-center"
            >
              {{ i + 1 }}
            </span>
            <span>{{ paso }}</span>
          </li>
        </ol>
      </div>
    </div>
  </BaseModal>
</template>
