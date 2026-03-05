# Proyecto 2 · Dashboard de Tareas (Vue 3 + Vite)

Aplicación web desarrollada con Vue 3 para gestionar tareas mediante arquitectura por componentes.

## 1) Resumen del proyecto

Este repositorio contiene **solo la aplicación 2** del portafolio: un dashboard de tareas con:

- Alta de tareas (título, responsable, prioridad).
- Listado dinámico de tareas.
- Cambio de estado de tarea (pendiente/completada).
- Métricas en tiempo real (total, completadas, pendientes).
- **Temática infantil** con imágenes de animales para hacer más amigable la experiencia.

## Vista previa de la aplicación

![Dashboard de Tareas](./public/img/image.png)

## 2) Stack tecnológico

- **Framework:** Vue `^3.5.29`
- **Build tool:** Vite `^7.3.1`
- **Plugin Vue:** `@vitejs/plugin-vue` `^6.0.4`
- **Módulos:** ES Modules (`"type": "module"`)
- **Lenguaje:** JavaScript + Single File Components (`.vue`)

## 3) Requisitos de entorno

- **Node.js:** `^20.19.0` o `>=22.12.0`
- **npm:** versión compatible con la versión de Node instalada

Verificar versión actual:

```bash
node -v
npm -v
```

## 4) Instalación y ejecución

1. Instalar dependencias:

```bash
npm install
```

2. Ejecutar en desarrollo:

```bash
npm run dev
```

3. (Opcional) Exponer en red local:

```bash
npm run dev -- --host
```

4. Generar build de producción:

```bash
npm run build
```

5. Previsualizar build local:

```bash
npm run preview
```

## 5) Scripts disponibles

- `npm run dev`: inicia servidor de desarrollo con recarga en caliente.
- `npm run build`: compila para producción en la carpeta `dist/`.
- `npm run preview`: levanta un servidor para revisar la build.

## 6) Estructura del proyecto

```
vue-app/
├── index.html
├── package.json
├── vite.config.js
├── src/
│   ├── main.js
│   ├── App.vue
│   ├── assets/
│   │   ├── base.css
│   │   └── main.css
│   └── components/
│       ├── FormularioTarea.vue
│       ├── ListaTareas.vue
│       └── TarjetaTarea.vue
└── public/
    └── img/
        ├── tarjetas/        # Imágenes para las tarjetas de tareas
        │   ├── conejito.png
        │   ├── conejito2.png
        │   ├── cebra.png
        │   ├── gallina.jpg
        │   ├── jirafa.png
        │   ├── leon.png
        │   ├── oso.jpg
        │   ├── ovejitas.jpg
        │   ├── patito.jpg
        │   ├── pinguino.jpg
        │   ├── tigre.png
        │   └── zorrito.jpg
        └── secciones/       # Imágenes para secciones del dashboard
            ├── agregarTareas.jpg
            ├── completadas.jpg
            ├── dashboard.jpg
            ├── pendientes.jpg
            └── total.jpg
```

## 7) Características temáticas

### Imágenes de animales

La aplicación utiliza un sistema de imágenes de animales para darle una temática infantil:

- **Tarjetas de tareas**: Cada tarjeta muestra una imagen de animal diferente de forma aleatoria sin repetición hasta agotar todas las opciones.
- **Header**: Imagen de fondo del dashboard.
- **Formulario**: Imagen de fondo del formulario de agregar tareas.
- **Estadísticas**: Imágenes diferenciadas para Total, Completadas y Pendientes.

### Sistema de imágenes aleatorias

El componente `TarjetaTarea.vue` implementa un algoritmo de barajado (shuffle) que:
1. Baraja todas las imágenes disponibles al iniciar.
2. Asigna una imagen diferente a cada tarea nueva.
3. Cuando se agotan todas las imágenes, vuelve a barajar y reinicia el ciclo.

## 8) Arquitectura y flujo de datos

La app utiliza un modelo **padre → hijos** con eventos **hijos → padre**:

### `App.vue` (componente raíz)

- Mantiene el estado global de tareas (`ref`).
- Calcula métricas (`computed`): total, completadas, pendientes.
- Define lógica de negocio:
  - `agregarTarea(nuevaTarea)`
  - `toggleCompletada(idTarea)`
- Renderiza y conecta:
  - `<FormularioTarea @nueva-tarea="agregarTarea" />`
  - `<ListaTareas :tareas="tareas" @toggle-completada="toggleCompletada" />`

### `FormularioTarea.vue`

- Gestiona formulario con `reactive`.
- Valida campos mínimos (título y responsable no vacíos).
- Emite evento `nueva-tarea` al guardar.
- Limpia el formulario después de emitir.

### `ListaTareas.vue`

- Recibe `tareas` por `props`.
- Renderiza cada elemento con `TarjetaTarea`.
- Re-emite `toggle-completada` hacia el padre.
- Muestra mensaje alternativo si no hay tareas.

### `TarjetaTarea.vue`

- Recibe una `tarea` por `props`.
- Emite `toggle-completada` con el `id` de la tarea.
- Aplica estilos condicionales cuando la tarea está completada.
- Muestra imagen de animal aleatoria como fondo.

## 9) Modelo de datos de tarea

Cada tarea tiene la siguiente estructura:

```js
{
  id: Number,
  titulo: String,
  responsable: String,
  prioridad: 'Alta' | 'Media' | 'Baja',
  completada: Boolean
}
```

## 10) Estado actual del repositorio

- Proyecto consolidado para trabajar únicamente con **Aplicación 2**.
- Componentes de plantilla y carpetas de proyectos alternos fueron removidos para simplificar la entrega.
- **Temática infantil implementada** con imágenes de animales.

## 11) Entrega y colaboración

### Opción A: Compartir por ZIP

Ya se generó un archivo de entrega:

- `entrega-semana1.zip`

Pasos para quien lo recibe:

```bash
npm install
npm run dev
```

### Opción B: Compartir por GitHub

Comandos base:

```bash
git init
git add .
git commit -m "Entrega semana 1 - app 2"
git branch -M main
git remote add origin <URL_DEL_REPO>
git push -u origin main
```

## 12) Solución de problemas comunes

### Error de dependencias o módulos

```bash
rm -rf node_modules package-lock.json
npm install
```

### Puerto ocupado

Vite cambiará automáticamente de puerto, o puedes forzarlo:

```bash
npm run dev -- --port 5174
```

### La app no refleja cambios

- Reiniciar el servidor de desarrollo.
- Limpiar caché del navegador con recarga fuerte.

## 13) Autor y contexto

Trabajo académico/práctico de Vue.js enfocado en:

- composición de componentes,
- paso de props,
- emisión de eventos personalizados,
- y manejo de estado reactivo en Vue 3.
