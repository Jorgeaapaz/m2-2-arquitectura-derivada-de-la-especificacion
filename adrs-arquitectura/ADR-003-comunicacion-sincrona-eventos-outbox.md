# ADR-003 · Comunicación entre módulos: síncrona para lo crítico, eventos + outbox para lo demás

## Estado
Aceptada · 2026-07-24

## Contexto

El Context Map de `02-bounded-contexts.md` ya establece el tipo de relación por arista, y esta decisión formaliza cómo se implementa cada tipo dentro del monolito (ADR-001):

- **Reservations → Availability** es Customer/Supplier vía la interfaz `RoomAvailabilityService` ya tipada en `04-contracts.ts` — llamada in-process, síncrona, dentro de la misma transacción de base de datos que crea la reserva (necesario para el invariante `availableRooms >= 0`, NFR-012-equivalente de la fase de spec sobre condiciones de carrera).
- **Reservations → Payments** es Anti-Corruption Layer — llamada síncrona (`charge`), con timeout de 10s y circuit breaker heredados de `06-resilience-spec.yaml`.
- **Reservations → Notifications** es Customer/Supplier, pero el contrato `createReservation` (postcondición 6) exige solo que el "email de confirmación" quede **encolado**, no enviado — "no garantiza envío inmediato, pero sí que se encola". Esto es evidencia directa de que la entrega puede ser asíncrona sin violar ningún contrato.
- **Reservations → Catalog** (invalidación de caché) se describe en el ADR de caché de la fase de spec como algo que ocurre "al crear/cancelar reserva" — un disparador basado en evento, no una llamada bloqueante dentro del flujo de checkout.

FR-008 (email de confirmación) es explícitamente "no crítico" según la jerarquía de degradación de `06-resilience-spec.yaml` (nivel `nice_to_have`/`important` según el flujo) — email que falla no debe revertir ni bloquear una reserva ya pagada.

> 💡 **NOTA · V6/V7** — El Context Map no es un diagrama decorativo: cada arista de `02-bounded-contexts.md` ya dice si la relación es síncrona, asíncrona o ACL. Esta decisión traduce ese mapa a un mecanismo técnico concreto sin inventar una relación distinta a la ya documentada.

## Decisión

- **Flujos síncronos in-process** (llamada directa a función/método, sin cola): `Reservations.check()`/`blockRoom()` sobre `Availability`; `Reservations.charge()`/`refund()` sobre `Payments`.
- **Bus de eventos in-process con patrón outbox** para todo lo demás: dentro de la misma transacción de PostgreSQL que persiste el cambio de estado de `Reservation` (o de `Hotel`/`RoomType`), se inserta una fila en una tabla `outbox` (`id, aggregate_type, aggregate_id, event_type, payload JSONB, created_at, dispatched_at`). Un proceso *dispatcher*, dentro del mismo monolito, relee `outbox` cada pocos segundos y publica al bus in-process los eventos `ReservationConfirmed`, `ReservationCancelled`, `ReservationCompleted`, `ReservationModified`, `PaymentSucceeded`, `PaymentFailed`. `Notifications` y `Catalog` (invalidación de caché) consumen estos eventos de forma asíncrona.
- **Webhooks entrantes de Stripe** se tratan como eventos externos no confiables: `Payments` valida la firma del webhook antes de traducirlo a `PaymentSucceeded`/`PaymentFailed` en el bus interno — nunca se ejecuta lógica de negocio directamente desde el cuerpo del webhook sin esa validación previa.

## Consecuencias

### Positivas
- El patrón outbox garantiza que un evento se publica si y solo si la transacción de negocio que lo origina se confirma — sin el riesgo de "reserva creada pero evento perdido" de un dual-write ingenuo.
- Un fallo de SendGrid o de Redis (invalidación de caché) nunca bloquea ni revierte una reserva ya pagada — consistente con la jerarquía de degradación ya decidida en la fase de spec.
- Toda la infraestructura de mensajería vive dentro del mismo proceso — sin coste operativo de un broker externo, coherente con el presupuesto de infraestructura asumido (A-002, 300-500 €/mes).

### Negativas (trade-offs aceptados)
- El *dispatcher* de outbox introduce una latencia de propagación no instantánea (polling periódico) entre "reserva confirmada" y "email enviado"/"caché invalidada" — aceptable porque ninguna restricción exige entrega inmediata de esos efectos secundarios (a diferencia de NFR-005 de la fase de spec, propagación de stock, que no existe como tal en HotelReserva).
- Si el monolito cae entre el commit de la fila `outbox` y su despacho, hay una ventana en la que el evento existe pero no se ha publicado — se resuelve con reintento del propio dispatcher al reiniciar (idempotencia por `event_type` + `aggregate_id` en los consumidores), pero añade una pieza de infraestructura interna a mantener.
- Si en el futuro se extrae un bounded context como servicio independiente (opcionalidad señalada en ADR-001), este bus in-process deja de ser suficiente y hay que migrar a un broker real — deuda técnica aceptada conscientemente para el MVP.

## Alternativas descartadas

### A · Message broker externo (Kafka, RabbitMQ, SQS)
**Por qué se descartó:**
- Sobreingeniería frente al volumen real: NFR-006 exige soportar solo 1.000 reservas/día (~0.7 eventos/minuto en promedio), muy por debajo del punto donde un broker dedicado aporta valor sobre una tabla outbox.
- Coste operativo adicional (otro servicio que monitorizar, otro punto de fallo) no justificado por el presupuesto asumido (A-002) ni por el tamaño de equipo (A-001, sin experiencia de broker mencionada en las fuentes).

### B · Llamadas síncronas directas para todo (incluido email y caché)
**Por qué se descartó:**
- Contradice directamente la jerarquía de degradación de `06-resilience-spec.yaml`, que clasifica el envío de email como no crítico y exige que su fallo no bloquee la reserva.
- Encadenar Stripe → SendGrid → invalidación de Redis de forma síncrona en la misma petición HTTP alargaría la latencia p95 de `POST /api/reservations` innecesariamente, arriesgando el cumplimiento de NFR-002 (pago p95 < 5s).

### C · Dual write sin outbox (escribir la reserva en la DB y, en el siguiente statement, intentar publicar el evento)
**Por qué se descartó:**
- Introduce una ventana de inconsistencia no acotada: si el proceso cae entre ambas escrituras, la reserva queda `CONFIRMED` sin que Notifications ni Catalog se enteren nunca, sin ningún mecanismo de recuperación — justo el tipo de bug silencioso que el patrón outbox existe para prevenir.

## Re-evaluación
**Umbral cuantificado (revisión de cumplimiento F-04, 2026-07-24):** ninguna fuente de HotelReserva define un SLO de latencia de propagación de eventos, así que se propone aquí como decisión nueva de esta revisión, no como cita de las fuentes: revisar esta decisión si la latencia de despacho de outbox (`event_dispatch_latency_seconds`, p95, medida desde el commit de la fila `outbox` hasta su publicación al bus) **supera 30 segundos de forma sostenida durante 15 minutos**, o si el backlog de filas `outbox` no despachadas supera las 500 filas. Revisar también si algún bounded context se extrae como servicio independiente (ver ADR-001), momento en el que un broker externo real pasaría a ser necesario.

## Referencias
- Arquitectura: `03-arquitectura.md` (sección 2.3/ADR-003, sección 5)
- ADRs relacionados: ADR-001 (granularidad), ADR-002 (patrón interno), ADR-005 (disponibilidad), ADR-006 (pasarela de pago)

---
