# ADR-002 · Patrón interno: hexagonal (Ports & Adapters) por módulo

## Estado
Aceptada · 2026-07-24

## Contexto

Las cinco condiciones para justificar hexagonal se verifican con evidencia concreta, no con preferencia genérica:

1. **Lógica de negocio significativa:** FR-007 (crear reserva con pago atómico, 10 precondiciones/7 postcondiciones/5 invariantes en el contrato `createReservation`), FR-009 (cancelación con ventana de 48h y reembolso), FR-016 (modificación con recálculo de precio) y la máquina de estados de `Reservation` (4 estados, transiciones válidas/inválidas explícitas) son reglas de negocio no triviales, no CRUD simple.
2. **Múltiples canales de entrada:** Web App, Admin Panel y Support Console (`03-specs/spec-estructural.md` §1) más un canal adicional no HTTP-request/response: webhooks entrantes de Stripe ("webhooks para actualizar estado de pagos asíncronos", ADR de payment gateway de la fase de spec, integrado como ADR-006 de este conjunto).
3. **Sistema de larga vida:** el stakeholder Tech Lead (Carlos Ruiz) tiene como interés explícito "arquitectura escalable, deuda técnica controlada" (`01-requirements.md` §2) — evidencia de que el horizonte esperado excede el MVP de 3 meses, aunque las fuentes no cuantifiquen años.
4. **Cambio de proveedor plausible:** el ADR de payment gateway de la fase de spec evaluó explícitamente Adyen y PayPal como alternativas antes de elegir Stripe, y declara textualmente: "si expandimos a mercados con métodos de pago específicos (iDEAL, Bizum), reconsideraremos" — evidencia directa de que el punto de integración debe estar aislado detrás de un puerto.
5. **Testabilidad alta exigida:** OPS-001 exige que el pipeline de CI ejecute tests unitarios y de integración en ≤10 minutos; la spec operativa de fase de spec añade "cobertura > 80%" como detalle de implementación de ese mismo requisito — solo alcanzable de forma sostenible si la lógica de dominio puede testearse sin levantar Express, PostgreSQL o Stripe reales.

Las cinco condiciones se cumplen con evidencia citable — no hay ninguna que quede en duda.

> 💡 **NOTA · V4/V5** — El patrón hexagonal no se elige porque "es una buena práctica": se elige porque el dominio (`domain/`) no debe conocer si el pago lo procesa Stripe o Adyen, ni si la búsqueda de hoteles se sirve desde Redis o directamente de PostgreSQL. Los *ports* (interfaces como `PaymentGateway`, `RoomAvailabilityService` ya definidas en `04-contracts.ts` de la fase de spec) son el contrato; los *adapters* son la implementación intercambiable.

## Decisión

Cada uno de los 7 módulos de `src/contexts/` implementa el patrón hexagonal con tres capas:

- `domain/` — entidades (`Reservation`, `RoomAvailability`, `Hotel`, `User`), value objects (`GuestInfo`, `PricingBreakdown`), invariantes (`InvariantError`, `PreconditionError`, `PostconditionError` de `04-contracts.ts`) y funciones puras (`calculatePrice`). Cero imports de Express, `pg`, `ioredis`, `stripe` o `@sendgrid/mail`.
- `application/` — casos de uso (`CreateReservation`, `CancelReservation`, `CheckAvailability`, `SearchHotels`) que orquestan el dominio a través de puertos (interfaces TypeScript), sin conocer el framework HTTP ni el motor de persistencia concreto.
- `adapters/` — implementaciones concretas de los puertos: `adapters/http/` (controllers Express), `adapters/persistence/` (repositorios PostgreSQL con queries parametrizadas), `adapters/stripe/`, `adapters/sendgrid/`, `adapters/cache/` (Redis).

La regla de dependencia es unidireccional hacia adentro: `adapters/` depende de `application/`, que depende de `domain/`; nunca al revés.

## Consecuencias

### Positivas
- Los tests de `domain/` y `application/` corren sin infraestructura real (sin Docker, sin red), lo que hace viable el límite de 10 minutos de OPS-001 con cobertura alta.
- Cambiar Stripe por Adyen (si se materializa la reconsideración ya prevista en el ADR de payment gateway) exige reescribir solo `adapters/stripe/` → `adapters/adyen/`, sin tocar `domain/` ni `application/` de Reservations.
- NFR-013 (0 inyección SQL) se cumple estructuralmente: el SQL solo existe en `adapters/persistence/`.

### Negativas (trade-offs aceptados)
- Más ficheros e indirección (interfaces + implementaciones) que un CRUD directo — coste de productividad inicial para un equipo de 5-8 developers que debe aprender la disciplina de puertos/adaptadores en las primeras semanas del MVP de 3 meses.
- Riesgo de que, bajo presión de tiempo, algún desarrollador "atajo" el patrón e importe `pg` directamente en `application/` — requiere disciplina de code review, no solo la estructura de carpetas.

## Alternativas descartadas

### A · Arquitectura en capas tradicional (MVC simple, sin puertos)
**Por qué se descartó:**
- Acopla directamente los controllers Express y los modelos de acceso a datos a la lógica de negocio, lo que haría el cambio de proveedor de pago (condición 4) una reescritura transversal en vez de un cambio local en un adaptador.
- No aísla el dominio de `pg`/`stripe`, dificultando la cobertura de tests exigida por OPS-001 sin infraestructura real.

### B · Transaction Script (funciones de servicio sin entidades ricas)
**Por qué se descartó:**
- Los invariantes de dominio (`availableRooms >= 0`, máquina de estados de `Reservation` con transiciones válidas/inválidas explícitas en `03-specs/spec-comportamental.md` §1.1) son demasiado complejos para vivir dispersos en scripts de procedimiento sin un lugar único donde protegerlos.

### C · Clean Architecture con capas adicionales (use-case interactors + presenters separados)
**Por qué se descartó:**
- Añade una capa de indirección adicional (interactors, presenters, DTOs de salida separados de las entidades) sin que ninguna restricción del inventario la exija — sobreingeniería para un equipo de 5-8 developers en un MVP de 3 meses (A-001). Las tres capas (`domain/`, `application/`, `adapters/`) ya cumplen las cinco condiciones sin necesidad de una cuarta.

## Re-evaluación
Revisar si, transcurridos 6 meses desde el lanzamiento, un cambio real de proveedor externo (pago, email o geolocalización si se añadiera) no puede aislarse en un único adaptador sin tocar `domain/` — sería la señal de que el patrón no se está aplicando con disciplina y necesita refuerzo (o de que algún puerto está mal diseñado).

## Referencias
- Arquitectura: `03-arquitectura.md` (sección 2.2, sección 6)
- ADRs relacionados: ADR-001 (granularidad), ADR-006 (pasarela de pago), ADR-009 (seguridad y observabilidad)

---
