


workspace "Billetera digital de bajo monto" "Vista C4 de contenedores para la transferencia entre usuarios (RF-03)" {
    model {
        remitente = person "Usuario remitente" "Solicita una transferencia mediante el numero celular del destinatario."
        destinatario = person "Usuario destinatario" "Recibe el dinero y la notificacion de la transferencia."

        billetera = softwareSystem "Billetera digital de bajo monto" "Permite enviar dinero entre usuarios y consultar sus movimientos." {
            gateway = container "API Gateway" "Autentica y enruta las solicitudes de los usuarios." "Kong"
            pagos = container "ms-pagos" "Orquesta la transferencia y devuelve la confirmacion; no modifica saldos." "Go + gRPC"
            identidad = container "ms-identidad" "Resuelve el destinatario por celular y valida el estado de las cuentas." "Java + Spring Boot"
            antifraude = container "ms-antifraude" "Evalua las reglas de riesgo antes de mover dinero." "Go + gRPC"
            cache = container "Cache de pagos" "Datos transitorios e idempotencia de respuesta; no es la fuente de verdad del dinero." "Redis" {
                tags "Database"
            }
            ledger = container "ms-ledger" "Unico responsable de validar saldo, debitar y acreditar atomica e idempotentemente." "Go + gRPC"
            bdLedger = container "BD contable" "Saldos, asientos de doble entrada, claves de idempotencia y tabla outbox." "PostgreSQL" {
                tags "Database"
            }
            kafka = container "Broker de eventos" "Conserva TransaccionConfirmada hasta su consumo." "Apache Kafka" {
                tags "Broker"
            }
            notificaciones = container "ms-notificaciones" "Consume el evento y notifica al remitente y al destinatario." "Node.js + NestJS"
            bdNotificaciones = container "BD de notificaciones" "Registra envios y deduplica por evento, destinatario y canal." "MongoDB" {
                tags "Database"
            }
        }

        proveedor = softwareSystem "Proveedor de notificaciones" "Servicio externo para entregar mensajes push, SMS o correo."

        remitente -> gateway "Solicita envio P2P con clave de idempotencia" "HTTPS/REST, sincrono" {
            tags "Sincrona"
        }
        gateway -> pagos "Enruta la orden de transferencia y espera el resultado" "gRPC, sincrono" {
            tags "Sincrona"
        }
        pagos -> cache "Busca respuesta previa y estado cacheado" "Redis, sincrono" {
            tags "Sincrona"
        }
        pagos -> identidad "Resuelve celular y verifica cuentas si falta dato en cache" "gRPC, sincrono, con timeout" {
            tags "Sincrona"
        }
        pagos -> antifraude "Solicita evaluacion rapida de riesgo" "gRPC, sincrono, con timeout" {
            tags "Sincrona"
        }
        pagos -> ledger "Aplica transferencia: validar saldo, debitar y acreditar (una sola llamada)" "gRPC, sincrono, clave de idempotencia" {
            tags "Sincrona"
        }
        ledger -> bdLedger "Confirma debito, credito y evento outbox en una transaccion ACID" "SQL, sincrono" {
            tags "Sincrona"
        }
        ledger -> kafka "Publica TransaccionConfirmada desde outbox, despues del commit" "Kafka, asincrono; entrega al menos una vez" {
            tags "Asincrona"
        }
        kafka -> notificaciones "Entrega TransaccionConfirmada para ambos usuarios" "Kafka, asincrono; entrega al menos una vez" {
            tags "Asincrona"
        }
        notificaciones -> bdNotificaciones "Consulta y registra estado de cada aviso para deduplicar" "MongoDB, sincrono en el consumidor" {
            tags "Sincrona"
        }
        notificaciones -> proveedor "Solicita entrega de los avisos" "HTTPS/SMTP, sincrono fuera del flujo P2P" {
            tags "Sincrona"
        }
        proveedor -> remitente "Entrega aviso de dinero enviado" "Push/SMS/correo, asincrono" {
            tags "Asincrona"
        }
        proveedor -> destinatario "Entrega aviso de dinero recibido" "Push/SMS/correo, asincrono" {
            tags "Asincrona"
        }
    }

    views {
        container billetera "TransferenciaP2P" "Contenedores involucrados en un envio entre usuarios." {
            include *
            autoLayout lr
        }
        styles {
            element "Person" {
                shape Person
                background #17324D
                color #FFFFFF
            }
            element "Container" {
                background #2364AA
                color #FFFFFF
            }
            element "Database" {
                shape Cylinder
                background #697586
                color #FFFFFF
            }
            element "Broker" {
                shape Pipe
                background #7756A8
                color #FFFFFF
            }
            relationship "Sincrona" {
                style solid
                color #475569
            }
            relationship "Asincrona" {
                style dashed
                color #0F766E
            }
        }
    }
}




