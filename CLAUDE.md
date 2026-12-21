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
- Botón "Sortear los N que faltan": corre los premios restantes uno atrás del otro, cada uno con su propia ronda de drand (mismo algoritmo y mismo link `v1` que sacarlos de a uno). Pide confirmación, tiene "Detener", y ante un error conserva lo ya sorteado. Pensado sobre todo para probar rápido.
- Simulación estadística del algoritmo: plan aprobado en `docs/plan-simulacion-estadistica.md`, todavía sin implementar (va solo en `tests.html`).
- Mejoras opcionales (huella visible en el editor y borrador guardado): plan en `docs/plan-huella-y-borrador.md`, propuesto y en revisión por Dimasti, sin implementar. Nota: la huella publicada antes fija los datos, pero no impide repetir el sorteo con los mismos datos.
- Probado en GitHub Pages (rama `claude/eager-cannon-an10x6`, carpeta raíz): la conexión con drand real anda. Pendiente de probar en la tablet: `CompressionStream` y Web Share, y cómo se ve en Google Meet.
