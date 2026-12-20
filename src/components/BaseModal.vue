<script setup>
import { onMounted, onUnmounted } from "vue";

defineProps({
  titulo: { type: String, default: "" },
});
const emit = defineEmits(["close"]);

const cerrarConEscape = (e) => {
  if (e.key === "Escape") emit("close");
};

onMounted(() => window.addEventListener("keydown", cerrarConEscape));
onUnmounted(() => window.removeEventListener("keydown", cerrarConEscape));
</script>

<template>
  <Teleport to="body">
    <!-- Fondo oscuro: clic fuera cierra -->
    <div
      class="fixed inset-0 z-50 flex items-center justify-center bg-black/60 p-4 transition-opacity duration-200"
      @click.self="emit('close')"
    >
      <!-- Caja del modal -->
      <div
        class="bg-white w-full max-w-2xl max-h-[90vh] overflow-y-auto rounded-2xl shadow-2xl border border-gray-100 transition-all duration-200"
        role="dialog"
        aria-modal="true"
      >
        <div
          class="flex items-center justify-between px-6 py-4 border-b border-gray-100 sticky top-0 bg-white z-10"
        >
          <h3 class="text-lg sm:text-xl font-black text-gray-900">
            {{ titulo }}
          </h3>
          <button
            @click="emit('close')"
            class="p-1.5 rounded-full text-gray-400 hover:text-gray-700 hover:bg-gray-100 focus:outline-none focus:ring-2 focus:ring-indigo-400 transition-colors"
            aria-label="Cerrar modal"
          >
            ✕
          </button>
        </div>

        <div class="p-6">
          <slot />
        </div>
      </div>
    </div>
  </Teleport>
</template>
