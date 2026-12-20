<script setup>
import { ref, computed, watch } from "vue";
import recetasData from "./data/recetas.json";
import FiltrosRecetario from "./components/FiltrosRecetario.vue";
import RecetaCard from "./components/RecetaCard.vue";
import DetalleRecetaModal from "./components/DetalleRecetaModal.vue";
import ListaCompraModal from "./components/ListaCompraModal.vue";

const recetas = ref(recetasData);

// Estado de filtros
const busqueda = ref("");
const categoriaActiva = ref("Todas");
const dificultad = ref("Todas");
const soloFavoritas = ref(false);

// Estado de modales
const recetaSeleccionada = ref(null);
const mostrarListaCompra = ref(false);

// Favoritas con persistencia en localStorage (ampliación)
const favoritas = ref(
  JSON.parse(localStorage.getItem("favoritas_tw_v2") || "[]"),
);

watch(
  favoritas,
  (nuevas) => {
    localStorage.setItem("favoritas_tw_v2", JSON.stringify(nuevas));
  },
  { deep: true },
);

// Categorías únicas derivadas
const categorias = computed(() => {
  const unicas = [...new Set(recetas.value.map((r) => r.categoria))];
  return ["Todas", ...unicas.sort()];
});

// Filtrado con computed
const recetasFiltradas = computed(() => {
  const texto = busqueda.value.trim().toLowerCase();

  return recetas.value.filter((receta) => {
    // 1. Buscador por nombre o ingrediente
    if (texto) {
      const coincideNombre = receta.nombre.toLowerCase().includes(texto);
      const coincideIngrediente = receta.ingredientes.some((ing) =>
        ing.nombre.toLowerCase().includes(texto),
      );
      if (!coincideNombre && !coincideIngrediente) return false;
    }

    // 2. Categoría
    if (
      categoriaActiva.value !== "Todas" &&
      receta.categoria !== categoriaActiva.value
    ) {
      return false;
    }

    // 3. Dificultad
    if (
      dificultad.value !== "Todas" &&
      receta.dificultad !== dificultad.value
    ) {
      return false;
    }

    // 4. Solo favoritas
    if (soloFavoritas.value && !favoritas.value.includes(receta.id)) {
      return false;
    }

    return true;
  });
});

// Recetas favoritas completas (para la lista de la compra)
const recetasFavoritasCompletas = computed(() =>
  recetas.value.filter((r) => favoritas.value.includes(r.id)),
);

// Acciones
const toggleFavorita = (id) => {
  if (favoritas.value.includes(id)) {
    favoritas.value = favoritas.value.filter((fId) => fId !== id);
  } else {
    favoritas.value = [...favoritas.value, id];
  }
};

const abrirDetalle = (receta) => {
  recetaSeleccionada.value = receta;
};

const cerrarDetalle = () => {
  recetaSeleccionada.value = null;
};
</script>

<template>
  <div class="min-h-screen bg-gray-50 text-gray-900">
    <header class="bg-white border-b border-gray-200 py-6 px-4 mb-6">
      <div class="max-w-6xl mx-auto text-center">
        <h1 class="text-3xl sm:text-4xl font-black text-gray-900">
          🍳 Mi Recetario
        </h1>
        <p class="text-gray-500 text-sm mt-1">
          Busca, filtra y guarda tus recetas favoritas. Ajusta raciones
          automáticamente.
        </p>
      </div>
    </header>

    <main class="max-w-6xl mx-auto px-4 pb-12">
      <FiltrosRecetario
        v-model:busqueda="busqueda"
        v-model:categoriaActiva="categoriaActiva"
        v-model:dificultad="dificultad"
        v-model:soloFavoritas="soloFavoritas"
        :categorias="categorias"
        :num-favoritas="favoritas.length"
        @abrir-lista-compra="mostrarListaCompra = true"
      />

      <!-- Sin resultados -->
      <div
        v-if="recetasFiltradas.length === 0"
        class="bg-white border border-gray-200 rounded-2xl p-10 text-center text-gray-500"
      >
        <p class="text-3xl mb-2">🔍</p>
        <p class="font-bold text-gray-700">No hay resultados</p>
        <p class="text-sm mt-1">
          Prueba a cambiar el término de búsqueda o los filtros.
        </p>
      </div>

      <!-- Grid de recetas -->
      <div
        v-else
        class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-5"
      >
        <RecetaCard
          v-for="receta in recetasFiltradas"
          :key="receta.id"
          :receta="receta"
          :es-favorita="favoritas.includes(receta.id)"
          @abrir="abrirDetalle"
          @toggle-favorita="toggleFavorita"
        />
      </div>
    </main>

    <!-- Modal de detalle -->
    <DetalleRecetaModal
      v-if="recetaSeleccionada"
      :receta="recetaSeleccionada"
      :es-favorita="favoritas.includes(recetaSeleccionada.id)"
      @close="cerrarDetalle"
      @toggle-favorita="toggleFavorita"
    />

    <!-- Modal de lista de la compra -->
    <ListaCompraModal
      v-if="mostrarListaCompra"
      :recetas-favoritas="recetasFavoritasCompletas"
      @close="mostrarListaCompra = false"
    />
  </div>
</template>
