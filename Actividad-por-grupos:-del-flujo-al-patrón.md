## PASO A PASO DEL FLUJO

| PASO | QUIÉN | SÍNCRONO O EVENTO | SI FALLA | SI SE REPITE |
|---|---|---|---|---|
| Validar transferencia | Pagos (microservicio) | Síncrono | Sin problema. Nada se ha movido. Se rechaza la operación y se lanza error al cliente. | No pasa nada, ya se validó |
| Validar saldo | Ledger (microservicio) | Síncrono | Sin problema tampoco. | No pasa nada, ya se validó |
| Debitar dinero | Ledger (microservicio) | Síncrono | Si se lanza el error "no se ha podido debitar" no hay problema, pero en caso de timeout no se sabe si el débito se realizó, lo que puede producir un doble débito al reintentar. | Si se reintenta sin idempotencia, al origen le pueden debitar el dinero dos veces. |
| Acreditar dinero | Ledger (microservicio) | Síncrono | Escenario crítico: si el débito se realizó correctamente y no se acredita, el dinero puede quedar como perdido. | Si se reintenta sin idempotencia, el destino puede recibir el dinero dos veces. |
| Notificar usuario | Notificaciones (microservicio) | Evento | Se puede reintentar sin afectar el dinero; en el peor caso el usuario no se entera a tiempo. Pasa muy seguido en algunos bancos virtuales de hecho. | Sin problema, en el peor caso el usuario recibe la notificación duplicada. |