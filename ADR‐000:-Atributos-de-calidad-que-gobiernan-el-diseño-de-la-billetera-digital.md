## Contexto

El sistema debe soportar el lanzamiento de una billetera digital de bajo monto orientada a transferencias interpersonales y pagos con código QR en comercios de barrio, con una meta de escala de 150.000 usuarios y 40.000 transacciones diarias durante el primer año. Los fondos están respaldados por un banco patrocinador, contra el cual se ejecuta una conciliación diaria por lotes. El punto de fricción operativa se concentra en el punto de venta: el comercio requiere confirmación de pago en un margen estrictamente acotado para no interrumpir su flujo de atención al cliente.

### Riesgo de negocio (qué está en juego)

Dos modos de falla son inaceptables para la viabilidad del producto:

- **Falla de experiencia en punto de venta**: una confirmación de pago que exceda el umbral perceptible de espera, especialmente si ocurre de forma repetida, provoca abandono del canal digital por parte del comercio, con la consecuente pérdida de adopción.
- **Falla de integridad contable**: cualquier pérdida, duplicación o descuadre de saldo no constituye un defecto de software ordinario, sino un incumplimiento con implicaciones regulatorias directas frente al supervisor financiero y al banco patrocinador, dado el carácter inmutable y auditable que exige el dominio de pagos.

## Decisión

Se establecen los siguientes tres atributos de calidad como prioritarios y no negociables para gobernar todas las decisiones de arquitectura del sistema:

### 1. Integridad

Toda transferencia o pago debe ejecutarse **exactamente una vez**, sin importar reintentos del cliente, cortes de red a mitad de operación o fallas intermitentes. El saldo de un usuario no puede quedar negativo ni inflado, ni siquiera de forma transitoria.

Este atributo es innegociable porque el dinero de los usuarios está custodiado por un tercero (el banco patrocinador) y cualquier descuadre compromete directamente esa relación de confianza y la posición legal de la empresa.

### 2. Rendimiento

El pago con QR debe confirmarse en **menos de 2 segundos en el percentil 95**, incluso sobre redes celulares de calidad mediocre.

Este umbral no es una preferencia de experiencia de usuario: es la condición que determina si el comercio de barrio adopta o abandona el canal digital. Cualquier validación o control adicional que se incorpore al flujo de pago debe descontarse de ese mismo presupuesto de tiempo, no sumarse a él.

### 3. Auditabilidad

Cada operación debe quedar registrada de forma **inalterable y reconstruible** ante el supervisor financiero, con el sistema operando de forma continua (24/7), sin ventanas de mantenimiento que interrumpan la disponibilidad.

Este atributo responde a una obligación regulatoria explícita del dominio de pagos, no a una buena práctica opcional: la trazabilidad total es condición de operación legal del negocio.

## Justificación de la priorización

Estos tres atributos se seleccionan porque son, literalmente, las tres tensiones que el caso identifica como definitorias del sistema, y no admiten postergación ni solución parcial:

- Comprometer la **integridad** expone a la empresa a un problema legal.
- Comprometer la **latencia** expone al negocio a perder su canal de adopción en el comercio de barrio.
- Comprometer la **auditabilidad** expone a la empresa frente al regulador.

## Consecuencias

- Toda decisión arquitectónica posterior (patrones de concurrencia, elección de base de datos, estrategia de mensajería, diseño de APIs, estrategia de despliegue) deberá evaluarse explícitamente contra estos tres atributos antes de ser aceptada.
- Cualquier trade-off que sacrifique integridad o auditabilidad en favor de rendimiento (o viceversa) requiere justificación explícita en un ADR posterior, dado el carácter no negociable declarado aquí.
- El presupuesto de latencia de 2s p95 debe tratarse como un recurso compartido y finito: nuevos controles (antifraude, validaciones adicionales, etc.) se diseñan para operar dentro de ese presupuesto, no fuera de él.