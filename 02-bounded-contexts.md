# 02 · Mapa de Bounded Contexts — HotelReserva

> Entregable 2 — Aplicación del Vídeo 6.
> Input: SRS de HotelReserva + `01-inventario-restricciones.md`. Output: descomposición del dominio en bounded contexts, sus entidades, eventos y relaciones (Context Map).
>
> Fuentes procesadas: `01-requirements.md`, `02-acceptance-criteria.md`, `03-specs/spec-funcional.md`, `03-specs/spec-estructural.md`, `03-specs/spec-comportamental.md`, `03-specs/spec-operativa.md`, `04-contracts.ts`, `05-adrs/ADR-001-base-de-datos.md`, `05-adrs/ADR-002-payment-gateway.md`, `05-adrs/ADR-003-estrategia-cache.md`, `06-resilience-spec.yaml`, `07-traceability-matrix.md`, `08-validation-gate.md`. No falta ninguna de las fuentes esperadas por la plantilla.

## Vista general

### Diagrama textual

```
┌─────────────────────────────────────────────────────────────────────────┐
│  IAM  (Open Host Service: emite JWT)                                    │
│  Aggregate root: User                                                   │
└───────────────┬───────────────────────────┬─────────────────────────────┘
                 │ JWT (Conformist,          │ UserRegistered
                 │ validado en API Gateway)  │ (Customer/Supplier)
                 ▼                           ▼
┌────────────────────────┐         ┌──────────────────────┐
│  HotelManagement        │         │   Notifications       │
│  Aggregate root: Hotel   │◄───────┤   Aggregate root:      │
│  (write model)           │  Reserva│   EmailMessage         │
└──────────┬───────────────┘  tionMo│                        │
           │ Shared Kernel     dified└───────────▲────────────┘
           │ (tablas hotels,           events           │ ReservationConfirmed
           │  room_types)                               │ ReservationCancelled
           ▼                                             │ ReservationModified
┌────────────────────┐        Customer/Supplier          │
│      Catalog        │◄──── (invalidación de caché  ┌────┴─────────────────┐
│ Aggregate root: Hotel│      ADR-003, evento         │    Reservations       │
│ (read model)          │      Reservation*)          │ Aggregate root:        │
└────────────────────┘                                 │ Reservation            │
           ▲                                            │ (incluye casos de uso  │
           │ Shared Kernel (tablas hotels/              │  de Soporte FR-015/016)│
           │ room_types/room_availability)               └──────┬──────┬─────────┘
           │                                    Customer/Supplier│      │ ACL (Stripe)
┌──────────┴──────────┐    (interfaz RoomAvailabilityService)   │      │
│    Availability       │◄─────────────────────────────────────┘      ▼
│ Aggregate root:        │                                     ┌──────────────┐
│ RoomAvailability        │◄──── DatesBlockedByOwner (FR-013)  │   Payments    │
└────────────────────────┘       desde HotelManagement          │ Aggregate root:│
                                  (Shared Kernel, tabla          │ Payment (Stripe│
                                  room_availability)             │ PaymentIntent) │
                                                                  └──────────────┘
```

### Diagrama Mermaid

```mermaid
graph TD
    IAM["IAM<br/>(Aggregate: User)"]
    Catalog["Catalog<br/>(Aggregate: Hotel — read model)"]
    Availability["Availability<br/>(Aggregate: RoomAvailability)"]
    Reservations["Reservations<br/>(Aggregate: Reservation)<br/>incluye Soporte FR-015/016"]
    Payments["Payments<br/>(Aggregate: Payment / ACL Stripe)"]
    Notifications["Notifications<br/>(Aggregate: EmailMessage)"]
    HotelManagement["HotelManagement<br/>(Aggregate: Hotel — write model)"]

    IAM -- "JWT (Open Host Service / Conformist)" --> Reservations
    IAM -- "JWT (Open Host Service / Conformist)" --> HotelManagement
    IAM -- "JWT (Open Host Service / Conformist)" --> Catalog
    IAM -- "UserRegistered (Customer/Supplier)" --> Notifications

    HotelManagement -- "Shared Kernel (tablas hotels, room_types)" --> Catalog
    HotelManagement -- "DatesBlockedByOwner — Shared Kernel (tabla room_availability)" --> Availability
    HotelManagement -. "consulta directa (Shared Kernel, tabla reservations) para dashboard FR-014" .-> Reservations

    Reservations -- "check()/blockRoom() — Customer/Supplier vía interfaz RoomAvailabilityService" --> Availability
    Reservations -- "charge()/refund() — Anti-Corruption Layer" --> Payments
    Reservations -- "ReservationConfirmed / ReservationCancelled / ReservationModified — Customer/Supplier" --> Notifications
    Reservations -- "ReservationConfirmed / ReservationCancelled — invalidación de caché (ADR-003)" --> Catalog

    Catalog -- "Shared Kernel (tabla room_availability, JOIN de búsqueda)" --- Availability
```

> 💡 **NOTA · V6** — El diagrama textual y el Mermaid representan la misma información porque ambos son proyecciones del mismo Context Map: el primero prioriza la lectura lineal en un editor de texto plano, el segundo se renderiza visualmente. No son artefactos independientes — si uno cambia, el otro debe cambiar con él.

---

## Respuestas explícitas a las preguntas clave del Paso 2

1. **¿Qué significa "Hotel" en cada contexto?** No es el mismo modelo. En **HotelManagement** es la entidad de escritura, propiedad del Propietario: `id, ownerId, name, address, city, country, stars, description, photos, taxRate, status` (ver `Hotel` en [[03-specs/spec-estructural.md]] §3). En **Catalog** es un modelo de lectura orientado a búsqueda: `hotelId, name, address, city, stars, cheapestRoomPrice, thumbnailUrl, totalRoomsAvailable, roomTypes[]` (ver `SearchResponse` en [[03-specs/spec-funcional.md]] §1). Hoy, según ADR-003, las queries de búsqueda hacen "JOIN entre tablas `hotels`, `room_types` y `room_availability`" directamente — es decir, Catalog **no** mantiene una tabla propia, lee las mismas tablas que escribe HotelManagement. Esto es evidencia de una relación **Shared Kernel** a nivel de esquema, con Redis como caché de lectura por delante (cache-aside, TTL 5 min).
2. **¿Qué significa "Habitación"?** El dominio no modela habitaciones físicas individuales en ningún punto de las fuentes — no hay un `Room.id` en ninguna entidad. Lo que existe es capacidad por tipo de habitación: `RoomType.totalRooms` (configuración estática que edita el Propietario, FR-012) y `RoomAvailability` (bucket por hotel+tipo+fecha, con `totalRooms, bookedRooms, blockedRooms, availableRooms`, ver [[03-specs/spec-estructural.md]] §3). Es el mismo concepto de capacidad, pero Availability le añade la dimensión temporal (por día) que RoomType no tiene.
3. **¿Cómo se referencia un hotel desde Reservations?** Por ID (`hotelId`, `roomTypeId` en la interfaz `Reservation`), nunca por objeto completo. El precio se **snapshotea** en el momento de la reserva (`pricePerNight, subtotal, tax, total` copiados a la propia `Reservation`), evidenciado tanto en el modelo de datos ([[03-specs/spec-estructural.md]] §3) como en el contrato `createReservation` (postcondición 5: `totalPrice = nights × pricePerNight × (1 + taxRate)` calculado y persistido, no recalculado desde `Hotel` en lecturas posteriores). Esto protege a `Reservation` de cambios de precio posteriores en `HotelManagement`.
4. **¿Quién publica el evento de confirmación de reserva y quién reacciona?** `Reservations` publica `ReservationConfirmed` (trigger: pago exitoso, tabla de transiciones `PENDING_PAYMENT → CONFIRMED` en [[03-specs/spec-comportamental.md]] §1.1, acción "Bloquear habitación, enviar email"). Reaccionan: `Availability` (bloquea la habitación, `roomAvailabilityService.blockRoom()` en el contrato), `Notifications` (envía email de confirmación, FR-008) y, para caché, `Catalog` (invalida claves afectadas, ADR-003).
5. **¿Las cancelaciones son síncronas o asíncronas?** El **reembolso en cancelación es síncrono**: el contrato `cancelReservation` en `04-contracts.ts` lista "Reembolso procesado por el monto total" como postcondición directa de la operación, sin estado intermedio equivalente a `PENDING_PAYMENT`. Esto contrasta con la **creación de reserva**, donde un fallo de Stripe sí es explícitamente asíncrono: la reserva se crea en `PENDING_PAYMENT` y "un job async reintenta el pago cada 1 min × 5 veces" ([[03-specs/spec-comportamental.md]] §2.2, también en `06-resilience-spec.yaml` → `stripe.fallback_behavior.payment_failure`). Las fuentes no describen un flujo equivalente de reintento asíncrono para reembolsos fallidos — esto es un gap no resuelto en las specs, señalado más abajo.
6. **¿Soporte es un bounded context aparte?** No. Las fuentes no describen ninguna entidad propia de Soporte (no hay `Ticket`, `Case` ni `SupportRequest` en el modelo de datos de [[03-specs/spec-estructural.md]]). FR-015 (buscar reservas por código/email/hotel) y FR-016 (modificar reserva, recalcular precio, notificar) operan directamente sobre el agregado `Reservation` con el mismo ciclo de vida ya definido en la máquina de estados. Por tanto, Soporte se modela como **casos de uso privilegiados dentro de `Reservations`** (un rol adicional con permisos ampliados sobre el mismo agregado), no como un contexto autónomo.

---

## Decisión argumentada: Availability como contexto propio

**Decisión: Availability es un bounded context independiente de Catalog y de Reservations.**

Evidencia a favor:
- El propio `04-contracts.ts` ya declara `RoomAvailabilityService` como una interfaz/dependencia **distinta** inyectada en `ReservationService` (`roomAvailabilityService: RoomAvailabilityService`), separada de `hotelRepository`. Esto no es una inferencia mía: el código de referencia ya trata la disponibilidad como un módulo propio con su propio contrato (`check`, `blockRoom`, `getAvailability`).
- El modelo de datos dedica una entidad exclusiva, `RoomAvailability`, con el comentario explícito "para evitar race conditions" ([[03-specs/spec-estructural.md]] §3) — un motivo de existencia distinto al de `Hotel`/`RoomType`.
- El perfil de carga es distinto al resto: es lectura intensiva desde Catalog (cada búsqueda consulta disponibilidad) y escritura de alta contención durante reservas concurrentes — la especificación comportamental §2.4 dedica una sección entera a la condición de carrera "dos usuarios reservan la misma habitación", resuelta con aislamiento `SERIALIZABLE` y un `CHECK constraint (available_rooms >= 0)`. Ningún otro contexto tiene esta necesidad de aislamiento transaccional estricto.
- ADR-001 confirma esta decisión de diseño: "Aislamiento SERIALIZABLE para transacciones de reserva (evitar race conditions)" se cita como parte de la decisión de base de datos, tratada como una preocupación de primer orden, no un detalle interno de Reservations.

**Matiz importante:** aunque Availability es un contexto propio, **no tiene tabla ni esquema separados hoy** — comparte físicamente `room_availability` (que a su vez es consultada también por Catalog vía JOIN, ADR-003). Es una separación de responsabilidad de dominio y de contrato (`RoomAvailabilityService`), no todavía de infraestructura. Esto es coherente con la nota del Vídeo 6: un bounded context puede vivir como módulo dentro del monolito hoy y convertirse en servicio independiente mañana sin cambiar su frontera lógica.

---

## Cada contexto en detalle

### 1 · IAM

**Responsabilidad:** registrar usuarios, autenticarlos y emitir el token de identidad/rol que el resto del sistema consume para autorización.

**Entidades / Value Objects principales:**
| Tipo | Nombre | Notas |
|---|---|---|
| Entidad (aggregate root) | User (aggregate root) | `id, email (PII), passwordHash, name (PII), phone (PII), role, emailVerified` ([[03-specs/spec-estructural.md]] §3) |
| Value Object | Role | `"VIAJERO" \| "PROPIETARIO" \| "SOPORTE"` (FR-019) |
| Value Object | JWTToken | Token con expiración de 24h (FR-018, `LoginResponse`) |

**Eventos publicados:**
- `UserRegistered` (FR-017: registro con email y contraseña, cuenta en `PENDIENTE_VERIFICACIÓN`)
- `UserEmailVerified` (FR-017: activación de cuenta tras verificación)

**Eventos a los que reacciona:**
- Ninguno — las fuentes no describen ningún evento externo que IAM consuma.

**Dependencias hacia otros contextos:** IAM es **upstream** de todos los demás — actúa como *Open Host Service* emitiendo JWT validado en el API Gateway (nginx, "Auth middleware (JWT validation)", [[03-specs/spec-estructural.md]] §1). Los demás contextos son *Conformist* del formato de claims del JWT. Además, publica `UserRegistered` de forma asíncrona hacia Notifications (Customer/Supplier) para el email de verificación.

> 💡 **NOTA · V6** — IAM es el candidato más estable y menos discutible del mapa: su frontera (identidad/autorización) rara vez cambia aunque cambien los otros contextos. Es también el mejor candidato a extraerse primero como servicio independiente si el monolito crece, precisamente porque su acoplamiento con el resto es de solo lectura de claims (JWT), no de escritura compartida.

---

### 2 · Catalog

**Responsabilidad:** exponer un modelo de lectura optimizado para que el viajero busque, filtre y ordene hoteles con disponibilidad y precio.

**Entidades / Value Objects principales:**
| Tipo | Nombre | Notas |
|---|---|---|
| Entidad de lectura (aggregate root) | Hotel (aggregate root, read model) | Proyección de búsqueda: `hotelId, name, address, city, stars, cheapestRoomPrice, thumbnailUrl, totalRoomsAvailable` ([[03-specs/spec-funcional.md]] §1) |
| Value Object | RoomTypeSummary | `type, pricePerNight, available` embebido en cada resultado de búsqueda |
| Value Object | SearchFilters | `city, checkIn, checkOut, minPrice, maxPrice, minStars, roomType, sortBy` (FR-001, FR-002, FR-004) |

**Eventos publicados:**
- Ninguno — *confirmado en revisión de cumplimiento (F-03, 2026-07-24)*. Se revisaron explícitamente FR-001 a FR-004 (`01-requirements.md` §3.1), el feature BDD "Búsqueda de hoteles" (`02-acceptance-criteria.md`, incluyendo el escenario "Búsqueda sin resultados disponibles") y `03-arquitectura.md` §2/§5.1, sin encontrar evidencia de que ningún otro bounded context necesite conocer el resultado de una búsqueda. Una búsqueda sin resultados podría tener valor de negocio como señal de demanda no cubierta, pero ningún stakeholder de `01-requirements.md` §2 (Laura Méndez/PO, Carlos Ruiz/Tech Lead) lo reclama explícitamente — extenderlo sería una funcionalidad nueva sin respaldo, no una restricción ya presente.
- **Criterio DDD aplicado:** Catalog es un *read model* (proyección de solo lectura sobre datos que HotelManagement/Availability escriben, ver Shared Kernel más abajo). Los contextos de solo lectura son, por construcción, consumidores de eventos de otros contextos (para invalidar/refrescar su proyección), no origen de eventos de dominio — no tienen un ciclo de vida propio de agregado que transicione de estado y merezca publicarse. Esto no es una ausencia accidental de las fuentes: es coherente con el rol que Catalog cumple en el Context Map (ver Shared Kernel con HotelManagement/Availability).

**Eventos a los que reacciona:**
- Invalidación de caché disparada implícitamente al confirmarse o cancelarse una reserva ("Invalidación: al crear/cancelar reserva, invalidar claves afectadas", ADR-003). No se nombra un evento formal en las fuentes; se documenta aquí como el disparador real descrito, no como un nombre de evento inventado.

**Dependencias hacia otros contextos:** **Shared Kernel** con HotelManagement y Availability (JOIN directo sobre `hotels`, `room_types`, `room_availability`, per ADR-003) — Catalog no es dueño de ninguna tabla propia hoy. Relación técnica: síncrona (query) con caché Redis delante (TTL 5 min, fallthrough a PostgreSQL si Redis falla, `06-resilience-spec.yaml`).

> 💡 **NOTA · V6** — Este es el caso más claro de "frontera de dominio que no coincide (todavía) con frontera de datos". Catalog es conceptualmente un contexto propio (otro consumidor, otro modelo, otro perfil de carga — lectura intensiva), pero comparte físicamente el esquema con HotelManagement. Es una decisión de diseño válida para el MVP (evita duplicar datos y sincronización), aceptando que si el sistema escala a microservicios, este Shared Kernel tendría que convertirse en un modelo de lectura publicado explícitamente (Published Language) por HotelManagement.

---

### 3 · HotelManagement

**Responsabilidad:** permitir al Propietario registrar y administrar sus hoteles, tipos de habitación, bloqueos manuales de fechas y consultar métricas de su negocio.

**Entidades / Value Objects principales:**
| Tipo | Nombre | Notas |
|---|---|---|
| Entidad (aggregate root) | Hotel (aggregate root, write model) | `id, ownerId, name, address, city, country, stars, description, photos, taxRate, status ("PENDING"\|"APPROVED"\|"SUSPENDED")` |
| Entidad hija | RoomType | `id, hotelId, type, pricePerNight, totalRooms, amenities` (FR-012) |
| Value Object | DashboardMetrics | `todayReservations, monthRevenue, occupancyRate, pendingCheckIns[]` (FR-014, `DashboardResponse`) |

**Eventos publicados:**
- `HotelRegistered` (FR-011: alta de hotel, estado inicial "Pendiente de aprobación")
- `HotelApproved` — *el proceso o actor responsable de la aprobación no está especificado en las fuentes* (el escenario BDD solo dice "Será visible tras revisión", sin detallar quién revisa ni con qué criterio); se documenta el evento porque el estado `APPROVED` existe en el modelo, pero el disparador queda como gap abierto.
- `RoomTypeCreated` / `RoomTypeUpdated` (FR-012)
- `DatesBlockedByOwner` (FR-013: bloqueo manual por mantenimiento o uso propio)

**Eventos a los que reacciona:**
- Ninguno formalmente descrito. El dashboard (FR-014) consulta reservas directamente vía el esquema compartido, no reacciona a un evento nombrado en las fuentes — se documenta como dependencia de datos, no de eventos (ver más abajo).

**Dependencias hacia otros contextos:** Shared Kernel con Catalog (mismas tablas `hotels`/`room_types`) y con Availability (`DatesBlockedByOwner` escribe directamente sobre `room_availability.blockedRooms`, sin interfaz explícita descrita en las fuentes). Consulta directa (Shared Kernel) sobre el esquema de `Reservations` para construir el dashboard — no hay API ni evento definido para esto en `03-specs/spec-funcional.md`, es una lectura cross-context implícita.

> 💡 **NOTA · V6** — HotelManagement y Catalog están hoy implementados como una única clase (`HotelService`, ver [[03-specs/spec-estructural.md]] §2.2), pero representan dos bounded contexts con consumidores, cadencias de cambio y modelos distintos (Propietario que escribe con baja frecuencia vs. Viajero que lee con alta frecuencia). Mantenerlos como módulo único hoy es razonable para el MVP; el criterio del vídeo es que la frontera *lógica* debe quedar documentada aunque el código físico aún no la refleje, para que la futura extracción sea una refactorización, no un rediseño.

---

### 4 · Availability

**Responsabilidad:** ser la única fuente de verdad de cuántas habitaciones de un tipo hay disponibles para una fecha concreta, garantizando el invariante de no sobre-reserva bajo concurrencia.

**Entidades / Value Objects principales:**
| Tipo | Nombre | Notas |
|---|---|---|
| Entidad (aggregate root) | RoomAvailability (aggregate root) | Clave: `hotelId + roomTypeId + date`. Campos: `totalRooms, bookedRooms, blockedRooms, availableRooms` ([[03-specs/spec-estructural.md]] §3) |

**Invariante de dominio (contrato):** `availableRooms >= 0` para cualquier fecha/hotel, protegido con `CHECK constraint` en PostgreSQL y aislamiento `SERIALIZABLE` (spec comportamental §2.4, ADR-001).

**Eventos publicados:**
- `RoomBlocked` (trigger: `ReservationConfirmed`, acción "Bloquear habitación" en la tabla de transiciones)
- `RoomReleased` (trigger: `ReservationCancelled`, acción "liberar habitación")
- `RoomUnavailable` (trigger: conflicto de constraint `UNIQUE`/`CHECK` en condición de carrera, spec comportamental §2.4)

**Eventos a los que reacciona:**
- `ReservationConfirmed` (Reservations) → bloquea la habitación
- `ReservationCancelled` (Reservations) → libera la habitación
- `DatesBlockedByOwner` (HotelManagement) → marca habitaciones como no disponibles (FR-013)

**Dependencias hacia otros contextos:** es *Supplier* de Reservations vía la interfaz explícita `RoomAvailabilityService` (`check`, `blockRoom`, `getAvailability` en `04-contracts.ts`) — relación **Customer/Supplier con Open Host Service** (el contrato ya está tipado y es estable). Comparte esquema físico con Catalog (Shared Kernel, ver contexto 2).

> 💡 **NOTA · V6** — Availability es el ejemplo de libro del vídeo sobre por qué la granularidad no debe decidirse solo por "cuántas entidades tiene", sino por el perfil de consistencia y carga: aunque `RoomAvailability` es una tabla pequeña y aparentemente simple, su necesidad de aislamiento `SERIALIZABLE` bajo alta concurrencia la separa operativamente de `Reservation`, que puede vivir con consistencia menos estricta en el resto de sus campos.

---

### 5 · Reservations

**Responsabilidad:** gestionar el ciclo de vida completo de una reserva — creación con pago, cancelación con reembolso, y modificación por parte de Soporte — como núcleo transaccional del dominio.

**Entidades / Value Objects principales:**
| Tipo | Nombre | Notas |
|---|---|---|
| Entidad (aggregate root) | Reservation (aggregate root) | `id, confirmationCode, hotelId, roomTypeId, guestUserId, guestName/Email/Phone (PII), checkIn, checkOut, nights, pricePerNight, subtotal, tax, total, currency, status, paymentId, cancelledAt, refundId` |
| Value Object | GuestInfo | `name (≥2 caracteres), email (RFC 5322), phone (≥9 dígitos)` — precondiciones 1-3 del contrato `createReservation` |
| Value Object | PricingBreakdown | `subtotal, tax, taxRate, total` — invariante: `total = nights × pricePerNight × (1 + taxRate)` (contrato `calculatePrice`) |
| Value Object (enum) | ReservationStatus | `PENDING_PAYMENT \| CONFIRMED \| CANCELLED \| COMPLETED` — máquina de estados en [[03-specs/spec-comportamental.md]] §1.1 |

**Casos de uso de Soporte incluidos en este contexto (ver decisión en la sección anterior):**
- FR-015: buscar reservas por código de confirmación, email del viajero o nombre del hotel.
- FR-016: modificar una reserva existente (fechas, habitación), recalculando precio y notificando.

**Eventos publicados:**
- `ReservationPendingPayment` (fallo o timeout de Stripe en el primer intento, spec comportamental §2.2)
- `ReservationConfirmed` (pago exitoso)
- `ReservationCancelled` (cancelación por el viajero >48h, o pago fallido 3 veces desde `PENDING_PAYMENT`)
- `ReservationCompleted` (transición automática al pasar la fecha de check-out, cron diario)
- `ReservationModified` (FR-016, modificación por Soporte)

**Eventos a los que reacciona:**
- `PaymentSucceeded` / `PaymentFailed` (Payments, vía el job asíncrono de reintento que reintenta el cobro cada 1 min × 5 veces)

**Dependencias hacia otros contextos:**
- → Availability: síncrona, Customer/Supplier vía `RoomAvailabilityService` (`check`/`blockRoom`).
- → Payments: síncrona (cobro inicial) + asíncrona (reintento de pago tras fallo), Anti-Corruption Layer.
- → Notifications: síncrona pero no bloqueante — si el envío falla, se captura la excepción y la reserva sigue `CONFIRMED` (ver `catch (emailError)` en `04-contracts.ts`); la entrega real es asíncrona vía la cola de Notifications.

> 💡 **NOTA · V6** — Reservations es, junto con IAM, el contexto más estable del sistema: concentra el invariante de negocio más crítico (`totalPagado === base + IVA`, no sobre-reserva) y su contrato ya está formalizado en `04-contracts.ts` con precondiciones/postcondiciones/invariantes explícitos — la señal más fuerte posible de que su frontera está bien definida y no debería disolverse en otros contextos, aunque Soporte "viva dentro" de él como caso de uso privilegiado.

---

### 6 · Payments

**Responsabilidad:** ser la Anti-Corruption Layer hacia Stripe — procesar cobros y reembolsos sin que ningún otro contexto toque directamente datos de tarjeta.

**Entidades / Value Objects principales:**
| Tipo | Nombre | Notas |
|---|---|---|
| Entidad (aggregate root) | Payment (aggregate root, ACL sobre Stripe PaymentIntent) | No hay tabla propia en las fuentes — persistencia limitada a `paymentId`/`refundId` embebidos en `Reservation` ([[03-specs/spec-estructural.md]] §3); *no encontrado en las fuentes* un modelo de datos de `Payment` independiente |
| Value Object | PaymentToken | Token generado por Stripe Elements en el cliente (`paymentToken`, nunca datos de tarjeta reales, REG-005/006/007) |

**Eventos publicados:**
- `PaymentSucceeded`
- `PaymentFailed`
- `RefundIssued` (FR-009, contrato `cancelReservation`)

**Eventos a los que reacciona:**
- Ninguno — Payments es invocado síncronamente por Reservations (`charge`, `refund`); las fuentes no describen que reaccione a eventos de otros contextos.

**Dependencias hacia otros contextos:** ninguna saliente — es un contexto terminal (hoja) que solo se comunica hacia el exterior (Stripe) y responde a Reservations. Relación con Stripe: circuit breaker (3 fallos → OPEN 120s), retry exponencial (2s, 4s), timeout 10s (`06-resilience-spec.yaml`).

> 💡 **NOTA · V6** — Es el ejemplo más limpio de Anti-Corruption Layer del mapa: ADR-002 documenta explícitamente que "nuestro servidor NUNCA ve ni toca datos de tarjeta" y que la razón de ser de Stripe como elección es precisamente delegar la complejidad regulatoria (PCI DSS) fuera de la frontera del dominio propio.

---

### 7 · Notifications

**Responsabilidad:** entregar comunicaciones transaccionales (confirmación, cancelación, verificación de cuenta) de forma desacoplada del flujo síncrono que las origina, sin bloquear ni fallar la operación de negocio si el envío falla.

**Entidades / Value Objects principales:**
| Tipo | Nombre | Notas |
|---|---|---|
| Entidad (aggregate root) | EmailMessage / NotificationJob (aggregate root) | Cola persistente (Redis + backup PostgreSQL, spec comportamental §2.3); no se nombra un esquema de tabla explícito en las fuentes para esta entidad — *estructura interna no encontrada en las fuentes*, solo el comportamiento de cola descrito |

**Eventos publicados:**
- `EmailQueued`
- `EmailDeliveryFailed` (tras 12 reintentos × 5 min = 1 hora total, "alerta a soporte para envío manual")

**Eventos a los que reacciona:**
- `ReservationConfirmed` (FR-008: email de confirmación)
- `ReservationCancelled` (BDD "recibo email de confirmación de cancelación")
- `ReservationModified` (FR-016: "notificar al viajero por email")
- `UserRegistered` (FR-017: email de verificación de cuenta)

**Dependencias hacia otros contextos:** ninguna saliente de negocio — es un contexto terminal que consume eventos/llamadas de IAM y Reservations y se comunica hacia el exterior (SendGrid). Relación con SendGrid: sin circuit breaker (se usa cola persistente en su lugar), 12 reintentos con backoff fijo de 5 min (`06-resilience-spec.yaml`).

> 💡 **NOTA · V6** — Notifications es el contexto explícitamente diseñado para degradarse sin arrastrar al resto del sistema: la spec comportamental es clara en que "el email NO es crítico para el negocio... por eso lo tratamos como degradado en lugar de bloqueado". Es la aplicación más directa del principio de jerarquía de degradación del Vídeo 16 a nivel de bounded context: su frontera existe precisamente para poder fallar de forma aislada.

---

## Relaciones entre contextos (Context Map)

| De → A | Tipo de relación | Mecanismo concreto |
|---|---|---|
| IAM → Reservations, HotelManagement, Catalog | Open Host Service / Conformist | JWT validado en el API Gateway (nginx), 24h de expiración (FR-018) |
| IAM → Notifications | Customer/Supplier | Evento `UserRegistered` → envío de email de verificación (FR-017) |
| HotelManagement → Catalog | Shared Kernel | JOIN directo sobre tablas `hotels`, `room_types` (ADR-003); sin evento formal descrito |
| HotelManagement → Availability | Shared Kernel (con evento nombrado) | `DatesBlockedByOwner` escribe sobre `room_availability.blockedRooms` (FR-013) |
| HotelManagement → Reservations | Shared Kernel (consulta, sentido inverso) | Dashboard (FR-014) lee directamente el esquema de `reservations`; sin API ni evento definido en las fuentes |
| Catalog ↔ Availability | Shared Kernel | JOIN de búsqueda sobre `room_availability` (ADR-003) |
| Reservations → Availability | Customer/Supplier vía Open Host Service | Llamada síncrona in-process, interfaz `RoomAvailabilityService` (`check`, `blockRoom`) |
| Reservations → Payments | Anti-Corruption Layer | Llamada síncrona (`charge`) + reintento asíncrono (job cada 1 min × 5, `06-resilience-spec.yaml`); `refund` síncrono en cancelación |
| Reservations → Notifications | Customer/Supplier | Llamada no bloqueante (try/catch) + cola persistente interna de Notifications para reintentos |
| Reservations → Catalog | Customer/Supplier (evento de invalidación) | Invalidación de claves Redis "al crear/cancelar reserva" (ADR-003) |

---

## Mapeo a módulos del monolito

| Bounded Context | Módulo | Esquema BD |
|---|---|---|
| IAM | `auth-service` (existe como clase `AuthService` en [[03-specs/spec-estructural.md]] §2.3) | Esquema propuesto `iam` — tabla `users`. *Nota: ADR-001 no especifica separación de esquemas; esta agrupación es una propuesta de este documento, no un hecho de la spec.* |
| Catalog | `hotel-service` — ruta de lectura (`search()`), reutiliza `HotelService`/`HotelRepository` existentes | Esquema propuesto `catalog` — hoy comparte físicamente `hotels`, `room_types` con HotelManagement (Shared Kernel, ver arriba) |
| HotelManagement | `hotel-service` — ruta de escritura (CRUD hotel/rooms, dashboard), misma clase `HotelService` que Catalog | Mismo esquema físico que Catalog (`hotels`, `room_types`); lee además `reservations` para el dashboard |
| Availability | Módulo `room-availability` — ya diferenciado como interfaz propia `RoomAvailabilityService` en `04-contracts.ts` | Esquema propuesto `availability` — tabla `room_availability` |
| Reservations | `reservation-service` (clase `ReservationService`, [[03-specs/spec-estructural.md]] §2.1) — incluye casos de uso de Soporte (FR-015/016) | Esquema propuesto `reservations` — tabla `reservations` |
| Payments | Adaptador `PaymentGateway` (ACL) dentro de `reservation-service`, sin módulo propio en las fuentes | Sin tabla propia — `paymentId`/`refundId` embebidos en `reservations`. *No encontrado en las fuentes un esquema `payments` explícito.* |
| Notifications | Adaptador `EmailService` (SendGrid) + cola persistente, consumido desde `reservation-service` y `auth-service` | Esquema propuesto `notifications` — tabla de cola no nombrada en las fuentes |

---

## Advertencias heredadas de las fuentes

- El **Gate de Validación** (`08-validation-gate.md`) resultó en **✅ GO** sin gaps abiertos documentados, por lo que la incompletitud de este mapa (p. ej. el flujo de aprobación de hoteles en HotelManagement, o el esquema de datos de Payments/Notifications) no proviene de una spec marcada como incompleta, sino de detalles que simplemente no fueron especificados a ese nivel de profundidad en la fase de requisitos — se documentan aquí como gaps para resolver en la fase de arquitectura, no como fallos del proceso SDD previo.
- Dos gaps concretos quedan explícitamente sin resolver por falta de evidencia en las fuentes: (1) quién/qué aprueba un hotel registrado (`HotelApproved`) y (2) si existe un mecanismo de reintento asíncrono para reembolsos fallidos, análogo al que sí existe para cobros fallidos.

---

## Verificación de criterios de éxito (Paso 4 de la skill)

- [x] **Entre 5 y 8 bounded contexts:** 7 contextos (IAM, Catalog, HotelManagement, Availability, Reservations, Payments, Notifications). Dentro de rango.
- [x] Cada contexto tiene su **aggregate root** identificado y marcado explícitamente.
- [x] Cada contexto tiene sus **eventos publicados y consumidos** documentados (o "no encontrado en las fuentes" cuando aplica, p. ej. Catalog no publica eventos de negocio).
- [x] **Context Map** explícito con tipo de relación DDD por arista (Open Host Service, Conformist, Shared Kernel, Customer/Supplier, Anti-Corruption Layer) y mecanismo técnico concreto.
- [x] Decisión justificada sobre **Availability**: contexto propio, con evidencia directa de `04-contracts.ts` (interfaz ya diferenciada), el modelo de datos y ADR-001 (SERIALIZABLE).
- [x] **Mapeo a módulos** del monolito presente y coherente con `05-adrs/ADR-001-base-de-datos.md` (se señala explícitamente dónde este documento propone algo que el ADR no especifica).
- [x] Las **seis preguntas clave** del Paso 2 están respondidas en una sección propia.
- [x] No se ha inventado ninguna entidad, evento o relación sin respaldo — donde la evidencia era insuficiente (proceso de aprobación de hoteles, esquema de `Payment`/`Notifications`, reintento de reembolsos) se marcó explícitamente como "no encontrado en las fuentes" en vez de rellenarse con contenido plausible.
