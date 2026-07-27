# 03 · Documento de Arquitectura — HotelReserva

> Entregable 3 — Síntesis: la arquitectura concreta derivada de los inputs anteriores.
> Inputs: `01-inventario-restricciones.md` (38 restricciones), `02-bounded-contexts.md` (7 bounded contexts).
> ADRs de la fase de spec disponibles y verificados: `05-adrs/ADR-001-base-de-datos.md`, `05-adrs/ADR-002-payment-gateway.md`, `05-adrs/ADR-003-estrategia-cache.md` (ruta: `Ejemplo completo Hotel Reserva/05-adrs/`).
> Output: vista de la arquitectura completa, justificada decisión a decisión.

## 1 · Resumen ejecutivo

| Aspecto | Decisión | ADR |
|---|---|---|
| Granularidad | Monolito modular — 1 módulo por bounded context, un único desplegable | ADR-001 |
| Patrón interno | Hexagonal (Ports & Adapters) dentro de cada módulo | ADR-002 |
| Comunicación | Síncrona para flujos críticos (disponibilidad, pago, reembolso); asíncrona vía bus de eventos in-process + patrón outbox para notificación e invalidación de caché | ADR-003 |
| Persistencia | PostgreSQL 16 (extiende ADR-001 de fase de spec): primaria + réplica de lectura activa-pasiva, esquemas lógicos por bounded context, cifrado en reposo | ADR-004 |
| Modelo de disponibilidad de habitaciones | Tabla `room_availability` como materialización pre-calculada por día + caché Redis de solo lectura (extiende ADR-003 de fase de spec) | ADR-005 |
| Pasarela de pago | Stripe con tokenización client-side, formalizado como Anti-Corruption Layer con puerto `PaymentGateway` y webhooks tratados como eventos no confiables (extiende ADR-002 de fase de spec) | ADR-006 |
| Cumplimiento GDPR (datos personales) | Jobs de exportación/borrado y gestión de consentimiento — **gap abierto en las fuentes, cerrado con una decisión propia** en el entregable de ADRs | ADR-007 |
| Frontend SPA | Sin CDN dedicado en el MVP; SPA React servida como assets estáticos en S3 | ADR-008 |
| Seguridad y observabilidad operativa | TLS 1.3 + rate limiting en API Gateway, RBAC transversal, métricas Prometheus/Datadog + alerting, runbooks | ADR-009 |
| Backup y Disaster Recovery | Backups horarios/diarios con retención 30 días, RTO<30min/RPO<5min, simulacro trimestral | ADR-010 |
| CI/CD y despliegue | Pipeline con gate manual + rollback automático, blue-green en Kubernetes | ADR-011 |

*Nota de consistencia: la numeración de ADR-006 a ADR-011 fue finalizada durante la redacción del entregable de ADRs completos (`adrs-arquitectura/`); esta tabla se actualizó retroactivamente para mantener una única numeración coherente en todo el conjunto, en vez de dejar dos numeraciones divergentes entre este documento y los ADRs finales.*

**Verificación de compatibilidad con la fase de spec (Paso 4 de la skill):** se confirmó explícitamente que ninguna decisión de este documento contradice los 3 ADRs de la fase de spec:
- **ADR-001-base-de-datos.md** (PostgreSQL 16, réplica de lectura, SERIALIZABLE, audit_log append-only) → **extendido, no sustituido**, en la sección 2.4/ADR-004 de este documento (se añaden esquemas lógicos por bounded context y cifrado en reposo, ninguno contradice la decisión original).
- **ADR-002-payment-gateway.md** (Stripe con tokenización client-side, Stripe Elements) → **respetado sin reabrir la elección de proveedor**; la arquitectura lo integra exclusivamente vía un Anti-Corruption Layer (contexto Payments, ver sección 2.3/ADR-003), consistente con el patrón ya decidido.
- **ADR-003-estrategia-cache.md** (Redis, TTL 5 min, fallthrough a PostgreSQL) → **reusado directamente** como base del modelo de disponibilidad (sección 2.5/ADR-005), sin introducir una estrategia de caché alternativa.

No se detectó ninguna contradicción. Ninguna verificación quedó sin comprobar: los 3 ADRs estaban disponibles.

---

## 2 · Diagrama de componentes (vista lógica)

![Hexagonal architecture derived for HotelReserva](./hexagonal-hotelreserva.jpg)

```
                                    ┌───────────────────────────┐
                                    │   CLIENTES                │
                                    │  Web App (React) ·         │
                                    │  Admin Panel · Support     │
                                    │  Console                   │
                                    └─────────────┬───────────────┘
                                                  │ HTTPS
                                                  ▼
                          ┌───────────────────────────────────────┐
                          │   API GATEWAY (nginx)                  │
                          │   TLS 1.3 (NFR-011) · Rate limiting     │
                          │   (NFR-014) · Validación JWT (IAM)      │
                          └─────────────────────┬───────────────────┘
                                                │
        ┌───────────────────────────────────────┼───────────────────────────────────────┐
        │                MONOLITO MODULAR (Node.js/TypeScript, hexagonal por módulo)      │
        │                                                                                  │
        │  ┌─────────┐ ┌──────────┐ ┌──────────────────┐ ┌──────────────┐ ┌────────────┐  │
        │  │   IAM   │ │ Catalog  │ │  HotelManagement  │ │ Availability │ │Reservations│  │
        │  │(User)   │ │(Hotel    │ │ (Hotel write model,│ │(RoomAvail-  │ │(Reservation,│  │
        │  │         │ │ read     │ │  RoomType)          │ │ ability,     │ │incluye      │  │
        │  │         │ │ model)   │ │                     │ │ SERIALIZABLE)│ │Soporte)     │  │
        │  └────┬────┘ └────┬─────┘ └──────────┬──────────┘ └──────┬───────┘ └──────┬──────┘  │
        │       │           │                  │                   │                 │        │
        │       └───────────┴──────────────────┴─────────┬─────────┴─────────────────┘        │
        │                                                 ▼                                    │
        │                          ┌──────────────────────────────────────┐                    │
        │                          │  BUS DE EVENTOS IN-PROCESS + OUTBOX   │                    │
        │                          │  (ReservationConfirmed/Cancelled/     │                    │
        │                          │   Modified, PaymentSucceeded/Failed)  │                    │
        │                          └──────┬───────────────────────┬────────┘                    │
        │                                 │                       │                             │
        │                         ┌───────▼──────┐        ┌───────▼─────────┐                   │
        │                         │  Payments    │        │  Notifications   │                   │
        │                         │  (ACL Stripe)│        │  (cola persistente│                   │
        │                         └───────┬──────┘        │   Redis+Postgres) │                   │
        │                                 │               └────────┬──────────┘                   │
        └─────────────────────────────────┼────────────────────────┼──────────────────────────────┘
                                          │                        │
                    ┌──────────┐   ┌──────▼───────┐        ┌───────▼──────┐   ┌───────────┐
                    │  Redis    │   │   Stripe     │        │  SendGrid    │   │    S3     │
                    │(caché de  │   │ (webhooks +  │        │  (email)     │   │(fotos de  │
                    │búsqueda,  │   │  API síncrona)│        │              │   │ hoteles)  │
                    │TTL 5min;  │   └──────────────┘        └──────────────┘   └───────────┘
                    │cola email)│
                    └─────┬─────┘
                          │ fallthrough si Redis falla (timeout 500ms)
                          ▼
                 ┌─────────────────────────────┐
                 │   PostgreSQL 16              │
                 │   Primaria + réplica de       │
                 │   lectura (streaming repl.)   │
                 │   SERIALIZABLE en Reservations│
                 │   audit_log append-only       │
                 └─────────────────────────────┘

   Observabilidad transversal: Datadog (métricas Prometheus, OPS-004) · Alerting (OPS-005/006)
   CI/CD: GitHub Actions (OPS-001/002/003) · Kubernetes (despliegue, ver sección 3)
```

**Justificación de cada componente (ningún componente huérfano):**
- **API Gateway (nginx):** justificado por NFR-011 (TLS 1.3), NFR-014 (rate limiting) y por el rol de *Open Host Service* de IAM documentado en `02-bounded-contexts.md` (validación JWT centralizada).
- **7 módulos = 7 bounded contexts:** uno a uno con `02-bounded-contexts.md` (IAM, Catalog, HotelManagement, Availability, Reservations, Payments, Notifications).
- **Bus de eventos in-process + outbox:** justificado por el Context Map (relaciones `Customer/Supplier` basadas en eventos: `ReservationConfirmed`→Availability/Notifications/Catalog) y por la postcondición 6 del contrato `createReservation` ("Email de confirmación encolado... sí que se encola"), que exige garantía de entrega del efecto secundario sin acoplar la transacción de reserva a la disponibilidad de SendGrid.
- **Redis:** justificado por ADR-003 de la fase de spec (caché de búsqueda, TTL 5 min) y por la cola persistente de Notifications (spec comportamental §2.3).
- **PostgreSQL primaria + réplica:** justificado por ADR-001 de la fase de spec (NFR-008, NFR-009, NFR-010) y por REG-003 (audit log).
- **Stripe / SendGrid / S3:** justificados directamente por ADR-002 de la fase de spec (Stripe, integrado como ADR-006 en el conjunto final de ADRs), FR-008 (email) y la tabla de infraestructura de `03-specs/spec-estructural.md` (S3 para fotos de hoteles).
- **Datadog / GitHub Actions / Kubernetes:** justificados por OPS-001..006 y la tabla de infraestructura de la fase de spec (ADR-009 y ADR-011 del conjunto final de ADRs).

*No se incluye CDN para el frontend*: a diferencia de otros sistemas, ninguna fuente de HotelReserva menciona CloudFront ni un CDN de assets — la tabla de infraestructura de `03-specs/spec-estructural.md` solo evidencia S3 para fotos. Incluirlo sería un componente huérfano sin restricción que lo respalde.

---

## 3 · Vista de despliegue

**Región y zonas de disponibilidad:** despliegue en una única región (single-region), con la base de datos primaria y su réplica de lectura en zonas de disponibilidad (AZ) distintas dentro de esa región. Esto extiende, sin contradecir, ADR-001 de la fase de spec, que no especifica AZ explícitamente pero exige "réplica de lectura en streaming replication para failover".

**Justificación de no usar multi-región activo-activo:** la propia especificación comportamental de la fase de spec ya lo razona explícitamente (citado literalmente en `03-specs/spec-comportamental.md` §4): *"Con 99.5% tenemos ~3.6h de downtime permitido al mes. Eso significa que podemos usar un solo datacenter con réplica. Si necesitáramos 99.99%... necesitaríamos multi-región activo-activo, que es mucho más complejo y caro."* Esta arquitectura respeta esa restricción (NFR-008) sin reabrir la decisión.

**Cómo se cumple la escalabilidad (NFR-005, NFR-007):**
- La aplicación se despliega como un único `Deployment` de Kubernetes (el monolito modular), sin estado en memoria de sesión (JWT stateless, IAM), lo que permite **autoescalado horizontal (HPA)** basado en CPU/latencia sin coordinación entre réplicas.
- **Blue-green deploy con zero downtime** (OPS-003): dos entornos completos (`blue`/`green`), el tráfico conmuta tras el health check; si falla en los primeros 5 minutos, rollback automático (OPS-002).

**Cómo se cumple la disponibilidad (NFR-008, NFR-009, NFR-010):**
- Réplica de lectura de PostgreSQL en modo activo-pasivo (failover, no active-active) — cumple NFR-009 (RTO < 30 min) y NFR-010 (RPO < 5 min, dado por la frecuencia de WAL streaming).
- Las lecturas de alto volumen (dashboard del propietario, fallback de búsqueda si Redis falla) se enrutan a la réplica, tal como ya prevé `06-resilience-spec.yaml` (`postgresql_primary.fallback_behavior.read_only: "use_replica"`).

**Ventana de mantenimiento:** despliegues productivos únicamente en horario 09:00-18:00 CET entre semana — *nota: esta restricción concreta de ventana horaria proviene del ejemplo de OMS y no está presente en las fuentes de HotelReserva; se omite aquí para no introducir una restricción no evidenciada. La única restricción de mantenimiento programado en las fuentes de HotelReserva es NFR-008 (ventanas de mantenimiento planificado, anunciadas 48h antes, excluidas del cálculo de uptime), sin franja horaria explícita.*

---

## 4 · Estructura de código (proyecto)

```
hotelreserva/
├── src/
│   ├── contexts/
│   │   ├── iam/
│   │   │   ├── domain/            # User, Role (entidades e invariantes puros)
│   │   │   ├── application/       # casos de uso: RegisterUser, Login, VerifyEmail
│   │   │   └── adapters/
│   │   │       ├── http/          # controllers Express: /api/auth/*
│   │   │       └── persistence/   # UserRepository (PostgreSQL, esquema `iam`)
│   │   │
│   │   ├── catalog/
│   │   │   ├── domain/            # Hotel (read model), SearchFilters
│   │   │   ├── application/       # SearchHotels
│   │   │   └── adapters/
│   │   │       ├── http/          # GET /api/hotels/search
│   │   │       ├── cache/         # RedisSearchCache (TTL 5min, ADR-003 fase spec)
│   │   │       └── persistence/   # lee esquema compartido con hotel-management
│   │   │
│   │   ├── hotel-management/
│   │   │   ├── domain/            # Hotel (write model), RoomType, DashboardMetrics
│   │   │   ├── application/       # RegisterHotel, ManageRoomTypes, BlockDates, GetDashboard
│   │   │   └── adapters/
│   │   │       ├── http/          # POST /api/hotels, PUT /api/hotels/{id}/rooms, GET /dashboard
│   │   │       └── persistence/   # HotelRepository (esquema `catalog`, Shared Kernel con catalog/)
│   │   │
│   │   ├── availability/
│   │   │   ├── domain/            # RoomAvailability (aggregate root), invariante availableRooms>=0
│   │   │   ├── application/       # CheckAvailability, BlockRoom, ReleaseRoom
│   │   │   └── adapters/
│   │   │       └── persistence/   # RoomAvailabilityRepository (esquema `availability`, SERIALIZABLE)
│   │   │
│   │   ├── reservations/          # incluye casos de uso de Soporte (FR-015/016)
│   │   │   ├── domain/            # Reservation (aggregate root), GuestInfo, PricingBreakdown, máquina de estados
│   │   │   ├── application/       # CreateReservation, CancelReservation, SearchReservations, ModifyReservation
│   │   │   └── adapters/
│   │   │       ├── http/          # POST/DELETE/GET /api/reservations
│   │   │       ├── persistence/   # ReservationRepository (esquema `reservations`) + tabla outbox
│   │   │       └── events/        # publicador hacia el bus in-process
│   │   │
│   │   ├── payments/               # Anti-Corruption Layer — sin domain/ propio más allá del puerto
│   │   │   ├── application/       # ChargePayment, RefundPayment (puertos)
│   │   │   └── adapters/
│   │   │       └── stripe/        # StripePaymentGateway (implementa PaymentGateway), webhook handler
│   │   │
│   │   └── notifications/
│   │       ├── domain/            # EmailMessage / NotificationJob
│   │       ├── application/       # SendConfirmationEmail, SendCancellationEmail, SendVerificationEmail
│   │       └── adapters/
│   │           ├── sendgrid/      # SendGridEmailService
│   │           └── queue/         # cola persistente Redis + backup PostgreSQL
│   │
│   ├── platform/
│   │   ├── event-bus/             # bus in-process + relé del patrón outbox
│   │   ├── auth-middleware/       # validación JWT compartida (Conformist de IAM)
│   │   └── observability/         # instrumentación Prometheus, logging estructurado
│   │
│   └── shared-kernel/
│       └── hotel-catalog-schema/  # tipos compartidos entre catalog/ y hotel-management/ (mismo esquema físico)
│
├── infra/
│   ├── k8s/                       # manifiestos de Deployment, HPA, blue-green
│   └── nginx/                     # configuración de API Gateway (TLS, rate limiting)
│
└── docs/
    └── runbooks/                  # OPS-010/011 — runbook-db-unreachable.md, runbook-payment-failure.md, ...
```

Cada módulo bajo `contexts/` corresponde exactamente a un bounded context de `02-bounded-contexts.md`, y cada uno refleja el patrón hexagonal decidido en la sección 2.2/ADR-002 (`domain/` sin dependencias hacia afuera, `application/` orquesta casos de uso, `adapters/` implementa los puertos hacia HTTP, persistencia y proveedores externos).

---

## 5 · Vista de comunicación entre módulos

### 5.1 Buscar disponibilidad (síncrono)
`Cliente → API Gateway → Catalog.SearchHotels` — lee primero de Redis (cache-aside, TTL 5 min); si falla o expira, consulta directamente PostgreSQL (JOIN sobre `hotels`, `room_types`, `room_availability`, Shared Kernel con HotelManagement/Availability, ver ADR-003 fase de spec). Si Redis no responde en 500ms, fallthrough transparente a PostgreSQL (`06-resilience-spec.yaml`).

### 5.2 Crear reserva con bloqueo atómico y pago (síncrono, con efecto asíncrono diferido)
1. `Cliente → Reservations.CreateReservation` — valida precondiciones (email, teléfono, fechas, ≤30 noches).
2. `Reservations → Availability.check()` (**síncrono**, interfaz `RoomAvailabilityService`, Customer/Supplier).
3. `Reservations → Payments.charge()` (**síncrono**, Anti-Corruption Layer hacia Stripe, timeout 10s, circuit breaker heredado de `06-resilience-spec.yaml`).
   - Si el pago falla/timeout: la reserva se persiste en `PENDING_PAYMENT` y la petición HTTP retorna de inmediato (no bloquea al usuario). Continúa en 5.3.
   - Si el pago tiene éxito: continúa en el paso 4 dentro de la misma transacción.
4. **Una única transacción de base de datos** persiste: `Reservation` en estado `CONFIRMED` + llamada a `Availability.blockRoom()` (síncrono, misma operación lógica) + un registro en la tabla `outbox` con el evento `ReservationConfirmed` (**patrón outbox**: garantiza que el evento se publica si y solo si la transacción de reserva se confirma, sin doble escritura no atómica).
5. Un *dispatcher* de outbox (proceso en background dentro del mismo monolito) relee la tabla `outbox` y publica `ReservationConfirmed` al bus de eventos in-process (**asíncrono** a partir de aquí).
6. `Notifications` consume `ReservationConfirmed` → encola el email de confirmación (FR-008, no bloqueante).
7. `Catalog` consume `ReservationConfirmed` → invalida las claves Redis afectadas (ADR-003 fase de spec: "al crear/cancelar reserva, invalidar claves afectadas").

### 5.3 Reconciliación asíncrona de pago fallido (asíncrono, extremo a extremo)
Un job asíncrono en `Payments` reintenta el cobro cada 1 minuto × 5 veces (`03-specs/spec-comportamental.md` §2.2). Al obtener resultado, `Payments` publica `PaymentSucceeded` o `PaymentFailed` al bus de eventos. `Reservations` consume el evento y transiciona `PENDING_PAYMENT → CONFIRMED` (repitiendo el flujo de outbox del punto 5.2.4) o `PENDING_PAYMENT → CANCELLED` (con notificación de fallo definitivo al usuario).

### 5.4 Cancelación con reembolso (síncrono, con fallback asíncrono de reintento)
1. `Cliente/Soporte → Reservations.CancelReservation` — valida precondición de ventana ≥48h.
2. `Reservations → Payments.refund()` (**síncrono** — a diferencia del cobro inicial, el contrato `cancelReservation` original no definía un estado intermedio equivalente a `PENDING_PAYMENT`, ver respuesta a la pregunta 5 de `02-bounded-contexts.md`).
3. Misma transacción: `Reservation → CANCELLED` (inmediato, terminal) + `refundStatus → PENDING` + `Availability.release()` (síncrono) + registro `outbox` con `ReservationCancelled`.
4. Asíncrono: `Notifications` envía email de cancelación; `Catalog` invalida caché.
5. **Si el paso 2 falla** (mecanismo resuelto en la revisión de cumplimiento F-05, ver `ADR-006-pasarela-de-pago-stripe.md`): `Payments` reintenta el reembolso 3 veces con backoff exponencial (2s, 4s, 8s). Si los 3 reintentos fallan, se publica `RefundRetryExhausted` vía outbox → `Notifications` alerta a Soporte (no al viajero) y `refundStatus → FAILED`. Si no se resuelve en 48h desde la solicitud, se dispara una alerta crítica análoga a `PaymentFailureSpike` con runbook dedicado (`runbook-refund-failure.md`).

**Nota de procedencia:** los umbrales concretos del paso 5 (3 reintentos, ventana de 48h) son una decisión propuesta durante la revisión de cumplimiento del 2026-07-24, no una cita literal de las fuentes originales de HotelReserva — están pendientes de validación formal con Legal/Compliance y Tech Lead (ver `ADR-006-pasarela-de-pago-stripe.md`, sección "Decisión").

### 5.5 Modificación de reserva por Soporte (síncrono + notificación asíncrona)
`Soporte → Reservations.ModifyReservation` (FR-016) — recalcula precio (misma función pura `calculatePrice` del contrato de fase de spec), ajusta `Availability` si cambian fechas/tipo de habitación (síncrono), y publica `ReservationModified` vía outbox → `Notifications` envía el email correspondiente (asíncrono).

### 5.6 Webhook entrante de Stripe (evento externo, no confianza ciega)
`Stripe → Payments` (webhook HTTP entrante) — se trata explícitamente como un **evento externo no confiable**, no como una llamada síncrona de confianza ciega: `Payments` valida la firma del webhook antes de traducirlo a un evento interno (`PaymentSucceeded`/`PaymentFailed`) publicado en el bus in-process. *Nota: la verificación de firma de webhook es práctica estándar de Stripe; las fuentes solo mencionan la existencia de "webhooks para actualizar estado de pagos asíncronos" (ADR-002 de la fase de spec) sin detallar el mecanismo de validación — se señala como práctica recomendada, no como un requisito literal de las fuentes.*

---

## 6 · Vista de capas (cada módulo)

```
┌──────────────────────────────────────────────────────────────┐
│  FRAMEWORKS / DRIVERS                                          │
│  Express (HTTP), pg driver, ioredis, Stripe SDK, SendGrid SDK  │
└───────────────────────────┬──────────────────────────────────┘
                            ▼
┌──────────────────────────────────────────────────────────────┐
│  ADAPTERS (adapters/)                                           │
│  - HTTP controllers (traducen request/response ↔ casos de uso) │
│  - Repositorios PostgreSQL (implementan puertos de repositorio)│
│  - Adaptador Redis (caché), adaptador Stripe (ACL), adaptador  │
│    SendGrid, publicador/consumidor del bus de eventos          │
└───────────────────────────┬──────────────────────────────────┘
                            ▼
┌──────────────────────────────────────────────────────────────┐
│  APPLICATION / CASOS DE USO (application/)                      │
│  CreateReservation, CancelReservation, CheckAvailability,       │
│  SearchHotels, RegisterHotel, ChargePayment...                  │
│  Orquestan entidades de dominio + puertos (interfaces), sin      │
│  conocer el framework HTTP ni el motor de base de datos.        │
└───────────────────────────┬──────────────────────────────────┘
                            ▼
┌──────────────────────────────────────────────────────────────┐
│  DOMINIO (domain/)                                               │
│  Entidades (Reservation, RoomAvailability, Hotel, User),         │
│  Value Objects (GuestInfo, PricingBreakdown), invariantes        │
│  (`availableRooms >= 0`, máquina de estados de Reservation),     │
│  funciones puras (calculatePrice). CERO dependencias hacia       │
│  afuera — ni Express, ni pg, ni Stripe se importan aquí.         │
└──────────────────────────────────────────────────────────────┘
```

**Regla de dependencia:** las flechas de dependencia apuntan siempre hacia adentro (dominio). Los `PreconditionError`/`PostconditionError`/`InvariantError` de `04-contracts.ts` viven en `domain/` y `application/`, nunca en `adapters/`. Esto es lo que permite que NFR-013 (0 vulnerabilidades de inyección SQL) se cumpla estructuralmente: el dominio nunca compone SQL; solo los repositorios en `adapters/persistence/` lo hacen, con consultas parametrizadas.

---

## 7 · Decisiones operativas

| Práctica | Restricción que la exige | Cómo se cumple |
|---|---|---|
| Pipeline CI con lint/tests/build en ≤10 min | OPS-001 | GitHub Actions; la cobertura de tests del dominio (`domain/`) es alta por construcción hexagonal (sección 2.2/ADR-002), lo que hace viable el límite de 10 minutos sin sacrificar cobertura |
| Deploy manual a producción + rollback automático si falla health check en 5 min | OPS-002 | Gate de aprobación de Tech Lead en el pipeline; `kubectl rollout undo` automatizado |
| Blue-green deploy con zero downtime | OPS-003 | Kubernetes con dos entornos activos, conmutación de tráfico tras health check (ver sección 3) |
| Métricas Prometheus (latencia, error rate, CPU/memoria, conexiones DB, cola de emails) | OPS-004 | Cada módulo expone sus propias métricas de negocio (`reservations_created_total`, `payments_processed_total`) dentro del proceso único del monolito, agregadas en `/metrics` |
| Alertas (error rate>1%, p95>2s, CPU>80%, disco>90%, TLS<14d) | OPS-005 | Reglas Prometheus/Datadog ya definidas en `03-specs/spec-operativa.md` §2.2, reutilizadas sin cambios |
| Notificación de alertas críticas a Slack + pager on-call | OPS-006 | Integración de Alertmanager/Datadog con `#hotelreserva-alerts` y rotación on-call (SRE, ver asunción A-001) |
| Runbook por cada alerta crítica | OPS-010 | `docs/runbooks/` versionado junto al código (ver estructura de código, sección 4); ya existen `runbook-db-unreachable.md` y `runbook-payment-failure.md` de la fase de spec |
| Runbooks revisados en cada post-mortem | OPS-011 | Proceso documentado, sin componente técnico adicional |
| Backups horarios (incremental) + diarios (completo), retención 30 días | OPS-007 | `pg_basebackup` + WAL archiving (incremental), `pg_dump` diario a S3 (completo) |
| Restauración desde backup < 30 min (RTO) | OPS-008 | Procedimiento documentado en runbook de DB, validado en el simulacro trimestral |
| Simulacro de DR trimestral | OPS-009 | Entorno aislado reproducible (namespace `dr-test` en Kubernetes) |
| TLS 1.3 en tránsito | NFR-011 | Terminación TLS en API Gateway (nginx); rechazo explícito de TLS 1.2 o inferior |
| Rate limiting (100 req/min búsqueda, 10 req/min pago) | NFR-014 | Aplicado en API Gateway (nginx), antes de llegar a los módulos del monolito |
| Cifrado en reposo AES-256 (PII y datos de pago) | NFR-012 | Cifrado nativo de RDS/PostgreSQL y de S3 (fotos) |
| Protección contra inyección SQL | NFR-013 | Estructural, vía patrón hexagonal + queries parametrizadas (ver sección 6) |
| RBAC transversal (VIAJERO/PROPIETARIO/SOPORTE) | FR-019 | Middleware de autorización compartido (`platform/auth-middleware/`), validado en el API Gateway y reforzado en cada `adapters/http/` de cada módulo |
| No almacenar/loguear datos de tarjeta | REG-005, REG-006, REG-007 | Anti-Corruption Layer hacia Stripe (Payments); sanitización de logs (nunca se loguea `paymentToken`, per `03-specs/spec-operativa.md` §5) |
| GDPR: exportación, borrado, consentimiento, audit log | REG-001, REG-002, REG-003, REG-004 | REG-003 (audit log) ya cubierto por la tabla `audit_log` (ADR-004); REG-001/002/004 eran **gap abierto** en las fuentes (heredado de `02-bounded-contexts.md`) — resuelto con una decisión propia (jobs `ExportUserData`/`DeleteUserData`/`ManageConsent` en el módulo IAM) documentada en el entregable de ADRs completos |
| WCAG 2.1 AA | REG-008 | Fuera del alcance de esta arquitectura de backend — responsabilidad de la capa de frontend (Web App React), no genera un componente de este diagrama |

---

## 8 · Trazabilidad: matriz restricción ↔ decisión

| Restricción | Decisión que la cumple | ADR |
|---|---|---|
| NFR-001 (búsqueda p95<500ms, hasta 10k concurrentes) | Caché Redis cache-aside (TTL 5min) delante de Catalog, fallthrough a réplica de PostgreSQL | ADR-005 |
| NFR-002 (pago p95<5s) | Llamada síncrona a Payments con timeout 10s y circuit breaker heredado de la fase de spec | ADR-003, ADR-006 |
| NFR-003 (carga página principal <2s en 4G) | SPA servida desde S3 sin CDN, payloads ligeros de Catalog; responsabilidad primaria de frontend | ADR-008 |
| NFR-004 (latencia API p95<200ms/p99<1s todos los endpoints) | Monolito modular evita saltos de red entre bounded contexts (sin latencia de red inter-servicio) | ADR-001 |
| NFR-005 (10.000 usuarios concurrentes) | Autoescalado horizontal (HPA) sobre app stateless (JWT) | ADR-001 |
| NFR-006 (1.000 reservas/día sin colas) | Capacidad transaccional de PostgreSQL con SERIALIZABLE (heredada de ADR-001 fase de spec) | ADR-004 |
| NFR-007 (escalado horizontal sin downtime) | Kubernetes HPA + blue-green deploy | ADR-001, ADR-011 |
| NFR-008 (99.5% uptime mensual) | Single-AZ con réplica activa-pasiva (justificado explícitamente en la spec comportamental) | ADR-004 |
| NFR-009 (RTO<30min) | Failover a réplica de lectura promovida + backups (ver sección 7) | ADR-004, ADR-010 |
| NFR-010 (RPO<5min) | WAL streaming replication continuo | ADR-004 |
| NFR-011 (TLS 1.3 en tránsito) | Terminación TLS en API Gateway | ADR-009 |
| NFR-012 (cifrado en reposo AES-256) | Cifrado nativo RDS + S3 | ADR-004 |
| NFR-013 (0 vulnerabilidades de inyección SQL) | Patrón hexagonal: SQL solo en `adapters/persistence/`, queries parametrizadas | ADR-002 |
| NFR-014 (rate limiting 100/10 req·min) | Aplicado en API Gateway (nginx) | ADR-009 |
| OPS-001 (pipeline CI ≤10min) | GitHub Actions + alta cobertura por diseño hexagonal | ADR-002, ADR-011 |
| OPS-002 (deploy manual + rollback) | Gate de aprobación + `kubectl rollout undo` | ADR-011 |
| OPS-003 (blue-green zero downtime) | Kubernetes, dos entornos activos | ADR-011 |
| OPS-004 (métricas Prometheus) | Instrumentación por módulo, `/metrics` agregado | ADR-009 |
| OPS-005 (alertas configuradas) | Reglas Prometheus/Datadog reutilizadas de la fase de spec | ADR-009 |
| OPS-006 (notificación Slack + pager) | Integración Alertmanager/Datadog | ADR-009 |
| OPS-007 (backups horarios/diarios, retención 30d) | WAL archiving + `pg_dump` a S3 | ADR-010 |
| OPS-008 (restore <30min) | Runbook de DB validado en simulacro trimestral | ADR-010 |
| OPS-009 (simulacro DR trimestral) | Entorno `dr-test` aislado en Kubernetes | ADR-010 |
| OPS-010 (runbook por alerta crítica) | `docs/runbooks/` versionado con el código | ADR-009 |
| OPS-011 (runbooks revisados en post-mortem) | Proceso documentado, sin componente técnico adicional | ADR-009 |
| REG-001 (exportar datos GDPR en ≤30 días) | Job `ExportUserData` en el módulo IAM (target operativo 72h per EARS-REG-001, máximo regulatorio 30 días) — gap abierto en las fuentes, cerrado con decisión propia | ADR-007 |
| REG-002 (derecho al olvido, ≤30 días) | Job `DeleteUserData` con anonimización de PII y retención de registros fiscales — gap abierto en las fuentes, cerrado con decisión propia | ADR-007 |
| REG-003 (audit log inmutable de accesos a PII) | Tabla `audit_log` append-only (ya en el modelo de datos de la fase de spec) | ADR-004 |
| REG-004 (consentimiento explícito opt-in) | Módulo `ManageConsent` versionado — gap abierto en las fuentes, cerrado con decisión propia | ADR-007 |
| REG-005 (no almacenar tarjeta completa) | Anti-Corruption Layer hacia Stripe (Payments) | ADR-003, ADR-006 |
| REG-006 (delegar a gateway PCI DSS Level 1) | Integración exclusiva vía Stripe Elements, heredada de ADR-002 fase de spec | ADR-003, ADR-006 |
| REG-007 (tokenizar, no loguear tokens) | ACL + sanitización de logs (nunca se loguea `paymentToken`) | ADR-003, ADR-006, ADR-009 |
| REG-008 (WCAG 2.1 AA) | Fuera de alcance de esta arquitectura de backend — responsabilidad de frontend | — |
| FR-007 (crear reserva + pago atómico) | Transacción única (Reservation CONFIRMED + blockRoom + outbox), patrón outbox | ADR-002, ADR-003, ADR-006 |
| FR-008 (email confirmación asíncrono) | Consumo asíncrono de `ReservationConfirmed` por Notifications, no bloqueante | ADR-003 |
| FR-009 (cancelación con reembolso) | Reembolso síncrono + liberación atómica de disponibilidad, misma transacción + outbox; reintento asíncrono (3 intentos) y escalada a Soporte a las 48h si falla (cerrado en revisión F-05) | ADR-002, ADR-003, ADR-006 |
| FR-016 (modificar reserva, recalcular, notificar) | Caso de uso `ModifyReservation` dentro de Reservations, mismo patrón de consistencia que FR-007/009 | ADR-002 |
| FR-019 (RBAC tres roles) | Middleware de autorización compartido, validado en API Gateway + cada módulo | ADR-009 |

**Cobertura: 38/38 restricciones del inventario tienen decisión documentada.**

---

## 9 · Vistas no incluidas en este entregable

- **Testing detallado** (estrategia de tests unitarios/integración/e2e por módulo, mocks de Stripe/SendGrid, fixtures de `RoomAvailability`) — queda para el módulo de implementación.
- **Estrategia de release / feature flags** — las fuentes no describen feature flags para HotelReserva (a diferencia de otros sistemas de referencia); si se necesitan en el futuro (p. ej. para introducir gradualmente el bus de eventos/outbox), se documentarán en un ADR específico.
- **Modelo de datos físico detallado** (índices exactos, tipos de columna, migraciones) — la sección 4 propone esquemas lógicos por bounded context, pero el DDL completo no es objeto de este entregable.
- **Capacity planning cuantitativo** (dimensionamiento exacto de instancias EC2/RDS, número de réplicas del HPA) — depende de pruebas de carga (k6) que las fuentes mencionan como método de verificación (NFR-001, NFR-005) pero cuyos resultados no están disponibles todavía.
- **[Cerrado en revisión de cumplimiento F-05, 2026-07-24]** El gap de reembolso asíncrono, señalado originalmente en la sección 5.4 de este documento, se resolvió con un mecanismo de reintento (3 intentos, campo `refundStatus`, escalada a Soporte a las 48h) documentado en `ADR-006-pasarela-de-pago-stripe.md`. Los umbrales concretos quedan marcados como decisión propuesta pendiente de validación formal con Legal/Compliance, no como cita literal de las fuentes — ver detalle en la sección 5.4 y en el ADR.
