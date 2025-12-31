# Auditoría Médica — Herramienta Completa (Demostración)

Esta aplicación estática demuestra un flujo completo simplificado de auditoría médica: carga y estratificación de historias clínicas, asignación automática a auditores, ejecución de auditorías con formulario dinámico y generación de métricas básicas. Todo ocurre en el navegador y los datos se guardan en `localStorage`, por lo que **no hay backend**. Puedes subir tu base mensual de auditoría (`ARC_AUDITORIA_MEDICA.csv`) y una lista de usuarios (`users.json`) para simular un entorno real.

## Características

1. **Ingreso simulado**: usa email y contraseña para acceder. Por defecto hay dos usuarios (Admin y Auditor), pero puedes cargar tu propio `users.json` en la pantalla de login. Cada usuario debe tener `id`, `nombre`, `email`, `password` y `rol`. Solo los usuarios cuyo rol contenga la palabra «Auditor» podrán recibir asignaciones.
2. **Generación de asignaciones**: sube tu archivo `ARC_AUDITORIA_MEDICA.csv`, selecciona el mes (`YYYY‑MM`) y define la fracción de muestra (0–1). Opcionalmente carga `estratificacion.json` para establecer mínimos de historias por especialidad. La herramienta filtra por mes, estratifica proporcionalmente y asigna cada registro de la muestra a un auditor mediante round‑robin.
3. **Auditorías**: cada auditor puede seleccionar una admisión asignada y completar un formulario de parámetros binarios (`Sí`, `No`, `NA`) más comentarios. Se calcula un **score** (porcentaje de parámetros con valor «Sí») y se guarda la auditoría.
4. **Dashboard**: muestra el número total de asignaciones, el número de auditorías completadas, la puntuación promedio y una tabla de auditorías realizadas con fecha y score.
5. **Persistencia local**: las asignaciones y auditorías se almacenan en `localStorage`, de modo que al recargar la página se conservan. Puedes limpiar los datos desde las herramientas del navegador.

## Instrucciones de uso

1. Descomprime el contenido de `auditoria-medica-real` en la raíz del repositorio que publicarás en GitHub Pages (o en la carpeta `docs/`). Asegúrate de que `index.html` esté en la raíz.
2. Abre la página. Verás el formulario de **Ingreso**. Introduce uno de los usuarios por defecto (`admin@demo.local`/`Admin123!` o `auditor@demo.local`/`Auditor123!`) o carga tu propio `users.json` antes de iniciar sesión.
3. Una vez dentro, utiliza la pestaña **Asignaciones**:
   - Selecciona `ARC_AUDITORIA_MEDICA.csv` (delimitador automático).
   - (Opcional) Selecciona `estratificacion.json` para cargar `fraccion` y `minimos` por especialidad.
   - Elige el mes (YYYY‑MM) y ajusta la fracción si lo necesitas.
   - Pulsa **Generar asignaciones**. Se mostrará la tabla con todas las asignaciones. Estas se guardan en `localStorage`.
4. En la pestaña **Auditorías**, selecciona una asignación pendiente y completa el formulario de parámetros. Al guardar, se calcula el score y la auditoría queda registrada.
5. En **Dashboard** se actualizan automáticamente el total de asignaciones, auditorías completadas y la puntuación promedio, además de una tabla con las auditorías registradas.

## Archivos de ejemplo

Se incluyen los siguientes archivos de ejemplo en la carpeta `data/` (puedes moverlos a la raíz o cargarlos manualmente):

- `users.json` — tres auditores de ejemplo. Cada objeto incluye `id`, `nombre`, `email`, `password` y `rol`.
- `estratificacion.json` — configuración con fracción 0.1 y mínimos por especialidad.
- `parametros_auditoria.csv` (no utilizado directamente; los parámetros del formulario están embebidos en el script pero puedes ampliarlos siguiendo el mismo formato).

## Limitaciones y mejoras

Esta aplicación es una demostración. Para un uso real deberías considerar:

1. **Seguridad**: el manejo de credenciales y roles debe hacerse en un servidor; esta demo guarda los datos en local.
2. **Soporte de Excel**: actualmente solo acepta CSV. Puedes convertir tu XLSX a CSV o integrar una librería como SheetJS para parsear Excel.
3. **Módulos adicionales**: el procedimiento completo de auditoría médica incluye seguimiento de alertas, retroalimentación y KPIs avanzados. Estos módulos no están implementados aquí pero se pueden añadir utilizando la misma arquitectura (carga local y almacenamiento en `localStorage`).
4. **Persistencia robusta**: para grandes volúmenes de datos conviene usar IndexedDB (p. ej. con Dexie.js) y exportar/importar el estado.

Esta base sirve como punto de partida para construir una aplicación realista de auditoría médica en un entorno estático (GitHub Pages) sin necesidad de un backend. Puedes ampliar los parámetros, las métricas del dashboard, la asignación manual y la gestión de usuarios según tus necesidades.