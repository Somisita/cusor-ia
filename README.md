# University-Prep-System

Plataforma web sencilla, construida con **HTML, CSS y JavaScript Vanilla**, pensada para que un estudiante organice su ruta de aprendizaje hacia carreras de ingeniería. Todo el estado se guarda en el navegador mediante `localStorage`, por lo que la información persiste entre recargas y cierres de pestaña.

## Objetivo del proyecto

La aplicación permite:

- **Seguimiento de temas clave**: Álgebra, Geometría, Física y Ética en Tecnología, cada uno con su propia barra de progreso.
- **Calculadora de metas**: el estudiante define un puntaje objetivo (por ejemplo, para un examen de admisión como UNI o UNC) y su puntaje actual estimado; el sistema muestra cuánto falta para llegar.
- **Gestión de recursos de estudio**: se pueden registrar enlaces importantes y notas rápidas de estudio organizados en una lista.
- **Persistencia de datos en el navegador**: todo se almacena en `localStorage`, de modo que al volver a abrir la página se conserva el progreso.

## Estructura de carpetas y archivos

```text
/
├── index.html        # Página principal y estructura de la interfaz.
├── README.md         # Este archivo, documentación del proyecto.
├── assets/
│   └── styles.css    # Estilos globales y específicos de cada módulo.
└── js/
    └── app.js        # Lógica principal, gestión de estado y eventos.
```

- `index.html`: define la estructura de la página y contiene los contenedores de los tres módulos:
  - **Seguimiento de Temas**.
  - **Calculadora de Metas**.
  - **Recursos de Estudio**.
- `assets/styles.css`: contiene el diseño **high-tech / minimalista** con tonos azules oscuros y grises espaciales, usando tarjetas, sombras suaves y una tipografía limpia.
- `js/app.js`: concentra la lógica de la aplicación:
  - Modelo de datos.
  - Persistencia en `localStorage`.
  - Renderizado dinámico de los módulos.
  - Manejo de eventos de usuario.

## Modelo de datos y persistencia

El estado en memoria se maneja con un objeto global `state` dentro de `js/app.js`. Su forma general es:

```js
state = {
  topics: [
    { id: "algebra", nombre: "Álgebra", progreso: 0 },
    { id: "geometria", nombre: "Geometría", progreso: 0 },
    { id: "fisica", nombre: "Física", progreso: 0 },
    { id: "etica-tecnologia", nombre: "Ética en Tecnología", progreso: 0 }
  ],
  goals: {
    puntajeObjetivo: "",
    puntajeActual: ""
  },
  resources: [
    { id: "123456789", titulo: "Curso de Física", url: "https://...", nota: "Repasar cinemática" }
  ]
};
```

- Los **temas** (`topics`) se usan para el módulo de seguimiento de progreso.
- `goals` se utiliza en la calculadora de metas para almacenar:
  - `puntajeObjetivo`
  - `puntajeActual`
- `resources` contiene la lista de recursos de estudio agregados por el usuario.

La persistencia se implementa con `localStorage`:

- La clave utilizada es `"universityPrepState"`.
- `loadStateFromStorage()`:
  - Lee el valor de `localStorage`.
  - Hace `JSON.parse`.
  - Fusiona los datos almacenados con el estado por defecto, asegurando que siempre existan los temas básicos.
- `saveStateToStorage()`:
  - Serializa el estado actual con `JSON.stringify`.
  - Lo guarda en `localStorage`.

Si hay errores al leer o guardar (por ejemplo, JSON corrupto o limitaciones del navegador), se registra en consola y la aplicación sigue funcionando con estado por defecto.

## Guía de uso

1. Abre el proyecto:
   - Basta con abrir `index.html` en un navegador moderno (Chrome, Edge, Firefox, etc.).
   - No se requiere servidor backend ni instalación de dependencias.
2. Usa el **Módulo de Seguimiento de Temas**:
   - En la sección "Seguimiento de Temas Clave" ajusta el progreso de cada tema moviendo el control deslizante.
   - La barra de progreso y el porcentaje se actualizan al instante.
   - Al recargar la página, los porcentajes se recuperan desde `localStorage`.
3. Usa la **Calculadora de Metas**:
   - Ingresa tu **puntaje objetivo** (por ejemplo, 700).
   - Ingresa tu **puntaje actual estimado** (por ejemplo, 520).
   - Haz clic en "Calcular brecha".
   - El sistema mostrará cuántos puntos faltan para alcanzar la meta o, si ya la alcanzaste, un mensaje positivo.
   - Los valores se guardan y se restauran al recargar la página.
4. Usa la **Sección de Recursos**:
   - En "Recursos de Estudio" completa:
     - Título del recurso (recomendado).
     - URL (opcional pero útil si el recurso es un enlace).
     - Nota o recordatorio corto.
   - Haz clic en "Agregar recurso".
   - El recurso aparecerá en la lista:
     - Si tiene URL, el título será un enlace clickeable.
     - Podrás ver la nota y un mensaje indicando que se guarda en tu navegador.
     - Cada recurso tiene un botón "Eliminar" para quitarlo de la lista.
   - Al recargar la página, la lista de recursos se reconstruye desde `localStorage`.

## Cómo extender el proyecto

Esta sección describe algunas rutas recomendadas para ampliar la plataforma de forma ordenada.

### Agregar nuevos temas al módulo de seguimiento

1. Abre `js/app.js`.
2. En la definición inicial del estado (`state.topics`), agrega un nuevo objeto:

```js
{ id: "calculo", nombre: "Cálculo", progreso: 0 }
```

3. Asegúrate de que el `id` sea único (solo letras minúsculas y guiones es una buena convención).
4. No se necesita modificar la función de renderizado, ya que recorre dinámicamente el arreglo de temas.

### Añadir más campos a la calculadora de metas

Ejemplos de extensiones:

- Registrar el **nombre del examen** (UNI, UNC, etc.).
- Guardar la **fecha objetivo** para rendir el examen.

Pasos generales:

1. Agrega nuevos inputs en el formulario de metas en `index.html`.
2. Amplía el objeto `state.goals` en `js/app.js` con los nuevos campos.
3. Ajusta:
   - `handleGoalFormSubmit()` para leer y guardar los nuevos valores.
   - `renderGoals()` para mostrarlos si son relevantes en el mensaje final.
4. No olvides actualizar la serialización en `saveStateToStorage()` si cambias la forma del estado.

### Extender la sección de recursos

Algunas ideas:

- **Categorías o etiquetas** (por ejemplo: Álgebra, Física, Ética).
- **Prioridad** (Alta, Media, Baja).
- **Filtro/búsqueda** por título o etiqueta.

Para ello:

1. Agrega campos nuevos en el formulario de `index.html` (por ejemplo, un `select` de categoría).
2. Incluye las nuevas propiedades en el objeto `state.resources` al crear un recurso en `addResource`.
3. Modifica `renderResources()` para mostrar las categorías, o aplica filtros:
   - Por ejemplo, podrías agregar un input de búsqueda y filtrar `state.resources` antes de dibujarlos.

## Requisitos técnicos

- Navegador moderno con soporte para:
  - `localStorage`.
  - `addEventListener`.
  - `querySelector` / `getElementById`.
- No se necesita ningún servidor externo ni backend.
- No se requiere instalación de paquetes: basta con clonar/descargar el proyecto y abrir `index.html`.

## Notas sobre arquitectura

- Aunque el proyecto es pequeño y usa un único archivo `app.js`, la lógica se organiza en funciones claras:
  - **Gestión de estado** (`state`, `loadStateFromStorage`, `saveStateToStorage`).
  - **Renderizado de UI** (`renderTopics`, `renderGoals`, `renderResources`).
  - **Manejo de eventos** (`initEventListeners`, `handleGoalFormSubmit`, `addResource`, `removeResource`, etc.).
- Esta estructura permite que, si el proyecto crece, se pueda:
  - Separar cada módulo en archivos distintos dentro de `js/`.
  - Reemplazar el almacenamiento local por una API backend manteniendo la misma interfaz de funciones.

Con esto tienes una base sólida, limpia y extensible para construir un sistema más completo de preparación universitaria.  

