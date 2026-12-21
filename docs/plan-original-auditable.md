# Plan: app de sorteos por chances

Dec 20, 2026 · @Dimasti

## Resumen y decisiones a validar

Propongo un sitio estático, sin base de datos: la configuración congelada es un archivo JSON público, y los ganadores se recalculan a partir de ese archivo y de un número aleatorio público (drand) que nadie conoce antes del vivo. Así cualquier participante puede verificar todo con solo abrir una página.

Antes de programar necesito que valides estas cuatro decisiones:

| Decisión | Recomiendo | Alternativa |
| --- | --- | --- |
| Dónde vive la configuración | Repositorio público en GitHub con GitHub Pages (cuenta gratis solo para los administradores) | Google Drive |
| Cómo se revela el azar | Una sola ronda de drand fijada para la hora de inicio del vivo | Una ronda por premio con horario fijo (sin spoilers, pero con horario rígido) |
| Stack | Vite 8 + Preact 11 + TypeScript, sin plugins | HTML y JavaScript sin ninguna dependencia |
| Cómo se muestran los participantes | Usuario de Instagram | Nombre real |

Los requisitos legales de un sorteo en Argentina quedan fuera de este plan.

## Algoritmo: la bolsa de papelitos

Cada chance es un papelito con el nombre de la persona, y cada premio saca un papelito de la bolsa sin devolverlo. Para cada premio, en el orden configurado:

1. Se suman las chances que quedan: ese es el total de papelitos en la bolsa.
2. Se elige un número entero al azar entre 0 y total − 1, todos con la misma probabilidad.
3. Se recorre la lista de participantes en el orden del archivo, restando sus chances, hasta encontrar de quién es ese papelito.
4. Esa persona gana el premio y pierde 1 chance. Si llega a 0, ya no tiene papelitos y no puede ganar más.
5. Si la bolsa se vacía antes de terminar los premios, los que faltan quedan sin ganador (supuesto).

Esto es exactamente lo mismo que mezclar todos los papelitos y leer los primeros en orden, así que simula la bolsa real sin ninguna regla extra.

Que alguien con muchas chances gane seguido es lo que pasaría con una bolsa real: con el 30% de los papelitos, gana en promedio el 30% de los premios. Las apps que dan la sensación de favorecerlos de más suelen tener uno de estos errores: no descuentan el papelito ganador, usan un azar sesgado (por ejemplo, el resto de una división o un ordenamiento con comparador aleatorio) o vuelven a pesar mal las chances. Acá cada premio ganado baja la probabilidad de esa persona para el siguiente.

La cantidad de premios de cada persona sigue una distribución conocida (hipergeométrica), así que la página de auditoría puede mostrar antes del sorteo la probabilidad exacta de cada uno. Ejemplo con 100 papelitos y 10 premios:

| Chances de la persona | Premios esperados | Probabilidad de ganar 5 o más |
| --- | --- | --- |
| 10 | 1 | 0,07% |
| 30 | 3 | 14% |
| 50 | 5 | 63% |

## Azar verificable y auditoría

Recomiendo usar una ronda de drand fijada de antemano y combinarla con el hash de la configuración: así nadie, ni los administradores, puede elegir ni conocer el resultado antes de tiempo, y cualquiera puede recalcularlo.

| Opción | Cómo funciona | Veredicto |
| --- | --- | --- |
| Azar del navegador del admin | Se sortea en una computadora y se muestra | Descartada: nadie puede verificarlo |
| Semilla secreta con hash publicado antes | El admin publica el hash de una semilla y la revela después | Insuficiente sola: el admin puede probar muchas semillas y quedarse con la que le conviene |
| NIST Randomness Beacon | Número público cada 60 segundos | Posible, pero depende de un solo organismo y tuvo cortes |
| drand, red quicknet | Número público cada 3 segundos, firmado por una red de organizaciones independientes, sin registro | Recomendada |

Cómo funciona, paso a paso:

1. El admin congela la configuración en un archivo config.json, que ya incluye el número de ronda de drand calculado para la hora de inicio del vivo.
2. Antes del vivo se publica el archivo en el sitio y su huella SHA-256 en un posteo de Instagram.
3. A esa hora drand publica el valor aleatorio de la ronda, que hasta ese momento nadie conoce.
4. Semilla = SHA-256 de “sorteo-v1” + huella de la configuración + valor de drand.
5. Los números al azar salen de SHA-256(semilla + contador). Para elegir entre 0 y total − 1 se descartan los valores que causarían sesgo (muestreo por rechazo).
6. Cualquiera recalcula todo en la página de auditoría, o con un script en Python que usa solo la biblioteca estándar.

La configuración queda fija antes de que exista el número aleatorio, así que no queda nada para elegir. Si el vivo se atrasa y la ronda ya salió, los resultados siguen siendo los mismos: solo se conocen un rato antes.

La página verifica la firma de drand en el navegador y consulta más de un servidor de drand. Los datos de quicknet (identificador de la red, 3 segundos por ronda, hora de inicio y clave pública) los reconfirmo al empezar, porque desde acá no pude abrir la API de drand.

## Configuración, congelado y registro público

Los administradores arman todo en una página que funciona solo en su navegador y termina en un archivo: config.json. Ese archivo, una vez publicado, es la única fuente de verdad.

Qué puede hacer el admin en esa página:

- Pegar la lista de participantes: un nombre por línea, donde un nombre repetido suma una chance, o “nombre;chances”.
- Importar un CSV exportado de Google Sheets.
- Cargar los premios y ordenarlos arrastrando (el orden de la lista es el orden del sorteo).
- Ver avisos: nombres duplicados con distinta escritura, chances que no son enteros positivos, más premios que papelitos.
- Ver la probabilidad de cada persona antes de congelar.
- Elegir fecha y hora del vivo, tocar Congelar y descargar config.json, con la huella para copiar en el posteo de Instagram.

Ejemplo de config.json:

```json
{
  "version": 1,
  "sorteo": "Sorteo de fin de año",
  "premios": ["Remera", "Taza", "Gran premio"],
  "participantes": [
    { "id": "p001", "nombre": "@usuario1", "chances": 5 },
    { "id": "p002", "nombre": "@usuario2", "chances": 1 }
  ],
  "azar": { "fuente": "drand-quicknet", "ronda": 12345678, "hora": "2026-12-30T21:00:00-03:00" }
}
```

El registro de resultados no hace falta guardarlo, porque se recalcula. La página pública lo muestra a medida que se revela y permite descargarlo en cualquier momento después de la ronda:

- CSV y JSON, con una fila por premio: número, premio, ganador, papelito elegido, papelitos en la bolsa y chances que le quedan al ganador.
- Encabezado con la huella de la configuración, la ronda y el valor de drand y la semilla.
- La huella SHA-256 del propio archivo, visible en pantalla, para comparar copias.

Después del vivo, el admin puede subir también resultados.json al sitio como copia de referencia, y cualquiera puede comprobar que coincide.

## Persistencia sin base de datos y hosting

Solo un archivo tiene que persistir, config.json, y recomiendo guardarlo en un repositorio público de GitHub servido con GitHub Pages. Los participantes nunca necesitan cuenta; los administradores necesitan una cuenta gratis de GitHub.

| Opción | Cuenta necesaria | Historial público de cambios | Para el admin | Veredicto |
| --- | --- | --- | --- | --- |
| GitHub + GitHub Pages | GitHub, gratis, solo admins | Sí: cada cambio queda con fecha y autor | Subir el archivo desde la web de GitHub, sin instalar nada | Recomendada |
| Cloudflare Pages conectado al repo | GitHub y Cloudflare | Sí, por el repo | Igual que la anterior | Alternativa |
| Google Drive con archivo público | Google | No: el historial de versiones solo lo ve el dueño | Fácil de subir, pero el navegador no puede leer Drive directo y hace falta un Apps Script o una clave de API | No recomendada |
| Un único archivo HTML que se comparte | Ninguna | No | Simple | Pierde el link público y el historial |

No encontré una opción realista sin registro para publicar un archivo que dure: cualquier hosting pide una cuenta a quien publica. GitHub tiene la ventaja de que su historial ya es un registro de auditoría.

Como refuerzo opcional, la huella de la configuración se puede sellar con OpenTimestamps, que es gratis y no pide registro, para probar la fecha aunque se borre el posteo.

## Stack y dependencias con versiones

Propongo cinco paquetes en total, con versiones exactas (sin ^ ni \~) y el archivo de bloqueo en el repo. Revisé cada versión y sus requisitos en el registro de npm el 20/12/2026.

| Paquete | Versión | Para qué | Compatibilidad |
| --- | --- | --- | --- |
| Node.js | 26.x LTS (hoy 26.15.1) | Compilar y correr tests | Vite pide ^20.19 o ≥22.12 y Vitest pide ^22.12, ^24 o ≥26: la 26 cumple ambos |
| vite | 8.4.4 | Compilar el sitio estático | JSX de Preact configurado en tsconfig, sin plugin |
| preact | 11.3.0 | Interfaz, unos 4 kB | Ningún otro paquete depende de él; si aparece un problema, 10.29.8 |
| typescript | 7.1.2 | Solo chequeo de tipos | Vite no usa TypeScript para compilar, así que no hay choque |
| vitest | 5.1.2 | Tests del algoritmo | Acepta vite ^6, ^7 u ^8 |
| @noble/curves | 2.5.1 | Verificar la firma de drand | Depende solo de @noble/hashes 2.5.1; salió hace 2 días, así que reviso al empezar si conviene 2.5.0 |

Lo que descarté y por qué:

- @preact/preset-vite 2.10.6: exige @babel/core 7.x, pero la última versión de Babel es 8.1.9, y suma Babel y prefresh sin necesidad.
- drand-client 1.4.2: la última actualización es de mayo de 2025, usa @noble/curves 1.x y arrastra isomorphic-fetch y buffer, ambos de 2020.

SHA-256 sale de Web Crypto, que viene en el navegador, y el verificador en Python usa solo la biblioteca estándar. El despliegue a GitHub Pages usa las acciones oficiales de GitHub (checkout, setup-node, upload-pages-artifact y deploy-pages); sus versiones las fijo al crear el repo, porque desde acá no pude consultarlas.

## Pantalla para el vivo de Instagram

La pantalla del vivo es vertical (9:16), como el vivo de Instagram, con letras grandes y alto contraste para que se lea bien en un celular.

- Arriba: nombre del sorteo, huella corta de la configuración y número de ronda de drand.
- Antes de la hora: cuenta regresiva hasta que salga la ronda.
- Centro: el premio que se sortea, una animación corta (unos 3 segundos) de un papelito saliendo de la bolsa y el ganador.
- Abajo: los últimos ganadores y un código QR al link de auditoría.
- El presentador marca el ritmo con un botón “Sacar premio” o la barra espaciadora. La animación es solo decorativa: el resultado ya está definido.
- Una vez cargado el valor de drand, la pantalla sigue funcionando aunque se corte internet.

Los participantes ven los mismos resultados en la página pública, de a uno o todos juntos, y pueden descargar el registro.

Supuesto a confirmar: la pantalla se muestra desde una computadora, filmada con el celular que transmite, o con Instagram Live Producer si la cuenta lo tiene.

## Supuestos, riesgos y próximos pasos

Supuestos:

- Hasta unos pocos miles de participantes y algunas decenas de premios.
- Si se vacía la bolsa, los premios que faltan quedan sin ganador.
- Los participantes figuran con su usuario de Instagram, sin otros datos personales.

Riesgos y cómo se manejan:

| Riesgo | Qué pasa | Respuesta |
| --- | --- | --- |
| Spoilers | Con una sola ronda, apenas sale cualquiera puede calcular todos los ganadores antes de que el presentador los muestre | Aceptarlo, o usar una ronda por premio con horario fijo |
| drand no responde | La página no puede leer el valor | Se consultan varios servidores; si la red se demora, se espera, porque la ronda es única |
| Alguien cambia la configuración después de publicarla | Otros resultados | La huella publicada en Instagram ya no coincide y se nota en la auditoría |

Próximos pasos, una vez que valides el plan:

1. Crear el repo y el proyecto con las versiones fijas de esta tabla.
2. Programar el algoritmo, con tests sobre casos conocidos, y el verificador en Python.
3. Armar las tres páginas: administración, auditoría pública y pantalla del vivo.
4. Ensayar un sorteo de prueba con una ronda real de drand.
