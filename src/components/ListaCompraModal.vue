<script setup>
import { computed } from "vue";
import BaseModal from "./BaseModal.vue";

const props = defineProps({
  recetasFavoritas: { type: Array, required: true },
});
const emit = defineEmits(["close"]);

const listaAgrupada = computed(() => {
  const mapa = new Map();

  props.recetasFavoritas.forEach((receta) => {
    receta.ingredientes.forEach((ing) => {
      const clave = `${ing.nombre}__${ing.unidad}`;
      if (mapa.has(clave)) {
        mapa.get(clave).cantidad += ing.cantidad;
      } else {
        mapa.set(clave, {
          nombre: ing.nombre,
          cantidad: ing.cantidad,
          unidad: ing.unidad,
        });
      }
    });
  });

  return Array.from(mapa.values()).sort((a, b) =>
    a.nombre.localeCompare(b.nombre),
  );
});
</script>

<template>
  <BaseModal titulo="🛒 Lista de la compra" @close="emit('close')">
    <p class="text-sm text-gray-500 mb-4">
      Ingredientes agregados de tus
      <strong>{{ recetasFavoritas.length }}</strong> recetas favoritas.
    </p>

    <ul class="divide-y divide-gray-100">
      <li
        v-for="(item, index) in listaAgrupada"
        :key="index"
        class="py-2.5 flex justify-between items-center text-sm"
      >
        <span class="text-gray-800 font-medium">{{ item.nombre }}</span>
        <span
          class="font-black text-emerald-700 bg-emerald-50 px-2.5 py-0.5 rounded-full"
        >
          {{ item.cantidad }} {{ item.unidad }}
        </span>
      </li>
    </ul>
  </BaseModal>
</template>
