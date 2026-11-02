## Índice

1. [Actores y sus intercambios](#1-actores-y-sus-intercambios)
2. [Funciones esenciales](#2-funciones-esenciales)
3. [Diagrama de contexto](#3-diagrama-de-contexto)
4. [Primer escenario de calidad: la tensión principal](#4-primer-escenario-de-calidad-la-tensión-principal)
5. [Segundo escenario de calidad: otro atributo](#5-segundo-escenario-de-calidad-otro-atributo)
6. [¿Monolito o distribuido?](#6-monolito-o-distribuido)
7. [Lo síncrono y lo asíncrono del caso](#7-lo-síncrono-y-lo-asíncrono-del-caso)
8. [Borrador del ADR-000](#8-borrador-del-adr-000)

---

## 1. Actores y sus intercambios

> Listar los actores del sistema del caso —personas y sistemas externos— y, para cada uno, qué información intercambia con el sistema: qué le entrega y qué recibe. Un actor sin intercambio de información no es un actor del sistema.

### 1.1 Usuario persona

**Entrega al sistema:**
- Datos de registro e identidad / KYC
- Solicitudes de recarga de saldo
- Solicitudes de envíos de dinero
- Solicitudes de pagos con código QR
- Consulta de historial de movimientos

**Recibe del sistema:**
- Confirmación del registro y validación de identidad
- Confirmación o rechazo de sus operaciones (recargas, envíos y pagos)
- Historial de movimientos
- Comprobantes de las transacciones
- Notificaciones inmediatas de cada operación

### 1.2 Comercio

**Entrega al sistema:**
- Información para generación de códigos QR (estáticos o dinámicos)
- Solicitudes de verificación del estado de un pago
- Solicitudes de retiro del saldo

**Recibe del sistema:**
- QR generado
- Confirmación inmediata del pago recibido
- Información de las transacciones recibidas
- Resultados del retiro de saldo solicitado

### 1.3 Analista de operaciones

**Entrega al sistema:**
- Gestión y resolución de reclamos
- Acciones relacionadas con la conciliación
- Solicitudes de bloqueo o desbloqueo de cuentas por sospecha de fraude

**Recibe del sistema:**
- Información de transacciones para el monitoreo
- Información para la conciliación
- Historial y trazabilidad de operaciones
- Estado de cuentas bloqueadas o con incidencias
- Alertas de operaciones sospechosas

### 1.4 Banco patrocinador

**Entrega al sistema:**
- Resultado de la conciliación diaria
- Información de transferencias y movimientos bancarios
- Confirmación del procesamiento de retiros y depósitos asociados a la billetera

**Recibe del sistema:**
- Archivo o lote de conciliación nocturna
- Información de movimientos de la billetera para contrastar con los fondos custodiados
- Solicitudes de transferencias entre la billetera y cuentas bancarias

### 1.5 Pasarela de recargas

**Entrega al sistema:**
- Confirmación o rechazo de la recarga
- Identificador de la transacción de recarga
- Estado de la operación (exitosa, fallida o pendiente)

**Recibe del sistema:**
- Solicitud de recarga con el monto y el usuario
- Información necesaria para procesar el pago (medio de pago, referencia de la operación)

---

## 2. Funciones esenciales

> Enumerar las cinco a siete funciones sin las cuales el sistema no existe, con una línea por función: qué hace y para quién. No es la lista completa de requisitos del caso —es la esencia. Si al quitar una función el sistema sigue teniendo sentido, no era esencial.

1. **Registro de usuario** con validación de identidad básica (KYC simplificado) para permitir el acceso al sistema y cumplir con la regulación financiera.
2. **Recarga de saldo** desde tarjeta o corresponsal bancario para ingresar fondos a la billetera digital.
3. **Transferencia de dinero** mediante número de celular entre usuarios y también de usuario a comercio mediante código QR.
4. **Consultar saldo e historial de movimientos** para que el usuario verifique las transacciones realizadas y el estado de sus fondos.
5. **Notificación inmediata** de las transacciones a ambas partes para informar al usuario y al comercio sobre la operación realizada.
6. **Conciliar las operaciones** con el banco patrocinador, lo cual permite al analista de operaciones y al banco verificar que todas las transacciones de la billetera coincidan con los fondos custodiados.

---

## 3. Diagrama de contexto

> Dibujar en papel o tablero el diagrama de contexto (C4 nivel 1): el sistema como una caja negra, los actores y sistemas externos alrededor, y flechas etiquetadas con la información que fluye —sin tecnologías ni módulos internos. Adjuntar la fotografía. En el cuadro de texto, explicar una decisión tomada al dibujarlo: qué quedó por fuera de la frontera del sistema y por qué.

Se decidió dejar por fuera de la frontera de la **Billetera digital de bajo monto** al banco patrocinador y a la pasarela de recargas, porque el caso los presenta como actores/sistemas externos que interactúan con la billetera. El banco patrocinador es responsable de custodiar los fondos y realizar transferencias, mientras que la pasarela permite las recargas mediante tarjetas y corresponsales. Por esta razón, la billetera se representa como el sistema central y estos elementos como sistemas externos que intercambian información con ella.

<img width="1620" height="871" alt="image1" src="https://github.com/user-attachments/assets/941bdbb2-62cc-4ff6-8c48-2ba66edc1c17" />


---

## 4. Primer escenario de calidad: la tensión principal

> Tomar la primera «demanda de calidad conocida» del caso y convertirla en un escenario completo de seis partes: fuente, estímulo, artefacto, entorno, respuesta y medida. La medida debe ser un número verificable —sin medida no hay escenario.

### Latencia en la caja

| Parte | Descripción |
|---|---|
| **Fuente** | Un cliente pagando con QR en una tienda de barrio, en hora pico. |
| **Estímulo** | El QR se escanea y se envía la solicitud de pago sobre una red celular 3G/4G mediocre, con latencia y pérdida de paquetes variables. |
| **Artefacto** | El módulo de procesamiento de pagos (validación de saldo, reglas antifraude y confirmación). |
| **Entorno** | Operación normal del sistema, con concurrencia alta (parte de los 40.000 pagos diarios concentrados en horas pico) y condiciones de red no ideales, típicas de comercios de barrio. |
| **Respuesta** | El sistema valida saldo, ejecuta las reglas antifraude que estén activas, descuenta el monto y envía la confirmación visual al comercio, sin exponerlo a reintentos manuales. |
| **Medida** | El 95% de los pagos QR se confirman en menos de 2 segundos, medido de extremo a extremo (desde el escaneo hasta la confirmación en pantalla del tendero). |

---

## 5. Segundo escenario de calidad: otro atributo

> Redactar un segundo escenario completo sobre un atributo de calidad distinto al anterior (otra de las demandas del caso, o una tensión que el grupo identifique). Mismas seis partes, misma exigencia con la medida.

### Consistencia transaccional

| Parte | Descripción |
|---|---|
| **Fuente** | El cliente que reintenta un envío de dinero o un pago porque su app no recibió confirmación a tiempo (aunque la operación original sí haya llegado al servidor). |
| **Estímulo** | Llega una segunda solicitud idéntica (o parcialmente procesada) para la misma transacción, debido a un corte o demora de red durante el primer intento. |
| **Artefacto** | El motor de transacciones y el libro contable interno de la billetera (donde se registran los movimientos de saldo). |
| **Entorno** | Condición de falla intermitente de red, coincidiendo con picos de tráfico, es decir, el peor momento posible. |
| **Respuesta** | El sistema reconoce la solicitud como duplicada (por ejemplo, mediante una clave de idempotencia asociada al intento original), no vuelve a mover saldo, y devuelve al cliente el mismo resultado de la transacción original. |
| **Medida** | 0% de transacciones duplicadas o pérdidas ante reintentos; el saldo de ningún usuario queda negativo ni inflado, ni siquiera de forma transitoria (verificable contra el libro contable interno al cierre del día). |

---

## 6. ¿Monolito o distribuido?

> Para la primera versión del sistema: ¿un monolito o servicios separados? Justificar con las tensiones del caso —no con preferencias— y declarar explícitamente qué sacrifica la opción elegida. Una decisión sin trade-off declarado no es una decisión.

Para la primera versión se propone una **arquitectura distribuida**, manteniendo el procesamiento financiero crítico dentro de un núcleo transaccional cohesionado. La decisión se fundamenta en las tensiones de calidad planteadas por el caso y no únicamente en expectativas de crecimiento.

La primera tensión es la **latencia en caja**. El pago mediante código QR debe confirmarse en menos de dos segundos para el 95 % de las operaciones, incluso sobre redes celulares de calidad limitada. Por ello, el camino crítico del pago debe involucrar solamente las operaciones indispensables: validar la solicitud, comprobar el saldo, aplicar las reglas antifraude necesarias, registrar el movimiento contable y devolver la confirmación. Procesos secundarios como notificaciones, generación de comprobantes, estadísticas y conciliación no deben formar parte de este camino síncrono y pueden ejecutarse mediante servicios independientes y procesamiento asíncrono. De esta manera, una sobrecarga o falla en estos procesos no incrementa directamente el tiempo de respuesta del pago.

La segunda tensión es la **consistencia transaccional**. Aunque se adopte una arquitectura de microservicios, no se distribuirá la responsabilidad del saldo entre varios servicios. El servicio de transacciones será el único responsable del libro contable y de modificar los saldos, utilizando transacciones atómicas e idempotencia para evitar que reintentos provocados por fallas de red generen movimientos duplicados. Los demás servicios consumirán los resultados de las transacciones sin tener autoridad para modificar directamente el saldo. Así se evita convertir una operación financiera crítica en una transacción distribuida entre múltiples servicios.

De igual manera, la separación permite que servicios como notificaciones, comprobantes, reportes o conciliación puedan fallar o quedar temporalmente pendientes sin detener necesariamente los pagos entre usuarios y comercios. Además, los eventos asociados a cada operación pueden conservarse para construir la trazabilidad requerida por el regulador y posteriormente ejecutar procesos de conciliación o auditoría.

**Trade-off sacrificado:**

La elección de microservicios sacrifica simplicidad operativa y de desarrollo. En comparación con un monolito, aparecen comunicaciones por red, más puntos de falla, despliegues independientes, mecanismos de mensajería, observabilidad distribuida y mayor dificultad para rastrear una operación entre componentes. También se vuelve más complejo mantener la consistencia cuando una operación atraviesa varios servicios. Este costo es especialmente relevante porque el caso establece que existe un equipo pequeño de operaciones. Por esta razón, se acepta la complejidad adicional únicamente en los procesos cuya separación aporta aislamiento de fallos, procesamiento asíncrono o escalamiento independiente, mientras que la lógica financiera crítica —saldo, movimiento de dinero y libro contable— permanece concentrada en un único servicio transaccional.

---

## 7. Lo síncrono y lo asíncrono del caso

> Identificar en el caso una operación que debe ser síncrona (quien la pide necesita el resultado en esa misma respuesta) y una que debería procesarse por una cola de mensajes. Justificar ambas y describir qué ocurre en cada una si el otro extremo está caído en ese momento.

### Operación síncrona

El pago en el comercio mediante código QR debe ser síncrono, ya que la persona en caja y el tendero necesitan conocer inmediatamente si el pago fue aprobado o rechazado para entregar el producto o el cambio en menos de dos segundos. Si el servicio que confirma el pago o actualiza el saldo no responde, la transacción no debe marcarse como exitosa, entonces el sistema debe devolver un estado de error y evitar cobrar dos veces al usuario; si el cliente reintenta el pago, la arquitectura deberá usar idempotencia para garantizar que la operación se ejecute exactamente una vez.

### Operación asíncrona

El caso menciona que la conciliación es nocturna y por lotes, por lo que no ocurre durante cada pago. Se procesa después de que las transacciones del día ya fueron registradas, evitando afectar la latencia de los pagos QR. Si el banco patrocinador no está disponible en el momento de la conciliación, las transacciones del día permanecen registradas en la billetera y la conciliación queda pendiente para reintentarse cuando el banco vuelva a estar disponible. Los pagos y transferencias dentro de la billetera pueden seguir funcionando, ya que la conciliación no es una operación en tiempo real.

---

## 8. Borrador del ADR-000

> Escribir el borrador del ADR-000 del proyecto: qué problema de negocio resuelve el sistema, qué está en juego si funciona mal, y cuáles dos o tres atributos de calidad van a mandar el diseño, con su porqué. Cerrar la respuesta indicando qué integrante del grupo aportó cada parte de este cuestionario.

### ADR-000

#### Contexto y problema de negocio

El sistema debe soportar el lanzamiento de una billetera digital de bajo monto orientada a transferencias interpersonales y pagos con código QR en comercios de barrio, con una meta de escala de 150.000 usuarios y 40.000 transacciones diarias durante el primer año. Los fondos están respaldados por un banco patrocinador, contra el cual se ejecuta una conciliación diaria por lotes. El punto de fricción operativa se concentra en el punto de venta: el comercio requiere confirmación de pago en un margen estrictamente acotado para no interrumpir su flujo de atención al cliente.

#### Riesgo de negocio (qué está en juego)

Dos modos de falla son inaceptables para la viabilidad del producto:

- **Falla de experiencia en punto de venta:** una confirmación de pago que exceda el umbral perceptible de espera, especialmente si ocurre de forma repetida, provoca abandono del canal digital por parte del comercio, con la consecuente pérdida de adopción.
- **Falla de integridad contable:** cualquier pérdida, duplicación o descuadre de saldo no constituye un defecto de software ordinario, sino un incumplimiento con implicaciones regulatorias directas frente al supervisor financiero y al banco patrocinador, dado el carácter inmutable y auditable que exige el dominio de pagos.

#### Atributos de calidad que gobiernan el diseño

**1. Integridad**

Toda transferencia o pago debe ejecutarse exactamente una vez, sin importar reintentos del cliente, cortes de red a mitad de operación o fallas intermitentes. El saldo de un usuario no puede quedar negativo ni inflado, ni siquiera de forma transitoria. Este atributo es innegociable porque el dinero de los usuarios está custodiado por un tercero (el banco patrocinador) y cualquier descuadre compromete directamente esa relación de confianza y la posición legal de la empresa.

**2. Rendimiento**

El pago con QR debe confirmarse en menos de 2 segundos en el percentil 95, incluso sobre redes celulares de calidad mediocre. Este umbral no es una preferencia de experiencia de usuario: es la condición que determina si el comercio de barrio adopta o abandona el canal digital. Cualquier validación o control adicional que se incorpore al flujo de pago debe descontarse de ese mismo presupuesto de tiempo, no sumarse a él.

**3. Auditabilidad**

Cada operación debe quedar registrada de forma inalterable y reconstruible ante el supervisor financiero, con el sistema operando de forma continua (24/7), sin ventanas de mantenimiento que interrumpan la disponibilidad. Este atributo responde a una obligación regulatoria explícita del dominio de pagos, no a una buena práctica opcional: la trazabilidad total es condición de operación legal del negocio.

#### Justificación de la priorización

Estos tres atributos se seleccionan porque son, literalmente, las tres tensiones que el caso identifica como definitorias del sistema, y no admiten postergación ni solución parcial: comprometer la integridad expone a la empresa a un problema legal, comprometer la latencia expone al negocio a perder su canal de adopción en el comercio de barrio, y comprometer la auditabilidad expone a la empresa frente al regulador.

#### Distribución de aportes del grupo

- **Puntos 1 y 2:** desarrollados de manera conjunta por todos los integrantes durante la clase.
- **Punto 3:** elaborado por Diego Cuadros.
- **Puntos 4 y 5:** desarrollados por Isabella Correa y Josué Pérez.
- **Punto 6:** discutido y definido de manera grupal; su redacción final, junto con el punto 7, estuvo a cargo de Anyela Herrera y Daniela Barreto.
- **Punto 8:** elaborado por Jesús Lozano.