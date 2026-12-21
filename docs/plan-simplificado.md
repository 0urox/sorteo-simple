# Plan simplificado: sorteo por chances (HTML + JS)

Estado: validado por Dimasti el 21/12/2026. Falta programar. El plan completo con auditoría está en `plan-original-auditable.md` (para retomar más adelante).

## Decisiones tomadas

- Un solo `index.html` (HTML + CSS + JS), sin build y sin dependencias. Se publica con GitHub Pages.
- El admin solo carga premios, nombres y chances. Todo lo demás pasa en segundo plano.
- El vivo es por Google Meet: la página se comparte en pantalla, así que tiene que verse bien en horizontal y en vertical.
- Una ronda de drand por premio, tomada al apretar "Sacar premio" (o barra espaciadora): se usa la primera ronda publicada después del clic.
- Persistencia por link único: todo queda en el fragmento `#` de la URL, sin servidor ni base de datos.
- Al terminar todos los premios, botón "Generar imagen" con la lista premio -> ganador/a. Formato vertical 9:16, para historias de Instagram y estados de WhatsApp. Se descarga o se comparte con el menú de Android.
- Alcance: unos 110 participantes, cada uno con N chances.

## Flujo

1. Admin pega los premios (uno por línea, el orden de la lista es el orden del sorteo) y los participantes (`nombre;chances`; un nombre repetido suma chances).
2. La página muestra avisos (duplicados con distinta escritura, chances no enteras o menores a 1, más premios que papelitos) y la probabilidad de cada persona.
3. Admin toca "Empezar". Se calcula la huella SHA-256 de la configuración.
4. Por cada premio: se pide la ronda de drand, se hace el sorteo en la bolsa de papelitos sin reposición y se muestra el ganador. El link se actualiza.
5. Al final: "Generar imagen" y "Copiar link".

## Algoritmo (bolsa de papelitos)

Igual que en el plan original. Para cada premio, en orden:
1. Total = suma de las chances que quedan.
2. Número entero al azar entre 0 y total - 1, con muestreo por rechazo para evitar sesgo.
3. Recorrer la lista de participantes en el orden del archivo, restando chances, hasta encontrar de quién es ese papelito.
4. Esa persona gana y pierde 1 chance. Con 0 chances ya no puede ganar.
5. Si la bolsa se vacía antes de terminar los premios, los que faltan quedan sin ganador.

Azar de cada premio: semilla = SHA-256("sorteo-simple-v1" + huella de la configuración + número de premio + valor de drand de esa ronda). Números al azar = SHA-256(semilla + contador). (Propuesta técnica: confirmar el detalle con Dimasti antes de codear.)

## drand (verificado el 21/12/2026 en la documentación oficial y en la API)

- Red: quicknet, sin encadenar (unchained), 3 segundos por ronda.
- Hash de la cadena: `52db9ba70e0cc0f6eaf7803dd07447a1f5477735fd3f661792ba94600c84e971`.
- `/info` de la cadena: period 3, genesis_time 1692803367, schemeID bls-unchained-g1-rfc9380.
- Servidores públicos: `https://api.drand.sh`, `https://api2.drand.sh`, `https://api3.drand.sh`, `https://drand.cloudflare.com`.
- Rutas de la API v1: `/{hash}/info` y `/{hash}/public/{ronda}` (la v2 solo la soportan los servidores de drand.sh, así que usamos la v1).
- Ronda que corresponde a un instante t (segundos): `floor((t - genesis_time) / period) + 1`. La primera ronda posterior al clic es la ronda actual + 1.
- Idea: leer `/info` en cada ejecución en vez de dejar genesis y period fijos en el código, y probar los servidores en orden si uno falla.

## Link único

- Formato: `#v1.` + JSON comprimido (CompressionStream, deflate-raw) en base64url.
- Contenido: título, premios, participantes con chances, y por cada premio ya sorteado la ronda y el valor de drand.
- Abrir el link reproduce todos los resultados sin consultar drand.
- El número de versión permite cambiar el formato sin romper links viejos.
- Riesgos aceptados: cualquiera puede armar otro link con datos distintos (el link guarda, no prueba); los datos quedan visibles en el link; si cambia la dirección del sitio, el link deja de abrir.

## Fuera de alcance por ahora

Verificación de la firma de drand, página de auditoría, publicación previa de la huella, verificador en Python, requisitos legales del sorteo en Argentina.

## Pendiente de verificar antes de dar algo por hecho

- Que los servidores de drand acepten pedidos desde el navegador (CORS). Se prueba desde la página publicada en GitHub Pages.
- Compatibilidad de CompressionStream y de compartir imágenes (Web Share con archivos) en el Chrome de la tablet.
- Cómo se ve la pantalla compartida por Google Meet en horizontal y en vertical.

## Cómo probar sin Node

El algoritmo se prueba con una página `tests.html` que corre en el navegador (o con Node dentro de Termux, si hace falta).
