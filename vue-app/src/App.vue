<script setup>
import { computed, onMounted, ref, watch } from 'vue'
import FormularioTarea from './components/FormularioTarea.vue'
import ListaTareas from './components/ListaTareas.vue'

const tareas = ref([
  { id: 1, titulo: 'Diseñar vista principal', responsable: 'Ana', prioridad: 'Alta', completada: false },
  { id: 2, titulo: 'Conectar eventos entre componentes', responsable: 'Luis', prioridad: 'Media', completada: false },
])

const siguienteId = ref(3)

const total = computed(() => tareas.value.length)
const completadas = computed(() => tareas.value.filter((tarea) => tarea.completada).length)
const pendientes = computed(() => total.value - completadas.value)
const modoOscuro = ref(false)

onMounted(() => {
  const preferenciaGuardada = localStorage.getItem('modo-oscuro')
  modoOscuro.value = preferenciaGuardada === 'true'
  document.documentElement.setAttribute('data-theme', modoOscuro.value ? 'dark' : 'light')
})

watch(modoOscuro, (valor) => {
  document.documentElement.setAttribute('data-theme', valor ? 'dark' : 'light')
  localStorage.setItem('modo-oscuro', String(valor))
})

function agregarTarea(nuevaTarea) {
  tareas.value.push({
    id: siguienteId.value++,
    ...nuevaTarea,
    completada: false,
  })
}

function toggleCompletada(idTarea) {
  const tarea = tareas.value.find((item) => item.id === idTarea)
  if (!tarea) return
  tarea.completada = !tarea.completada
}

function moverTarea({ idOrigen, idDestino }) {
  const indiceOrigen = tareas.value.findIndex((item) => item.id === idOrigen)
  if (indiceOrigen < 0) return

  const [tareaMovida] = tareas.value.splice(indiceOrigen, 1)

  if (idDestino === null) {
    tareas.value.push(tareaMovida)
    return
  }

  let indiceDestino = tareas.value.findIndex((item) => item.id === idDestino)

  if (indiceDestino < 0) {
    tareas.value.push(tareaMovida)
    return
  }

  tareas.value.splice(indiceDestino, 0, tareaMovida)
}

function eliminarTarea(idTarea) {
  tareas.value = tareas.value.filter((item) => item.id !== idTarea)
}

function toggleModoOscuro() {
  modoOscuro.value = !modoOscuro.value
}
</script>

<template>
  <main class="dashboard" :class="{ 'dashboard--dark': modoOscuro }">
    <header class="dashboard__header">
      <div class="dashboard__header-top">
        <p class="dashboard__eyebrow">Proyecto 2</p>
        <button type="button" class="theme-toggle" @click="toggleModoOscuro">
          {{ modoOscuro ? '☀️ Modo claro' : '🌙 Modo oscuro' }}
        </button>
      </div>
      <h1>Dashboard de Tareas</h1>
      <p class="dashboard__subtitle">Organiza tu flujo con un tablero moderno, claro y lleno de color.</p>
    </header>

    <section class="dashboard__stats">
      <article class="stat-card stat-card--total">
        <h2>Total</h2>
        <p>{{ total }}</p>
      </article>
      <article class="stat-card stat-card--ok">
        <h2>Completadas</h2>
        <p>{{ completadas }}</p>
      </article>
      <article class="stat-card stat-card--pending">
        <h2>Pendientes</h2>
        <p>{{ pendientes }}</p>
      </article>
    </section>

    <FormularioTarea @nueva-tarea="agregarTarea" />
    <ListaTareas
      :tareas="tareas"
      @toggle-completada="toggleCompletada"
      @mover-tarea="moverTarea"
      @eliminar-tarea="eliminarTarea"
    />
  </main>
</template>

<style scoped>
.dashboard {
  width: 100%;
  display: grid;
  gap: 1.25rem;
}

.dashboard__header {
  position: relative;
  overflow: hidden;
  border-radius: 18px;
  padding: 1.2rem 1.25rem;
  background: linear-gradient(135deg, rgba(49, 46, 129, 0.5) 0%, rgba(124, 58, 237, 0.45) 45%, rgba(236, 72, 153, 0.45) 100%), url('/img/secciones/dashboard.jpg');
  background-size: auto 80%;
  background-position: center center;
  background-repeat: no-repeat;
  color: #fff;
}

.dashboard__header-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 0.8rem;
}

.dashboard__eyebrow {
  margin: 0;
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  opacity: 0.9;
}

.dashboard__header h1 {
  margin: 0.2rem 0 0;
  font-size: 1.9rem;
  font-weight: 700;
}

.dashboard__subtitle {
  margin: 0.4rem 0 0;
  font-size: 0.95rem;
  color: rgba(255, 255, 255, 0.92);
}

.theme-toggle {
  border: 1px solid rgba(255, 255, 255, 0.45);
  border-radius: 999px;
  padding: 0.35rem 0.7rem;
  background: rgba(255, 255, 255, 0.18);
  color: #fff;
  font-size: 0.82rem;
  font-weight: 600;
  cursor: pointer;
}

.theme-toggle:hover {
  background: rgba(255, 255, 255, 0.28);
}

.dashboard__stats {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 0.9rem;
}

.stat-card {
  border: 1px solid rgba(255, 255, 255, 0.65);
  border-radius: 14px;
  padding: 0.9rem;
  box-shadow: 0 10px 25px rgba(15, 23, 42, 0.08);
}

.stat-card h2 {
  margin: 0;
  font-size: 0.9rem;
  color: rgba(15, 23, 42, 0.7);
}

.stat-card p {
  margin: 0.3rem 0 0;
  font-size: 1.6rem;
  font-weight: 700;
  color: #0f172a;
}

.stat-card--total {
  background: linear-gradient(145deg, rgba(219, 234, 254, 0.5) 0%, rgba(191, 219, 254, 0.5) 100%), url('/img/secciones/total.jpg');
  background-size: 50% auto;
  background-position: right center;
  background-repeat: no-repeat;
}

.stat-card--ok {
  background: linear-gradient(145deg, rgba(220, 252, 231, 0.5) 0%, rgba(187, 247, 208, 0.5) 100%), url('/img/secciones/completadas.jpg');
  background-size: 50% auto;
  background-position: right center;
  background-repeat: no-repeat;
}

.stat-card--pending {
  background: linear-gradient(145deg, rgba(255, 237, 213, 0.5) 0%, rgba(254, 215, 170, 0.5) 100%), url('/img/secciones/pendientes.jpg');
  background-size: 50% auto;
  background-position: right center;
  background-repeat: no-repeat;
}

.dashboard--dark .dashboard__header {
  background: linear-gradient(135deg, #111827 0%, #312e81 45%, #831843 100%);
}

.dashboard--dark .stat-card {
  border-color: rgba(148, 163, 184, 0.2);
  box-shadow: 0 10px 22px rgba(2, 6, 23, 0.35);
}

.dashboard--dark .stat-card h2,
.dashboard--dark .stat-card p {
  color: #e2e8f0;
}

.dashboard--dark .stat-card--total {
  background: linear-gradient(145deg, #1e3a8a 0%, #1d4ed8 100%);
}

.dashboard--dark .stat-card--ok {
  background: linear-gradient(145deg, #14532d 0%, #15803d 100%);
}

.dashboard--dark .stat-card--pending {
  background: linear-gradient(145deg, #7c2d12 0%, #c2410c 100%);
}

@media (max-width: 720px) {
  .dashboard__header {
    padding: 1rem;
  }

  .dashboard__header-top {
    align-items: flex-start;
    flex-direction: column;
  }

  .dashboard__header h1 {
    font-size: 1.55rem;
  }

  .dashboard__stats {
    grid-template-columns: 1fr;
  }
}
</style>
