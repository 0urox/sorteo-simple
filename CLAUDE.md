# Sorteo simple

App web de sorteos por chances para un vivo por Google Meet. Plan vigente: `docs/plan-simplificado.md`. Plan completo con auditoría (para más adelante): `docs/plan-original-auditable.md`.

## Reglas de trabajo (pedidas por Dimasti)

- Validar el plan con Dimasti antes de hacer cualquier cambio en código.
- Ser riguroso con las dependencias: cada vez que se agregue o cambie una, revisar versión exacta, requisitos y compatibilidad antes de usarla. El plan actual no usa ninguna; agregar una requiere su aprobación.
- Responder en español (voseo).
- Dimasti trabaja desde una tablet Android, sin PC: preferir soluciones que no necesiten instalar nada local. La página se prueba desde GitHub Pages.

## Estado

Plan validado. Primera versión programada (sin dependencias):

- `index.html`: la app completa. El núcleo (parseo, hash, azar, drand, link) está arriba del `<script>` y se expone como `window.Sorteo`; con `?lib` en la URL no arranca la interfaz (así lo usa `tests.html`).
- `tests.html`: pruebas del núcleo en el navegador (abrir la página publicada; no sirve desde un archivo local porque usa un iframe).
- Pendiente de probar en GitHub Pages con drand real: CORS, `CompressionStream` y Web Share en el Chrome de la tablet, y cómo se ve en Google Meet.
