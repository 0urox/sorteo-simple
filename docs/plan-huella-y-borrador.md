# Plan: huella visible antes de sortear y borrador guardado

Estado: **propuesto, sin implementar y en revisión.** Dimasti (21/12/2026) prefiere evaluar con más calma si hace falta antes de aprobarlo. Ninguna de las dos partes es necesaria para el sorteo: son mejoras opcionales.

## Corrección a algo que se dijo antes

Se había dicho que, sin huella publicada de antemano, nadie podía comprobar que no se repitió el sorteo hasta que saliera lo que se quería. Eso es impreciso.

- **Lo que cubre la huella publicada antes:** fija los datos. Si después alguien cambia un nombre, una chance, un premio o el orden, la huella cambia. Evita que se retoque la lista entre el anuncio y el sorteo.
- **Lo que no cubre:** no impide repetir el sorteo con los mismos datos. Cada repetición toma otras rondas de drand y da otros ganadores, con la misma huella.
- **En un vivo:** lo que impide repetir es que se hace delante de todos. Para blindarlo más habría que anunciar de antemano desde qué momento se toman las rondas, y eso está fuera del plan actual.

Por eso la huella visible es útil, pero no es una garantía total.

## Parte 1: mostrar la huella en el editor

**Qué hace**
- Aparece un panel "Huella de esta configuración" apenas los datos estén completos y sin errores. Si falta algo, el panel explica que aparece cuando los datos están completos.
- Muestra la huella completa (64 caracteres), con un botón **Copiar huella** para publicarla en el chat. Se actualiza mientras se escribe, con una espera de unos 300 ms para no recalcular en cada tecla.
- Una nota corta explica que cualquier cambio altera la huella: título, premios, nombres, chances y orden de las líneas.
- En la pantalla del sorteo, la huella completa queda visible, sin estar escondida en un desplegable, y con el mismo botón de copiar. Así se puede comparar con la que se publicó.

**Garantía técnica: la huella del editor tiene que ser idéntica a la de después de "Empezar".** Hoy la configuración se arma en dos lugares distintos de la interfaz. Se extrae ese armado a una función única del núcleo, `armarConfig`, que usan el editor y "Empezar". Así no se puede desfasar. No cambia el algoritmo, el formato del link ni los resultados.

Detalles:
- Si el título queda vacío, vale "Sorteo" en ambos lugares.
- "Ana" y "Ana;1" dan la misma huella, porque son los mismos datos.
- Cambiar mayúsculas o el orden de las líneas sí la cambia.

## Parte 2: guardar el borrador

**Qué hace**
- Guarda título, premios y participantes en el navegador (`localStorage`) mientras se escribe, con una espera de unos 300 ms después de la última tecla. Una recarga o un cierre accidental ya no pierde la carga de los 110 nombres.
- Al abrir la página sin link, restaura el borrador. Si se abre un link de sorteo, se muestra el sorteo y el borrador queda intacto.
- **El borrador sigue después de "Empezar".** "Nuevo sorteo" vuelve al editor con los mismos datos, para poder ensayar con datos reales y repetir el sorteo real sin volver a cargar nada.
- Botón **Vaciar formulario**, con confirmación, que borra los campos y el borrador guardado.
- Una línea discreta avisa que el borrador se guarda solo en este dispositivo.

**Privacidad y límites**
- Los nombres de los participantes quedan guardados en la tablet hasta que se vacíe el formulario.
- La clave lleva un prefijo propio (`sorteo-simple:`). El almacenamiento es por dominio, así que otras páginas del mismo usuario en `0urox.github.io` podrían leerlo.
- Si el navegador bloquea el almacenamiento (por ejemplo, en pestaña privada), la página funciona igual y simplemente no guarda.
- Con dos pestañas abiertas a la vez, gana la última que escribió.

## Flujo de uso que queda armado

1. Se cargan los datos reales y se guardan solos.
2. Se copia la huella y se publica antes del vivo.
3. Ensayo con los mismos datos: "Empezar", "Sortear los N que faltan" y "Nuevo sorteo". Se vuelve al editor con todo cargado y la misma huella.
4. En el vivo, "Empezar" y se comprueba que la huella de la pantalla coincide con la publicada.

## Qué cambia

- **`index.html`:** `armarConfig` en el núcleo; panel de huella en el editor y huella visible en la pantalla del sorteo; guardado, restauración y "Vaciar formulario".
- **`tests.html`:** pruebas nuevas de `armarConfig` con título vacío, espacios repetidos y datos equivalentes. Con los datos de ejemplo tiene que dar la huella de referencia `f1232970…9abee`, calculada aparte con Python.
- **`CLAUDE.md`:** una línea de estado.
- **Dependencias:** ninguna.
- **No cambia:** el algoritmo, el formato del link ni drand.

## Cómo se verifica antes de subir

En el navegador de prueba:
- El panel aparece solo con datos válidos.
- La huella cambia al editar título, un premio, el orden o una chance.
- La huella del editor es igual a la de la pantalla del sorteo.
- Tras recargar se restaura el borrador, y "Nuevo sorteo" también.
- Un link ignora el borrador.
- "Vaciar formulario" borra y no restaura.
- Con el almacenamiento bloqueado no hay errores.

Además se repiten las pruebas existentes y los recorridos de interfaz y de lote.

## Decisiones con propuesta por defecto

- **Huella completa visible,** no solo el comienzo.
- **El borrador sobrevive a "Empezar",** con "Vaciar formulario" para limpiar. La alternativa es borrarlo al empezar, pero obliga a recargar los datos en cada ensayo.
- **Sin aviso sobre repeticiones dentro de la app.** Queda en este plan y en `CLAUDE.md`. Si se prefiere una frase visible en el editor, se agrega.
