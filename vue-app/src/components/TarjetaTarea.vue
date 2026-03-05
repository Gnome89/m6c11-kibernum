<script setup>
defineProps({
  tarea: {
    type: Object,
    required: true,
  },
})

const emit = defineEmits(['toggle-completada', 'eliminar-tarea'])

const todasLasImagenes = [
  '/img/tarjetas/conejito.png',
  '/img/tarjetas/conejito2.png',
  '/img/tarjetas/gallina.jpg',
  '/img/tarjetas/jirafa.png',
  '/img/tarjetas/leon.png',
  '/img/tarjetas/oso.jpg',
  '/img/tarjetas/ovejitas.jpg',
  '/img/tarjetas/patito.jpg',
  '/img/tarjetas/pinguino.jpg',
  '/img/tarjetas/tigre.png',
  '/img/tarjetas/zorrito.jpg',
  '/img/tarjetas/cebra.png',
]

function shuffleArray(array) {
  const arr = [...array]
  for (let i = arr.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1))
    ;[arr[i], arr[j]] = [arr[j], arr[i]]
  }
  return arr
}

let imagenesShuffleadas = shuffleArray(todasLasImagenes)
let indiceActual = 0

function getImagenFondo() {
  if (indiceActual >= imagenesShuffleadas.length) {
    imagenesShuffleadas = shuffleArray(todasLasImagenes)
    indiceActual = 0
  }
  const imagen = imagenesShuffleadas[indiceActual]
  indiceActual++
  return imagen
}
</script>

<template>
  <article class="task-card" :style="{ backgroundImage: `linear-gradient(140deg, rgba(255,240,200,0.4) 0%, rgba(255,230,150,0.4) 100%), url('${getImagenFondo()}')`, backgroundSize: '90px auto', backgroundPosition: 'center center', backgroundRepeat: 'no-repeat' }">
    <div class="task-card__content">
      <h3 :class="{ tachado: tarea.completada }">{{ tarea.titulo }}</h3>
      <p :class="{ tachado: tarea.completada }">Responsable: {{ tarea.responsable }}</p>
      <span class="task-card__priority" :class="`task-card__priority--${tarea.prioridad.toLowerCase()}`">
        Prioridad: {{ tarea.prioridad }}
      </span>
    </div>

    <div class="task-card__actions">
      <button type="button" class="task-card__button" @click="emit('toggle-completada', tarea.id)">
        {{ tarea.completada ? 'Reabrir' : 'Completar' }}
      </button>
      <button type="button" class="task-card__delete" aria-label="Eliminar tarea" @click="emit('eliminar-tarea', tarea.id)">
        🗑️
      </button>
    </div>
  </article>
</template>

<style scoped>
.task-card {
  padding: 0.9rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  border-radius: 14px;
  border: 1px solid #e2e8f0;
  background-size: cover;
  background-position: center;
  box-shadow: 0 6px 16px rgba(15, 23, 42, 0.06);
}

.task-card__content h3 {
  margin: 0;
  font-size: 0.98rem;
  font-weight: 700;
  color: #0f172a;
}

.task-card__content p {
  margin: 0.25rem 0 0;
  font-size: 0.9rem;
  color: #334155;
}

.task-card__priority {
  display: inline-block;
  margin-top: 0.45rem;
  padding: 0.2rem 0.52rem;
  border-radius: 999px;
  font-size: 0.75rem;
  font-weight: 700;
}

.task-card__priority--alta {
  background: #fee2e2;
  color: #b91c1c;
}

.task-card__priority--media {
  background: #fef3c7;
  color: #a16207;
}

.task-card__priority--baja {
  background: #dcfce7;
  color: #166534;
}

.task-card__button {
  border: none;
  border-radius: 10px;
  padding: 0.5rem 0.76rem;
  background: linear-gradient(135deg, #2563eb 0%, #06b6d4 100%);
  color: #fff;
  font-size: 0.83rem;
  font-weight: 600;
  cursor: pointer;
}

.task-card__actions {
  display: flex;
  align-items: center;
  gap: 0.45rem;
}

.task-card__delete {
  border: none;
  border-radius: 10px;
  width: 36px;
  height: 34px;
  display: grid;
  place-items: center;
  background: linear-gradient(135deg, #ef4444 0%, #f97316 100%);
  color: #fff;
  font-size: 0.95rem;
  cursor: pointer;
}

.task-card__delete:hover {
  filter: brightness(1.06);
}

:global([data-theme='dark']) .task-card {
  border-color: rgba(148, 163, 184, 0.25);
  box-shadow: 0 6px 16px rgba(2, 6, 23, 0.35);
}

:global([data-theme='dark']) .task-card__content h3,
:global([data-theme='dark']) .task-card__content p {
  color: #f1f5f9;
}

:global([data-theme='dark']) .task-card__priority--alta {
  background: rgba(254, 205, 211, 0.2);
  color: #fecdd3;
}

:global([data-theme='dark']) .task-card__priority--media {
  background: rgba(254, 240, 138, 0.2);
  color: #fef08a;
}

:global([data-theme='dark']) .task-card__priority--baja {
  background: rgba(191, 219, 254, 0.2);
  color: #bfdbfe;
}

:global([data-theme='dark']) .task-card__delete {
  background: linear-gradient(135deg, #b91c1c 0%, #c2410c 100%);
}

.tachado {
  text-decoration: line-through;
  opacity: 0.7;
}

@media (max-width: 620px) {
  .task-card {
    flex-direction: column;
    align-items: flex-start;
  }
}
</style>
