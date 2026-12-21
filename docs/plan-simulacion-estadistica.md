# Plan: simulación estadística del algoritmo

Estado: plan aprobado por Dimasti el 21/12/2026. **Todavía no está implementado.** Va dentro de `tests.html`; `index.html` no se toca.

## Qué se puede verificar con exactitud

Cada premio saca un papelito al azar de la bolsa y lo descarta. Por eso los premios 1 a m equivalen a los primeros m papelitos de un orden totalmente al azar de los T papelitos. De ahí salen valores teóricos exactos, sin aproximaciones:

- **Cada premio por separado:** la probabilidad de que gane la persona *i* es `chances_i / T`, y es la misma para el premio 1 que para el 10. Si el algoritmo favoreciera o perjudicara a alguien según el orden, se vería acá.
- **Cantidad de premios por persona:** sigue una distribución hipergeométrica (T, chances_i, m), con media `m · chances_i / T`.
- **Repetición de ganador:** la probabilidad de que dos premios distintos los gane la misma persona es `q = Σ chances·(chances−1) / (T·(T−1))`.
- **Más premios que papelitos:** cada persona gana exactamente sus chances y los últimos premios quedan siempre sin ganador.

## Qué comprueba la simulación

1. **Reglas que no admiten excepción (el 100 % de las corridas).** Un solo incumplimiento es **FALLA**:
   - Nadie gana más veces que sus chances.
   - Los ganadores totales son `min(premios, T)`.
   - Quien tiene 0 chances no gana.
   - La misma entrada da siempre el mismo resultado.
2. **Pruebas estadísticas:**
   - Un chi-cuadrado por premio, contra `chances/T`.
   - Un puntaje z por persona, con los premios totales ganados.
   - Un chi-cuadrado de la distribución de premios ganados, para las 5 personas con más chances.
   - Un puntaje z por cada par de premios consecutivos, para la repetición de ganador.

## Cómo corre

- Usa el camino real de la app, `reproducir()`, con la misma derivación de semilla.
- En vez de pedirle valores a drand, usa valores falsos: `SHA-256(semilla de simulación + n° de corrida + n° de premio)`. El resultado es **reproducible**: la misma configuración, cantidad y semilla dan siempre el mismo informe. Cambiando el texto de la semilla se prueba con otra tanda de azar.
- Procesa por tandas para no trabar la tablet, con barra de avance, tiempo estimado y botón **Cancelar**.

## Escenarios

| Escenario | Qué ejercita |
|---|---|
| **A. Parejo:** 20 personas con 1 chance, 5 premios | Caso base |
| **B. Realista:** 110 personas con 1 a 5 chances, 10 premios | Parecido al vivo |
| **C. Una persona dominante:** una con 50 de 100 papelitos | Que se cuenten bien los premios múltiples |
| **D. Más premios que papelitos:** 6 papelitos, 10 premios | Bolsa vacía: cada uno gana justo sus chances |
| **E. Personalizado:** se pegan premios y participantes | Probar la configuración real, con el mismo parser de la app |

## Criterio de aprobación

- En el escenario B hay unas 130 pruebas estadísticas. Con un umbral de 0,1 % cada una, habría cerca de un 13 % de falsas alarmas por informe, y eso es demasiado.
- Se usa la corrección de Bonferroni: la tanda completa tiene un 1 % de falsa alarma.
- El veredicto es **OK** si ninguna prueba cae bajo ese umbral. Si una cae, dice **REVISAR** y lista las 5 más raras con su valor.
- Un REVISAR con una semilla nueva no prueba que algo esté mal: se repite con otra semilla, y si vuelve a salir, se investiga.
- El valor p del chi-cuadrado se calcula con una función matemática propia, sin librerías, y se comprueba contra valores de tabla conocidos.
- Los grupos con menos de 5 casos esperados se agrupan, para que el chi-cuadrado sea válido.

## Interfaz

Sección nueva "Simulación estadística" al final de `tests.html`:

- No corre sola al cargar: se activa con un botón.
- Selector de escenario, campo de cantidad de corridas (3.000 por defecto) y semilla.
- Muestra el veredicto, las tablas por premio y por persona, y las 5 desviaciones mayores.
- Botón **Copiar informe**, para pegar el resultado desde la tablet.

## Para que la herramienta no dé falsa confianza

Pruebas automáticas que corren siempre con el resto:

- **Control negativo:** la misma simulación aplicada a dos sorteos defectuosos a propósito (uno sin descartar el papelito ganador y otro sesgado hacia el primero) tiene que dar **REVISAR/FALLA**. Si no los detecta, la herramienta no sirve.
- **Control positivo:** con el algoritmo real tiene que dar **OK** en los escenarios A a D.
- **Funciones matemáticas:** el valor p del chi-cuadrado contra tablas; la distribución hipergeométrica suma 1 y tiene la media correcta.

## Límites que conviene tener claros

- Con 3.000 corridas se detectan desvíos grandes, de decenas de por ciento relativas. Para ver sesgos del orden de 1 o 2 % harían falta decenas de miles de corridas.
- El sesgo del módulo del generador, de orden 10⁻⁶, no se puede detectar por simulación. Eso ya lo cubre la prueba determinística del muestreo por rechazo (la de `n = 2⁴⁷+1`).
- La simulación asume que drand es uniforme, y eso lo garantiza la red de drand. Prueba el algoritmo, no a drand.
- Pasar las pruebas significa que no se detecta desvío al tamaño probado, no que se demuestre que es justo.

## Qué cambia al implementarlo

- **Solo `tests.html`:** la sección y las pruebas de control, unas 300 líneas.
- **`index.html`:** no se toca. El núcleo ya expone todo lo necesario (`parsearPremios`, `parsearParticipantes`, `huellaConfig`, `reproducir`, `sha256Hex`).
- **`CLAUDE.md`:** una línea de estado.
- **Dependencias:** ninguna.
- **Verificación:** correr los 5 escenarios en un navegador de prueba, repetir el chequeo de mutaciones para confirmar que se detectan los errores, y pushear a la rama de trabajo sin abrir PR.
- **Tiempo en la tablet:** desconocido. Cada corrida del escenario B hace unas 30 operaciones de hash; la barra de avance con tiempo estimado lo va a mostrar.
