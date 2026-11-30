# ADR 0008: Confirmación sin respuesta y cambios simultáneos

- **Estado:** aceptada
- **Fecha:** 2026-11-30
- **Issue:** #43
- **Complementa:** [ADR 0004](0004-proceso-de-reserva.md), [ADR 0005](0005-telefono-con-outbox-y-resultados.md) y [ADR 0006](0006-recuperacion-y-reconciliacion.md)

## Contexto

Probando casos borde aparecieron tres problemas relacionados:

1. Si la confirmación del hold se queda **sin respuesta** (timeout o 5xx después de los reintentos), el proceso pasaba a `FAILED`. Es un estado final, así que si la cátedra sí la había recibido, el pedido de teléfono se ignoraba y la reconciliación no lo miraba. El anexo §18.4 dice que un timeout no prueba que la operación haya fallado.
2. El **pedido de teléfono** que llegaba con el proceso todavía en `HELD` se rechazaba para que Kafka lo reintentara 2 veces. Si la confirmación tardaba más que eso, el evento se descartaba. La reconciliación pasaba el proceso a `WAITING_FOR_PHONE`, pero sin el id del pedido, y el usuario no podía responderlo.
3. Cuando REST y Kafka cambiaban el mismo proceso a la vez, `@Version` evitaba que uno pisara al otro, pero el cliente recibía `500 INTERNAL_ERROR`.

## Decisión

1. **Sin respuesta, el proceso queda en `HELD`.** Al cliente se le responde `503 CATEDRA_UNAVAILABLE`, y la reserva queda en curso. Un rechazo explícito de la cátedra se sigue cerrando como antes (`EXPIRED` o `FAILED`).
2. **El pedido de teléfono prueba la confirmación.** La cátedra solo lo publica para un hold confirmado, así que sobre un proceso en `HELD` se aplica directamente: pasa a `WAITING_FOR_PHONE` con los datos del pedido. No depende de los reintentos de Kafka.
3. **Un choque de versiones es `409 CONCURRENT_UPDATE`.** Lo traduce el adapter de persistencia. Si el que choca es el guardado de la confirmación, lo que guardó el evento es más nuevo, y se devuelve eso.

## Alternativas consideradas

| Opción | Por qué no |
|---|---|
| Solo dejarlo en `HELD` (sin el punto 2) | El pedido de teléfono se perdería igual, y el usuario quedaría bloqueado con una reserva que no puede completar. |
| Más reintentos de Kafka para el pedido | Frena toda la partición mientras espera, y no alcanza si la respuesta no llega nunca. |
| Guardar el evento aparte y aplicarlo al confirmar | Otra tabla y otro proceso para algo que el propio evento ya demuestra. |
| Lock pesimista en lugar de `@Version` | Tendría la fila tomada mientras se espera a la cátedra. |

## Consecuencias

- Si la cátedra **no** había recibido la confirmación, el usuario tiene una reserva en curso hasta que vence el hold (10 minutos como mucho), y hasta entonces no puede pedir otra. Antes podía reintentar en el momento.
- La reconciliación sigue siendo la red de seguridad: si además se pierde el evento, pasa el proceso a `WAITING_FOR_PHONE`, sin el pedido. Ese caso no se puede completar, porque `GET /api/appointments` no informa el id del pedido, y vence con el hold.
- Probado contra la cátedra el 30/11, con un proxy que reenvía la confirmación y descarta la respuesta: la cátedra la aceptó (`202`, y `409` en los dos reintentos), Turnos respondió `503`, y el pedido de teléfono que llegó por Kafka completó el proceso hasta `CONFIRMED`.
- `CONFIRMATION_IN_FLIGHT` se mantiene para los resultados que llegan con el proceso en `HELD`.
