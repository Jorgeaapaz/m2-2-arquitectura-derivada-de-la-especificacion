# ADR-005 · Cálculo y caché de disponibilidad/búsqueda

## Estado
Aceptada · 2026-07-24 — **hereda y extiende** la decisión de la fase de spec (`ADR-003-estrategia-cache.md`, aceptada 2026-03-20), renumerada como ADR-005 en este conjunto.

## Contexto

**Heredado de la fase de spec:** NFR-001 exige que `GET /api/hotels/search` responda en p95 < 500ms; las queries de búsqueda implican JOIN entre `hotels`, `room_types` y `room_availability`, y sin caché tardan 200-800ms bajo carga; NFR-005 (10.000 usuarios concurrentes) genera queries repetitivas sobre ciudades/fechas populares.

**Extensión de la fase de arquitectura:** `02-bounded-contexts.md` justifica explícitamente por qué Availability es un bounded context propio — evidencia directa: la interfaz `RoomAvailabilityService` ya está diferenciada en `04-contracts.ts`, y el modelo de datos dedica una entidad exclusiva (`RoomAvailability`, bucket por `hotelId + roomTypeId + date`) con el comentario "para evitar race conditions". Esto es, en sí mismo, una **materialización pre-calculada por día** — no se deriva la disponibilidad contando reservas solapadas en tiempo de consulta, sino que se mantiene un contador (`totalRooms, bookedRooms, blockedRooms, availableRooms`) actualizado en cada evento.

> 💡 **NOTA · V1** — NFR-001 es el ejemplo de libro de cómo un NFR manda sobre la arquitectura: nadie pidió "quiero Redis" ni "quiero una tabla de disponibilidad por día"; ambas decisiones existen porque 500ms de p95 bajo 10.000 usuarios concurrentes no es alcanzable con JOINs en tiempo real sobre reservas solapadas.

## Decisión

Se mantiene **Redis 7 como caché de resultados de búsqueda** (clave `search:{city}:{checkIn}:{checkOut}:{filters_hash}`, TTL 5 minutos, fallthrough a PostgreSQL si Redis no responde en 500ms), heredado sin cambios del ADR original de la fase de spec.

Se extiende con el **modelo de disponibilidad** como decisión propia (Paso 2.5 de esta skill, dado que el perfil de carga de Availability lo justifica como punto caliente diferenciado):
- La tabla `room_availability` (esquema `availability`, ADR-004) es la materialización pre-calculada — cada fila representa la disponibilidad de un `roomType` en un hotel para un día concreto, evitando recalcular disponibilidad contando reservas en cada consulta.
- **Índice compuesto** `(hotel_id, room_type_id, date)` sobre `room_availability`, necesario para que tanto las consultas de rango de fechas de Catalog como las escrituras `SERIALIZABLE` de Reservations sean eficientes — inferencia directa de la propia clave de la entidad definida en `03-specs/spec-estructural.md`, no una restricción nueva inventada.
- **Invalidación de caché de búsqueda:** ocurre exclusivamente a través del evento `ReservationConfirmed`/`ReservationCancelled` publicado vía el patrón outbox de ADR-003 — no hay invalidación directa desde `Availability` a `Redis`; siempre pasa por el mismo mecanismo de eventos, evitando dos rutas de invalidación divergentes.

## Consecuencias

### Positivas (heredadas)
- Búsquedas repetidas servidas en < 10ms; reduce ~60% la carga de PostgreSQL en queries de búsqueda; cache hit ratio esperado 40-60%.
- Fallthrough transparente: si Redis cae, el sistema sigue funcionando, solo más lento (degradación elegante).

### Positivas (nuevas de esta extensión)
- El índice compuesto sobre `room_availability` acota el coste de las consultas de rango de fechas incluso en el peor caso (sin caché), dando un límite superior razonable a la latencia de fallback.
- Unificar la invalidación de caché a través del bus de eventos de ADR-003 (en vez de una llamada directa) hace que Catalog no necesite conocer los detalles internos de Reservations, preservando el aislamiento de bounded contexts.

### Negativas (heredadas)
- Datos potencialmente desactualizados hasta 5 minutos — un hotel sin habitaciones puede seguir apareciendo en búsquedas; mitigado porque la disponibilidad real se reverifica en la precondición 9 del contrato `createReservation`.
- Redis añade otro servicio que monitorizar, backupear y actualizar.

### Negativas (nuevas de esta extensión)
- La invalidación vía outbox (ADR-003) es asíncrona, no instantánea — durante la ventana entre el commit de la reserva y el despacho del evento, la caché de Catalog puede mostrar disponibilidad ya obsoleta (superpuesto, no sustituye, al TTL de 5 minutos ya aceptado en el ADR original).
- El aislamiento `SERIALIZABLE` de `room_availability` puede convertirse en un cuello de botella si muchos viajeros compiten por el mismo hotel/fecha en un pico (p. ej. una oferta viral) — no hay evidencia en las fuentes de un mecanismo de partición o sharding para ese caso extremo; se acepta el riesgo para el MVP.

## Alternativas descartadas

### A · Sin caché (solo PostgreSQL) — heredada
**Por qué se descartó:** p95 de 800ms bajo carga, no cumple NFR-001 (500ms).

### B · Elasticsearch — heredada
**Por qué se descartó:** las búsquedas son por campos estructurados (ciudad, fecha, precio), no full-text; añadiría otro sistema que operar sin beneficio proporcional para un equipo de 5-8 developers (A-001).

### C · CDN / Edge cache — heredada
**Por qué se descartó:** la disponibilidad cambia con cada reserva; un CDN con TTL corto no aporta ventaja significativa sobre Redis local, y añade otra capa de invalidación a coordinar.

### D · Derivar disponibilidad en tiempo de consulta (contar reservas solapadas por rango de fechas) — nueva de esta extensión
**Por qué se descartó:** exigiría un `COUNT`/agregación sobre `reservations` en cada búsqueda y en cada intento de reserva, mucho más costoso bajo NFR-005 (10.000 usuarios concurrentes) que leer un contador ya materializado por día; además, complicaría el aislamiento `SERIALIZABLE` al operar sobre un conjunto de filas variable en vez de una fila concreta por día.

## Re-evaluación
Igual que en el ADR original: revisar si el cache hit ratio cae de forma sostenida por debajo del 30% (el TTL de 5 min dejaría de aportar valor proporcional a su coste de invalidación). Adicionalmente (nuevo en esta extensión): revisar si aparece evidencia de contención real en `room_availability` bajo picos de demanda concentrada en un mismo hotel/fecha — señal de que el particionado o un mecanismo de reserva optimista adicional sería necesario.

## Referencias
- Arquitectura: `03-arquitectura.md` (sección 2.5/ADR-005)
- Fase de spec: `ADR-003-estrategia-cache.md` (decisión original, íntegramente incorporada aquí)
- ADRs relacionados: ADR-003 (comunicación/outbox), ADR-004 (persistencia), ADR-008 (frontend)

---
