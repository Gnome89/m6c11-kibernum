<script setup>
import { ref } from 'vue'
import TarjetaTarea from './TarjetaTarea.vue'

defineProps({
  tareas: {
    type: Array,
    required: true,
  },
})

const emit = defineEmits(['toggle-completada', 'mover-tarea', 'eliminar-tarea'])

const tareaArrastradaId = ref(null)
const tareaObjetivoId = ref(null)

function iniciarArrastre(idTarea, event) {
  tareaArrastradaId.value = idTarea
  event.dataTransfer.effectAllowed = 'move'
  event.dataTransfer.setData('text/plain', String(idTarea))
}

function sobreTarea(idTarea, event) {
  event.preventDefault()
  event.dataTransfer.dropEffect = 'move'

  if (idTarea !== tareaArrastradaId.value) {
    tareaObjetivoId.value = idTarea
  }
}

function soltarSobreTarea(idDestino, event) {
  event.preventDefault()

  const idOrigen = tareaArrastradaId.value ?? Number(event.dataTransfer.getData('text/plain'))
  if (!idOrigen || idOrigen === idDestino) {
    limpiarArrastre()
    return
  }

  emit('mover-tarea', { idOrigen, idDestino })
  limpiarArrastre()
}

function soltarAlFinal(event) {
  event.preventDefault()

  const idOrigen = tareaArrastradaId.value ?? Number(event.dataTransfer.getData('text/plain'))
  if (!idOrigen) {
    limpiarArrastre()
    return
  }

  emit('mover-tarea', { idOrigen, idDestino: null })
  limpiarArrastre()
}

function limpiarArrastre() {
  tareaArrastradaId.value = null
  tareaObjetivoId.value = null
}
</script>

<template>
  <section class="task-list">
      <h2>Lista de tareas</h2>

      <div v-if="tareas.length" class="task-list__grid">
      <div
        v-for="tarea in tareas"
        :key="tarea.id"
        class="task-item"
        :class="{ 'task-item--drop-target': tareaObjetivoId === tarea.id }"
        draggable="true"
        @dragstart="iniciarArrastre(tarea.id, $event)"
        @dragover="sobreTarea(tarea.id, $event)"
        @drop="soltarSobreTarea(tarea.id, $event)"
        @dragend="limpiarArrastre"
      >
        <TarjetaTarea
          :tarea="tarea"
          @toggle-completada="emit('toggle-completada', $event)"
          @eliminar-tarea="emit('eliminar-tarea', $event)"
        />
      </div>

      <div class="task-list__drop-end" @dragover.prevent @drop="soltarAlFinal">
        Suelta aquí para mover al final
      </div>
      </div>

      <p v-else class="task-list__empty">No hay tareas registradas.</p>
  </section>
</template>

<style scoped>
.task-list {
  border-radius: 18px;
  padding: 1rem;
  background: linear-gradient(135deg, #ffffff 0%, #ecfeff 55%, #e0f2fe 100%);
  border: 1px solid #bae6fd;
  box-shadow: 0 12px 24px rgba(14, 116, 144, 0.08);
}

.task-list h2 {
  margin: 0 0 0.8rem;
  font-size: 1rem;
  font-weight: 700;
  color: #0e7490;
}

.task-list__grid {
  display: grid;
  gap: 0.7rem;
}

.task-item {
  border-radius: 14px;
  cursor: grab;
}

.task-item:active {
  cursor: grabbing;
}

.task-item--drop-target {
  outline: 2px dashed #0ea5e9;
  outline-offset: 4px;
}

.task-list__drop-end {
  border: 2px dashed #7dd3fc;
  border-radius: 12px;
  padding: 0.55rem;
  text-align: center;
  font-size: 0.82rem;
  color: #0369a1;
  background: rgba(224, 242, 254, 0.6);
}

.task-list__empty {
  margin: 0;
  color: #475569;
  font-size: 0.92rem;
}

:global([data-theme='dark']) .task-list {
  background: linear-gradient(135deg, #0f172a 0%, #0c4a6e 55%, #164e63 100%);
  border-color: #155e75;
  box-shadow: 0 12px 24px rgba(2, 6, 23, 0.35);
}

:global([data-theme='dark']) .task-list h2 {
  color: #67e8f9;
}

:global([data-theme='dark']) .task-list__empty {
  color: #cbd5e1;
}

:global([data-theme='dark']) .task-item--drop-target {
  outline-color: #67e8f9;
}

:global([data-theme='dark']) .task-list__drop-end {
  border-color: #22d3ee;
  color: #a5f3fc;
  background: rgba(8, 47, 73, 0.45);
}
</style>
