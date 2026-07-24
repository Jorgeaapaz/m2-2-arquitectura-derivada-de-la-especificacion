# ADR-004 · Persistencia: PostgreSQL con réplica activa-pasiva y esquemas lógicos por bounded context

## Estado
Aceptada · 2026-07-24 — **hereda y extiende** la decisión de la fase de spec (`ADR-001-base-de-datos.md`, aceptada 2026-03-15), renumerada como ADR-004 en este conjunto.

## Contexto

**Heredado de la fase de spec:** FR-007/FR-009 requieren transacciones ACID (no se puede cobrar sin crear la reserva, ni cancelar sin emitir reembolso); NFR-005 exige 10.000 usuarios concurrentes y 1.000 reservas/día; NFR-008 exige 99.5% de uptime, lo que requiere réplica para failover; REG-003 exige un audit log inmutable de accesos a PII; la spec comportamental §2.4 describe explícitamente condiciones de carrera en reservas que requieren aislamiento `SERIALIZABLE`.

**Extensión de la fase de arquitectura:** `02-bounded-contexts.md` identifica 7 bounded contexts, cada uno con su propio agregado (`User`, `Hotel`, `RoomAvailability`, `Reservation`) — el ADR original de la fase de spec no especificaba si estos conviven en un esquema único o en esquemas separados. Adicionalmente, NFR-012 (cifrado en reposo AES-256 para PII y datos de pago) y NFR-006 (1.000 reservas/día sin colas, que implica soportar lecturas de alto volumen como el dashboard del propietario, FR-014, sin saturar la instancia primaria) no estaban cubiertos explícitamente en el ADR original.

> 💡 **NOTA · V6** — La granularidad de esquemas debe ser coherente con la granularidad de bounded contexts decidida en `02-bounded-contexts.md`, no una decisión de base de datos aislada del resto de la arquitectura. Un esquema por contexto es la forma de que el límite de dominio sea visible también en el nivel físico, incluso dentro de una única instancia de PostgreSQL (ADR-001: monolito modular).

## Decisión

Se mantiene **PostgreSQL 16 en modo primaria + réplica de lectura (streaming replication)**, con aislamiento `SERIALIZABLE` para las transacciones de `Availability`/`Reservations` y la tabla `audit_log` append-only (REG-003) — todo heredado sin cambios del ADR original de la fase de spec.

Se extiende con:
- **Esquemas lógicos por bounded context** dentro de la misma instancia física: `iam` (tabla `users`), `catalog`/`hotel_management` (tablas `hotels`, `room_types` — comparten esquema porque son Shared Kernel según `02-bounded-contexts.md`), `availability` (tabla `room_availability`), `reservations` (tabla `reservations` + tabla `outbox` de ADR-003), `notifications` (cola persistente de la fase de spec).
- **Cifrado en reposo AES-256** (NFR-012) vía el cifrado nativo de la instancia gestionada.
- **Enrutamiento de lecturas de alto volumen a la réplica**: el dashboard del propietario (FR-014) y el fallback de búsqueda de Catalog (si Redis no responde) leen de la réplica, no de la primaria — extendiendo el comportamiento ya previsto en `06-resilience-spec.yaml` (`postgresql_primary.fallback_behavior.read_only: "use_replica"`).

## Consecuencias

### Positivas (heredadas)
- Transacciones ACID maduras, `SERIALIZABLE` nativo y eficiente.
- Streaming replication cumple NFR-008/NFR-009/NFR-010.
- `CHECK constraints` para invariantes (`availableRooms >= 0`).

### Positivas (nuevas de esta extensión)
- Los esquemas por bounded context hacen visible en `psql`/migraciones qué tablas pertenece a qué módulo, reduciendo el riesgo de que `adapters/persistence/` de un módulo escriba en la tabla de otro sin pasar por su interfaz (refuerza ADR-002).
- Descargar el dashboard y el fallback de búsqueda a la réplica protege la latencia de escritura de `Reservations` (crítica para NFR-002) de la contención de lecturas analíticas.

### Negativas (heredadas)
- Techo de escalado vertical (~50.000 reservas/día con una sola instancia según el ADR original) — muy por encima de NFR-006 (1.000/día), margen suficiente para el horizonte del MVP.
- La réplica añade complejidad operativa (monitorizar lag de replicación).

### Negativas (nuevas de esta extensión)
- Los esquemas Shared Kernel (`catalog`/`hotel_management`) no logran el aislamiento total que tendrían esquemas separados — si en el futuro Catalog se extrae como servicio independiente (ADR-001), este Shared Kernel tendría que romperse primero, publicando un modelo de lectura propio.
- El enrutamiento de lecturas a la réplica introduce el riesgo clásico de "lectura tras escritura" (un Propietario que actualiza `RoomType` y ve el dashboard sin reflejar el cambio si el lag de replicación es momentáneamente alto) — mitigado por el mismo umbral de alerta de lag ya definido en el ADR original (`pg_stat_replication`, alerta si lag > 1 min).

## Alternativas descartadas

### A · MongoDB (heredada de la fase de spec)
**Por qué se descartó:** transacciones multi-documento más lentas y complejas que PostgreSQL para el patrón reserva+pago+disponibilidad; el equipo tiene menos experiencia operando transacciones fuertes en Mongo.

### B · CockroachDB (heredada de la fase de spec)
**Por qué se descartó:** con NFR-006 (1.000 reservas/día), un solo nodo PostgreSQL con réplica es suficiente; el consenso distribuido añade ~20-50ms extra por transacción sin necesidad, y el equipo no tiene experiencia previa.

### C · Esquema único sin separación lógica por bounded context (nueva de esta extensión)
**Por qué se descartó:** dificultaría el mapeo 1:1 entre módulos de código (ADR-002) y tablas de base de datos documentado en `02-bounded-contexts.md` §"Mapeo a módulos del monolito", haciendo más fácil que, con el tiempo, un módulo empiece a leer/escribir tablas que no le pertenecen sin que ningún límite físico lo señale.

## Re-evaluación
Igual que en el ADR original: si el lag de réplica supera 1 minuto de forma sostenida, revisar el dimensionamiento. Adicionalmente (nuevo en esta extensión): si el volumen de reservas se acerca al techo de ~50.000/día, o si Catalog se extrae como servicio independiente (ADR-001), reevaluar si los esquemas Shared Kernel deben convertirse en bases de datos separadas con un modelo de lectura publicado explícitamente.

## Referencias
- Arquitectura: `03-arquitectura.md` (sección 2.4/ADR-004, sección 3)
- Fase de spec: `ADR-001-base-de-datos.md` (decisión original, íntegramente incorporada aquí)
- ADRs relacionados: ADR-001 (granularidad), ADR-005 (disponibilidad), ADR-010 (backup y DR)

---
