<html>
<body>
<!--StartFragment--><html><head></head><body><p>Documentación del escenario prioritario para el segundo previo . </p>
<p><strong>Contenido</strong></p>
<ol>
<li><a>Comparación de escenarios</a></li>
<li><a>Medida verificable</a></li>
</ol>
<hr>
<h2>1. Comparación de escenarios</h2>
<p>Se evaluó cada escenario con los criterios de la semana 2 (importancia para el negocio y dificultad técnica, en alta, media o baja) y con un tercero que exige la guía del segundo previo: que la falla se pueda reproducir a voluntad.</p>

  | Escenario 1: reintento de transferencia | Escenario 2: pago QR en hora pico | Escenario 3: falla de un componente secundario
-- | -- | -- | --
Atributo | Integridad | Rendimiento | Disponibilidad / aislamiento de fallos
Importancia para el negocio | Alta: perder o duplicar dinero es un problema legal | Alta: si falla dos veces, el tendero vuelve al efectivo | Media-alta: no debe frenar el dinero, pero no mueve dinero por sí misma
Dificultad técnica | Media: un camino corto (ms-pagos → ms-ledger) | Media-alta: hay que simular red, concurrencia y percentiles | Alta: involucra varios componentes y el broker
Falla reproducible | Sí, de forma determinista: respuesta perdida y reintento duplicado | Parcial: depende de latencias simuladas y de un percentil | Parcial: hay que simular caídas de varios componentes
Medida lista para una prueba | Sí (ver sección 2) | Le falta la ventana | No: el tiempo de recuperación «aún debe definirse por componente»
Veredicto | Elegido | Descartado como prioritario | Descartado

<h3>Fuera de esta medida</h3>
<ul>
<li>La latencia que agrega la táctica <strong>no</strong> forma parte del criterio de aprobación. Se mide aparte como costo de la táctica .</li>
<li>La conciliación nocturna con el banco no se prueba aquí.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>

### Por qué el escenario 1 tiene mayor prioridad

1. **Es el primer atributo del ADR-000.** La integridad aparece primero entre los tres atributos que gobiernan el diseño, porque el dinero está custodiado por el banco patrocinador.
2. **Su falla es la más cara y la menos reversible.** El caso dice que *«perder o duplicar una transacción es un problema legal, no un bug»*. Perder al tendero (escenario 2) es grave para el negocio, pero se puede recuperar; un débito duplicado sobre una cuenta real no.
3. **Es el que la prueba puede demostrar con más claridad.** La falla se provoca a voluntad (el ledger confirma y la respuesta se pierde), el resultado correcto es un número exacto (1 débito, saldo de 70.000) y no hay azar estadístico.
4. **Responde la primera pregunta de arquitectura del caso:** cómo se garantiza «exactamente una vez» cuando la red duplica o pierde peticiones, y qué papel juega la idempotencia.

### Por qué se descartan los otros dos

- **Escenario 2.** Tiene gran impacto, pero su prueba depende de percentiles sobre latencias simuladas y es menos determinista. Además, la idempotencia agrega una consulta en el camino del pago, que el diseño presupuesta en unos 400 ms de los 2 s (documento de diseño, sección 17.3). Por eso su efecto se mide como **costo de la táctica** en el ADR-003, en lugar de ser el escenario a probar.
- **Escenario 3.** Su medida está incompleta (falta el tiempo de recuperación por componente) y probarlo exige simular varios componentes y el broker, lo que supera el tamaño esperado del trabajo.
### Dato del caso que lo sustenta

> «Toda transferencia debe ejecutarse exactamente una vez, aunque la red falle a mitad de camino y el cliente reintente.» — Caso 2, sección 4.

> «Perder o duplicar una transacción es un problema legal, no un bug.» — Caso 2, sección 1.

### Fuentes

- Caso 2 — Billetera digital de bajo monto (Grupo 2), secciones 1, 4 y 6.
- Wiki: «ADR-000», «3. Escenarios» (secciones 1 y 2) y «1. Cuestionario 1 — La visión del sistema».
- Documento de diseño del grupo («Arquitectura de Microservicios — Billetera Digital de Bajo Monto»)
- Guía del Segundo Previo , secciones 4 y 9.

---

## 2. Medida verificable

**Escenario 1 — Reintento de transferencia** (atributo: integridad).

### Escenario en seis partes

| Parte | Contenido |
|---|---|
| Fuente | Usuario remitente |
| Estímulo | Reenvía una transferencia tras un timeout, aunque la original pudo procesarse |
| Artefacto | `ms-ledger` y su mecanismo de idempotencia (llamado desde `ms-pagos`) |
| Entorno | Hora pico y red celular intermitente |
| Respuesta | El sistema reconoce la misma operación por su clave de idempotencia, no vuelve a debitar y devuelve el resultado original |
| Medida | Con una cuenta origen de **100.000 COP** y una cuenta destino de **0 COP**, se lanzan **200 intentos concurrentes** de la misma transferencia de **30.000 COP** (misma `clave_idempotencia`, mismo origen, destino y monto) dentro de una ventana de **1 segundo**, mientras la falla inyectada hace que el ledger confirme el movimiento pero la respuesta al cliente se pierda. La prueba **aprueba** solo si se cumplen los cinco criterios siguientes. |

> La página [[3. Escenarios](https://github.com/IngMapache-Coder/ducky-arqsw-g2/wiki/3.Escenarios)](https://github.com/IngMapache-Coder/ducky-arqsw-g2/wiki/3.Escenarios) define la medida así: *«0 débitos duplicados o perdidos y 0 saldos negativos por duplicación»*. Es correcta como intención, pero no se puede automatizar: no dice cuántos intentos, con qué saldos, en qué ventana ni cuándo se considera aprobada. La versión siguiente la hace ejecutable.

### Criterios de aprobación (todos deben cumplirse)

| # | Criterio | Qué se mide |
|---|---|---|
| 1 | Exactamente **1** transacción confirmada con esa clave | 0 duplicadas y 0 perdidas |
| 2 | Saldo final origen = **70.000** y destino = **30.000** | Ningún saldo inflado |
| 3 | Las 200 respuestas devuelven el **mismo `transaccion_id`** y el mismo resultado | El reintento recibe el resultado original |
| 4 | En **todas** las muestras de saldo (una cada 10 ms durante la corrida): origen ≥ 0 y origen + destino = 100.000 | Nunca negativo ni inflado, ni siquiera de forma transitoria |
| 5 | La transacción tiene **2 asientos** (1 débito y 1 crédito) | Doble entrada íntegra |

### Condiciones de ejecución

| Condición | Valor |
|---|---|
| Falla inyectada | Respuesta perdida después de confirmar (el cliente ve un timeout y reintenta) |
| Ventana de lanzamiento | 1 s para los 200 intentos |
| Tiempo máximo de la prueba | 30 s |
| Repetición | 5 corridas seguidas; las 5 deben aprobar (descarta una carrera favorable por azar) |
| Resultado esperado **sin** táctica | La prueba **falla** (más de 1 débito) |
| Resultado esperado **con** táctica | La prueba **pasa** |

### De dónde sale cada dato

| Dato | Fuente | Tipo |
|---|---|---|
| «Exactamente una vez, aunque la red falle a mitad de camino y el cliente reintente» | Caso 2, sección 4 («Ni perder ni duplicar dinero») | Del caso |
| El saldo nunca queda negativo ni inflado, ni siquiera por segundos | Caso 2, sección 4; ADR-000, atributo Integridad | Del caso |
| Escenario en seis partes y medida original | Página «3. Escenarios», sección 2, escenario 1 | Del proyecto |
| La mayoría de los pagos son menores a 50.000 COP | Caso 2, sección 1 | Del caso |
| Clave de idempotencia y asientos de doble entrada | Documento de diseño del grupo, secciones 5.3 y 7.3.3 | Del proyecto |
| Ejemplo de prueba con 200 intentos concurrentes | Guía del segundo previo, sección 4 (ejemplo de la boletería) | De la guía |
| **200 intentos, 100.000 COP, 30.000 COP, ventana de 1 s, muestreo cada 10 ms, 5 corridas, límite de 30 s** | **Decisión de diseño de la prueba del grupo** | **Supuesto propio** |

Los valores marcados como supuesto propio no vienen del caso: son parámetros de la prueba, elegidos para que la falla sea reproducible. La carga de 200 intentos sobre una sola operación es una prueba de estrés, no el tráfico real (40.000 pagos por día son unos 0,5 pagos por segundo en promedio). Si la implementación obliga a cambiar alguno, se cambia aquí y se anota el motivo en el README.

### Fuera de esta medida

- La latencia que agrega la táctica **no** forma parte del criterio de aprobación. Se mide aparte como costo de la táctica (ADR-003).
- La conciliación nocturna con el banco no se prueba aquí.