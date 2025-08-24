# TIC + Física — Documentación breve

## Objetivo
Sitio educativo interactivo para explorar el uso de TIC en la enseñanza de Física.

## Estructura
- `index.html`: presentación y navegación.
- `tic.html`: definición y herramientas TIC.
- `fisica.html`: aplicaciones en Física (simulaciones, sensores, análisis de video).
- `actividades.html`: quiz (3 preguntas) y tareas guiadas.
- `contacto.html`: formulario con validación.
- `css/style.css`: estilos (tema oscuro, responsive).
- `js/script.js`: interactividad (resaltado de menú, demo MRU/MRUa, quiz, tareas, formulario).
- `img/portada.svg`: imagen de portada libre.

## Cómo ejecutar
1. Abrir la carpeta en VS Code.
2. Clic derecho en `index.html` → **Open with Live Server**.
3. Navegar con la barra; el link activo queda resaltado.

## Pruebas
- CSS/JS cargan (sin errores 404).
- Quiz corrige y guarda mejor puntaje en `localStorage`.
- Formulario valida y muestra mensaje.
- Demo MRU/MRUa calcula `v(t)` y `x(t)`.

## Notas
Si ves *MIME type 'text/html'*, el archivo no se está encontrando (404). Verificá la ruta `css/style.css` y `js/script.js` y que existan las carpetas.
