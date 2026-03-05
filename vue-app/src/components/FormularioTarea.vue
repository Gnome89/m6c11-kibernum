<script setup>
import { reactive } from 'vue'

const emit = defineEmits(['nueva-tarea'])

const formulario = reactive({
  titulo: '',
  responsable: '',
  prioridad: 'Media',
})

function guardarTarea() {
  const titulo = formulario.titulo.trim()
  const responsable = formulario.responsable.trim()

  if (!titulo || !responsable) return

  emit('nueva-tarea', {
    titulo,
    responsable,
    prioridad: formulario.prioridad,
  })

  formulario.titulo = ''
  formulario.responsable = ''
  formulario.prioridad = 'Media'
}
</script>

<template>
  <section class="task-form">
    <h2>Agregar tarea</h2>
    <form class="task-form__grid" @submit.prevent="guardarTarea">
      <input v-model="formulario.titulo" type="text" class="task-form__input" placeholder="Título" />
      <input v-model="formulario.responsable" type="text" class="task-form__input" placeholder="Responsable" />
      <select v-model="formulario.prioridad" class="task-form__input task-form__select">
        <option>Alta</option>
        <option>Media</option>
        <option>Baja</option>
      </select>
      <button type="submit" class="task-form__button">Guardar</button>
    </form>
  </section>
</template>

<style scoped>
.task-form {
  border-radius: 18px;
  padding: 1rem;
  background: linear-gradient(135deg, rgba(255, 255, 255, 0.6) 0%, rgba(245, 243, 255, 0.55) 45%, rgba(237, 233, 254, 0.55) 100%), url('/img/secciones/agregarTareas.jpg');
  background-size: auto 90%;
  background-position: center center;
  background-repeat: no-repeat;
  border: 1px solid #ddd6fe;
  box-shadow: 0 12px 24px rgba(76, 29, 149, 0.08);
  min-height: 180px;
}

.task-form h2 {
  margin: 0 0 0.8rem;
  font-size: 1rem;
  font-weight: 700;
  color: #4c1d95;
}

.task-form__grid {
  display: grid;
  grid-template-columns: 1.2fr 1fr 160px 130px;
  gap: 0.6rem;
}

.task-form__input {
  width: 100%;
  border: 1px solid #c4b5fd;
  background: #fff;
  border-radius: 10px;
  padding: 0.62rem 0.7rem;
  color: #1f2937;
  font-size: 0.92rem;
  outline: none;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

.task-form__input:focus {
  border-color: #7c3aed;
  box-shadow: 0 0 0 3px rgba(124, 58, 237, 0.16);
}

.task-form__select {
  cursor: pointer;
}

.task-form__button {
  border: none;
  border-radius: 10px;
  background: linear-gradient(135deg, #7c3aed 0%, #ec4899 100%);
  color: #fff;
  font-weight: 600;
  font-size: 0.9rem;
  cursor: pointer;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.task-form__button:hover {
  transform: translateY(-1px);
  box-shadow: 0 8px 16px rgba(124, 58, 237, 0.25);
}

:global([data-theme='dark']) .task-form {
  background: linear-gradient(135deg, #111827 0%, #1f2937 45%, #312e81 100%);
  border-color: #4c1d95;
  box-shadow: 0 12px 24px rgba(2, 6, 23, 0.35);
}

:global([data-theme='dark']) .task-form h2 {
  color: #c4b5fd;
}

:global([data-theme='dark']) .task-form__input {
  background: #0f172a;
  border-color: #475569;
  color: #e2e8f0;
}

:global([data-theme='dark']) .task-form__input:focus {
  border-color: #a78bfa;
  box-shadow: 0 0 0 3px rgba(167, 139, 250, 0.25);
}

@media (max-width: 820px) {
  .task-form__grid {
    grid-template-columns: 1fr;
  }

  .task-form__button {
    padding: 0.72rem;
  }
}
</style>
