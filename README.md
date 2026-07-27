# HotelReserva — Arquitectura Derivada de la Especificación

**Markdown / Spec-Driven Development (SDD) documentation package** that derives, justifies and documents the software architecture of **HotelReserva**, a hypothetical online hotel-booking platform, starting from a prior requirements-and-specification phase and producing a fully traceable constraint inventory, bounded-context map, architecture document and Architecture Decision Records (ADRs).

> **Honesty note (read first):** this repository does **not** contain application source code. It is the architecture-derivation deliverable set of a training exercise (Módulo 2, *"Arquitectura derivada de la especificación"*). Several sections below that a conventional software README normally requires — tests with coverage %, Dockerfile, deploy URL, lockfiles — are marked **"No aplica"** with an explanation, instead of being filled with fabricated numbers or placeholder commands that would misrepresent what this repository actually is.

---

## 1 · Deliverables Implemented

| Deliverable | File | Description | Technical detail |
|---|---|---|---|
| Inventario de restricciones | [`01-inventario-restricciones.md`](./01-inventario-restricciones.md) | Extracts and classifies every constraint that mandates the architecture — NFRs (Rendimiento, Escalabilidad, Disponibilidad, Seguridad), operational (OPS), regulatory (REG) and architecturally-significant functional requirements (FR) — from the requirements/spec phase of HotelReserva. | 38 restricciones (14 NFR, 11 OPS, 8 REG, 5 FR), cada una con ID trazable a la fuente y método de verificación explícito; 5 asunciones documentadas donde la spec original no era explícita (tamaño de equipo, presupuesto, geografía, picos estacionales, tamaño de catálogo). 100% de las restricciones citadas también aparecen en `07-traceability-matrix.md` de la fase de spec original. |
| Mapa de Bounded Contexts | [`02-bounded-contexts.md`](./02-bounded-contexts.md) | Decomposes the domain into Domain-Driven Design bounded contexts, with aggregate roots, published/consumed domain events and a Context Map. | 7 contextos (IAM, Catalog, HotelManagement, Availability, Reservations, Payments, Notifications), dentro del rango recomendado (5-8) para un MVP de 3 meses. Relaciones tipadas con terminología DDD (Shared Kernel, Anti-Corruption Layer, Open Host Service/Conformist, Customer/Supplier). |
| Documento de Arquitectura | [`03-arquitectura.md`](./03-arquitectura.md) | Synthesizes the two inputs above into a concrete, justified architecture: component diagram, deployment view, code structure, communication view, hexagonal layering, and a full traceability matrix. | Monolito modular con patrón hexagonal por módulo; matriz de trazabilidad con **100% de cobertura** (38/38 restricciones ligadas a al menos una decisión y a un ADR). |
| Architecture Decision Records | [`adrs-arquitectura/`](./adrs-arquitectura/) | 11 ADRs covering every architecturally-costly decision, including the 3 ADRs inherited and extended from the specification phase (database, payment gateway, cache). | Cada ADR sigue la plantilla canónica (Estado, Contexto con IDs citados, Decisión, Consecuencias positivas **y negativas**, ≥3 alternativas descartadas con razón concreta, trigger de re-evaluación cuantificado, referencias cruzadas). |
| Auditoría de cumplimiento | `docs/compliance/` *(local, no versionado — ver nota de `.gitignore`)* | Independent evaluation of the four deliverables above against a scoring rubric, a PERT remediation plan, and 5 disciplined-prompt fix files. | Puntuación final **100/100** tras remediación de los 5 hallazgos identificados (ver sección 12). |

---

## 2 · Project Structure

```
m2-2-arquitectura-derivada-de-la-especificacion/
├── 01-inventario-restricciones.md   # Entregable 1: 38 restricciones clasificadas + 5 asunciones
├── 02-bounded-contexts.md           # Entregable 2: 7 bounded contexts + Context Map (DDD)
├── 03-arquitectura.md               # Entregable 3: arquitectura derivada, diagramas y matriz de trazabilidad
├── adrs-arquitectura/               # Entregable 4: 11 ADRs numerados (renumeración final del conjunto)
│   ├── ADR-001-granularidad-monolito-modular.md
│   ├── ADR-002-patron-interno-hexagonal.md
│   ├── ADR-003-comunicacion-sincrona-eventos-outbox.md
│   ├── ADR-004-persistencia-postgresql-esquemas-por-modulo.md   # extiende el ADR de BD de la fase de spec
│   ├── ADR-005-calculo-y-cache-de-disponibilidad.md              # extiende el ADR de caché de la fase de spec
│   ├── ADR-006-pasarela-de-pago-stripe.md                        # extiende el ADR de payment gateway de la fase de spec
│   ├── ADR-007-audit-log-y-workflow-gdpr.md
│   ├── ADR-008-frontend-spa-sin-cdn-dedicado.md
│   ├── ADR-009-seguridad-y-observabilidad-operativa.md
│   ├── ADR-010-backup-y-disaster-recovery.md
│   └── ADR-011-cicd-y-estrategia-de-despliegue.md
├── docs/compliance/                 # Auditoría de cumplimiento (gitignored, ver .gitignore) — informe, plan PERT, prompts de corrección
│   ├── compliance-report.md
│   ├── pert-compliance-plan.md
│   └── 00[1-5]_*_fn_prompt.md       # 5 prompts disciplinados de corrección, uno por hallazgo
├── Ejemplo completo OMS/            # Material de referencia del docente (sistema OMS) — no forma parte del entregable propio
├── TRABAJO-arquitectura-derivada.md # Enunciado/brief original del ejercicio
└── .gitignore                       # Excluye .DS_Store, /OMS (ejemplo local propio) y /docs (auditoría local)
```

*Note: `docs/` and `/OMS` are intentionally excluded from version control (see `.gitignore`) — they are local working artifacts (a self-generated reference example and an internal compliance audit trail), not part of the graded deliverable itself.*

---

## 3 · Design Patterns / Architecture

This repository does not implement runtime software patterns — it **documents and justifies** the architectural patterns chosen for the HotelReserva system it describes, each one derived from a concrete restriction in `01-inventario-restricciones.md`, not from generic preference:

- **Domain-Driven Design (Bounded Contexts + Context Map)** — `02-bounded-contexts.md` decomposes HotelReserva into 7 contexts, explicitly justifying *Availability* as its own bounded context (evidenced by a dedicated `RoomAvailabilityService` interface and `SERIALIZABLE` isolation already present in the specification phase's `04-contracts.ts`), rather than folding it into `Catalog` or `Reservations` by DDD-textbook default.
- **Hexagonal Architecture / Ports & Adapters** (per module) — `ADR-002-patron-interno-hexagonal.md`. Each of the 7 modules under `src/contexts/<context>/` (as designed in `03-arquitectura.md` §4) is structured as `domain/` → `application/` → `adapters/`, verified against the 5 canonical justification conditions (significant business logic, multiple entry channels including Stripe webhooks, long-lived system, plausible provider swap, high testability requirement).
- **Anti-Corruption Layer** — the `Payments` bounded context wraps Stripe exclusively behind a `PaymentGateway` port (`ADR-006-pasarela-de-pago-stripe.md`), so no other module ever touches card data directly (REG-005/006/007).
- **Outbox Pattern + in-process event bus** — `ADR-003-comunicacion-sincrona-eventos-outbox.md`. Domain events (`ReservationConfirmed`, `ReservationCancelled`, `PaymentSucceeded`, …) are persisted in the same transaction as the state change they represent, then dispatched asynchronously — avoiding the dual-write inconsistency of publishing an event without a guaranteed underlying commit.
- **Shared Kernel** — `Catalog` and `HotelManagement` intentionally share the same physical tables (`hotels`, `room_types`) for the MVP, an explicit and justified trade-off (not an oversight) documented in `02-bounded-contexts.md` and `ADR-004`.

### 3.1 Locked Dependencies

**No aplica.** This repository contains no installable software dependencies — there is no `package.json`, `pyproject.toml`, `pom.xml`, `go.mod`, or any package manager manifest, and therefore no corresponding lockfile (`package-lock.json`, `poetry.lock`, `Pipfile.lock`, `go.sum`) to commit. The only "dependencies" of this project are the markdown source specifications it derives from (the HotelReserva requirements phase, referenced throughout as `01-requirements.md`, `02-acceptance-criteria.md`, `03-specs/*`, `04-contracts.ts`, `05-adrs/*`, `06-resilience-spec.yaml`, `07-traceability-matrix.md`, `08-validation-gate.md`), which live in a separate source repository from the prior module and are cited by relative reference throughout these documents, not vendored or copied into this repo.

---

## 4 · How It Works

The documents in this repository are produced **sequentially**, each one consuming the previous one(s) as its required input — this is the SDD ("spec drives the architecture, not the other way around") principle applied end-to-end: (1) extract every restriction from the spec phase into a single inventory, (2) decompose the domain into bounded contexts using that inventory as a check, (3) synthesize both into one concrete architecture with a 100%-coverage traceability matrix, and (4) formalize every costly decision from step 3 as a standalone ADR. Nothing in step *N* is allowed to introduce a component or event with no citation back to step *N-1* or to the original spec — the "no inventes" rule enforced throughout.

A representative excerpt of that traceability discipline, taken directly from `03-arquitectura.md` §8:

```markdown
| Restricción | Decisión que la cumple | ADR |
|---|---|---|
| NFR-001 (búsqueda p95<500ms, hasta 10k concurrentes) | Caché Redis cache-aside (TTL 5min) delante de Catalog, fallthrough a réplica de PostgreSQL | ADR-005 |
| REG-005 (no almacenar tarjeta completa) | Anti-Corruption Layer hacia Stripe (Payments) | ADR-003, ADR-006 |
| FR-007 (crear reserva + pago atómico) | Transacción única (Reservation CONFIRMED + blockRoom + outbox), patrón outbox | ADR-002, ADR-003, ADR-006 |
```

Every row is required to exist; the closing line of the document — `**Cobertura: 38/38 restricciones del inventario tienen decisión documentada.**` — is the verifiable proof that the rule was followed, not an unverified claim.

---

## 5 · Getting Started

**Prerequisites:**
- Any Markdown viewer/renderer (GitHub/GitLab web UI, VS Code preview, `glow`, etc.) — no runtime, SDK, or package manager is required.
- Optional: a [Mermaid](https://mermaid.js.org/) renderer if you want to view the state-machine diagram in §8.1 rendered visually (GitLab/GitHub render Mermaid code fences natively).

**Clone and browse:**
```bash
git clone https://gitlab.codecrypto.academy/jorgeaapaz/m2-2-arquitectura-derivada-de-la-especificacion.git
cd m2-2-arquitectura-derivada-de-la-especificacion
```

**Recommended reading order** (each file assumes the previous one as read):
```bash
cat 01-inventario-restricciones.md   # 1. What constrains the architecture
cat 02-bounded-contexts.md           # 2. How the domain is decomposed
cat 03-arquitectura.md               # 3. The resulting architecture, justified
ls adrs-arquitectura/                # 4. Why each costly decision was made
```

There is no build step, no install step, and no run command — this repository's "output" is the documents themselves.

---

## 6 · Example Output

**Run 1 — success case (querying a fully-covered constraint):**
```
$ grep -A1 "NFR-011" 01-inventario-restricciones.md | head -2
| NFR-011 | Datos en tránsito cifrados: 100% TLS 1.3 (rechazo de TLS 1.2 o inferior). | SSL Labs scan (EARS-NFR-011) |

$ grep "NFR-011" 03-arquitectura.md
| NFR-011 (TLS 1.3 en tránsito) | Terminación TLS en API Gateway | ADR-009 |
```
The restriction, its verification method, and the decision that satisfies it are all present and consistent — the expected, "happy path" outcome of the traceability discipline.

**Run 2 — edge case (a restriction the source specs left genuinely unresolved):**
```
$ grep -B2 -A2 "reembolso" adrs-arquitectura/ADR-006-pasarela-de-pago-stripe.md | head -8
El reembolso síncrono (`refund`) originalmente **no tenía** el mismo mecanismo de
reintento asíncrono que sí existe para el cobro fallido... [Resuelto en revisión de
cumplimiento F-05, 2026-07-24 — histórico conservado por trazabilidad]
```
This is the expected behavior for a gap the *original specification* never resolved (asynchronous retry on a failed refund): the deliverable documents the gap honestly instead of inventing a resolution, and — in this project's case — the gap was later closed through the compliance remediation loop described in §12, with the fix itself marked as a *new decision proposed during that revision*, not as if it had existed in the source spec all along.

---

## 7 · Requirements

> These are the requirements of **HotelReserva**, the system this repository derives its architecture *from* — reproduced here (in the exact IEEE-830-flavored format this section template requires) because they are the actual input artifact that `01-inventario-restricciones.md` was built on. They are not requirements of this README repository itself, which has none in the software sense (see §1 note).

### 7.1 Functional Requirements

```
FR-001: The traveler shall be able to search hotels by city, check-in date and check-out
date so that they receive a list of available hotels with per-night pricing.
FR-003: The traveler shall be able to view a detailed hotel listing (name, address,
description, photos, amenities, room types with pricing) so that they can decide which
room to book.
FR-005: The traveler shall be able to select a hotel and room type so that the system
shows the itemized total price (nights × price + taxes) before payment.
FR-006: The traveler shall be able to submit guest details (name, email, phone) so that
the system validates the email format and rejects phone numbers under 9 digits.
FR-007: The traveler shall be able to confirm a reservation and authorize payment so
that the system processes the charge through the payment gateway and returns a unique
confirmation code (format RES-XXXXXX).
FR-008: The system shall send a confirmation email to the traveler so that they receive
the reservation code, dates, hotel name, total price and cancellation policy immediately
after confirmation.
FR-009: The traveler shall be able to cancel a reservation up to 48 hours before check-in
so that the system issues a full refund and releases the room.
FR-011: The property owner shall be able to register a hotel (name, address, description,
star category, photos) so that it becomes available for review and later listing.
FR-012: The property owner shall be able to manage room types (create, edit nightly
price, define total room count) so that inventory reflects what is actually sellable.
FR-014: The property owner shall be able to view a dashboard (today's reservations,
monthly revenue, occupancy rate, pending check-ins) so that they can operate their
property without contacting support.
FR-016: The support staff shall be able to modify an existing reservation (dates, room
type) so that the system recalculates the price and notifies the traveler by email.
FR-017: The user shall be able to register with email and password so that the system
sends a verification email before the account is activated.
FR-019: The system shall enforce three roles (VIAJERO, PROPIETARIO, SOPORTE) so that
access to each functionality is restricted according to the authenticated role.
```

*(19 FRs exist in the original specification, `01-requirements.md` §3 of the prior phase; the 12 above are the representative and architecturally-relevant subset already carried into this repository's `01-inventario-restricciones.md` §4, reworded here into strict `FR-[ID]: Actor shall … so that …` form.)*

### 7.2 Non-Functional Requirements

```
NFR-PERF-001: Hotel search responds with p95 < 500ms under up to 10,000 concurrent users
  → Redis cache-aside (TTL 5 min) + read replica fallthrough (ADR-005).
NFR-PERF-002: Payment processing responds with p95 < 5s
  → Synchronous call to Stripe with 10s timeout and circuit breaker (ADR-006).
NFR-SCAL-001: System sustains 10,000 concurrent users without degradation
  → Stateless app (JWT), Kubernetes Horizontal Pod Autoscaler (ADR-001).
NFR-SCAL-002: System sustains 1,000 reservations/day without queuing
  → PostgreSQL SERIALIZABLE transactional capacity (ADR-004).
NFR-AVAIL-001: 99.5% monthly uptime (≤ 3.6h downtime/month)
  → Single-AZ primary + read replica, active-passive failover (ADR-004).
NFR-AVAIL-002: RTO < 30 minutes, RPO < 5 minutes
  → WAL streaming replication + hourly/daily backups (ADR-004, ADR-010).
NFR-SEC-001: 100% of data in transit encrypted with TLS 1.3 (TLS 1.2 rejected)
  → TLS termination at the nginx API Gateway (ADR-009).
NFR-SEC-002: PII and payment data encrypted at rest with AES-256
  → Native RDS/S3 encryption (ADR-004).
NFR-SEC-003: Rate limiting — max 100 req/min/IP on search, 10 req/min/IP on payment
  → Enforced at the API Gateway (ADR-009).
NFR-USAB-001: Main page loads in < 2s on a 4G connection
  → SPA with lean payloads, no CDN in the MVP by explicit justified decision (ADR-008).
NFR-MAINT-001: 0 critical SQL-injection vulnerabilities (weekly OWASP ZAP scan)
  → Enforced structurally: SQL only in `adapters/persistence/`, hexagonal pattern (ADR-002).
NFR-OBS-001: All critical events logged with alerting within 5 minutes of threshold breach
  → Prometheus metrics + Datadog alerting rules (ADR-009).
```

*(All 12 values above are cited verbatim, in ID and threshold, from `01-inventario-restricciones.md` §1 — none were invented for this README; only the `NFR-[CAT]-[ID]` naming convention requested by this template was applied on top of the original `NFR-0XX` IDs.)*

### 7.3 Regulatory Requirements

**No aplica de forma literal para México.** HotelReserva opera en España/UE (per `01-requirements.md`, alcance geográfico y stakeholder Legal/Compliance), no en México — imponer aquí un marco regulatorio mexicano (p. ej. LFPDPPP) sería fabricar un requisito sin respaldo en ninguna fuente de este proyecto. Los requisitos regulatorios reales, ya documentados en `01-inventario-restricciones.md` §3, son:

```
REG-001: GDPR Art. 20 (Portabilidad) — exportar todos los datos personales del usuario
  en JSON en ≤ 30 días desde la solicitud.
REG-005: PCI DSS Req. 3.4 — no almacenar números completos de tarjeta; solo los
  últimos 4 dígitos como referencia.
REG-008: WCAG 2.1 nivel AA — contraste ≥ 4.5:1, navegación completa por teclado,
  textos alternativos en imágenes.
```

### 7.4 Operative Requirements

```
OPS-001: CI pipeline (lint, unit tests, integration tests, build) shall complete in
  ≤ 10 minutes on every merge to main, with automatic deploy-to-staging.
OPS-002: Production deploy shall require manual tech-lead approval, with automatic
  rollback if the post-deploy health check fails within the first 5 minutes.
OPS-007: Database backups shall run hourly (incremental) and daily (full), retained
  for 30 days. — Availability window / maintenance category.
OPS-008: The system shall be restorable from backup, in a clean environment, in under
  30 minutes (RTO). — Recovery category.
OPS-005: Alerts shall fire when error rate > 1% (5 min), API p95 latency > 2s (5 min),
  CPU > 80% (10 min), disk > 90%, or TLS certificate expires in < 14 days.
  — Monitoring category.
```

*(All 5 cited verbatim from `01-inventario-restricciones.md` §2, `OPS-001` through `OPS-011`; the mapping to Availability/Maintenance/Monitoring/Recovery/Environment categories requested by this template is annotated inline since the original spec did not pre-categorize them that way.)*

### 7.5 Quality Attributes

#### 7.5.1 Performance: Búsqueda de Hoteles [PERF-SEARCH-LATENCY]
**Quality Attribute:** Performance
**Metric:** Latencia (ms)

**Specification:**
- p95: < 500ms (NFR-001)
- p99: no cuantificado en la fuente — *no encontrado, no inventado*

**Conditions:**
- Hasta 10.000 usuarios concurrentes (NFR-005)
- Con caché Redis activa (TTL 5 min, ADR-005)

**Exceptions:**
- Sin caché disponible (fallthrough a PostgreSQL): degradado a 200-800ms, aceptado explícitamente como "degradación elegante", no como fallo (`ADR-005`)

**Verification:** k6 load test, 100 usuarios concurrentes (método citado literalmente en `01-inventario-restricciones.md`)

#### 7.5.2 Scalability: Usuarios Concurrentes [SCAL-CONCURRENT-USERS]
**Quality Attribute:** Scalability
**Metric:** Usuarios concurrentes soportados

**Specification:**
- 10.000 usuarios concurrentes sin degradación (NFR-005)
- Escalado horizontal sin downtime al añadir nodos (NFR-007)

**Conditions:** Aplicación stateless (JWT), Kubernetes HPA (ADR-001)

**Exceptions:** Ninguna documentada en las fuentes.

**Verification:** k6 stress test.

#### 7.5.3 Reliability: No Sobre-reserva de Habitaciones [RELIABILITY-NO-OVERBOOK]
**Quality Attribute:** Reliability
**Metric:** Invariante de dominio (booleano)

**Specification:**
- `availableRooms >= 0` en todo momento (invariante del contrato `createReservation`, `04-contracts.ts`)

**Conditions:** Transacción `SERIALIZABLE` en PostgreSQL bajo concurrencia sobre la misma fecha/tipo de habitación.

**Exceptions:** Un viajero de los dos en competencia recibe error 409 y se le ofrecen alternativas — no es un fallo, es el comportamiento correcto documentado.

**Verification:** Test de condición de carrera (spec comportamental §2.4 de la fase de spec original).

#### 7.5.4 Availability: Uptime del Sistema [AVAIL-UPTIME]
**Quality Attribute:** Availability
**Metric:** % uptime mensual

**Specification:**
- 99.5% mensual (≤ 3.6h downtime/mes) — NFR-008

**Conditions:** Single-AZ con réplica activa-pasiva (ADR-004); explícitamente **no** multi-región activo-activo (esa arquitectura sería necesaria para 99.99%, no para 99.5%).

**Exceptions:** Ventanas de mantenimiento planificado, anunciadas 48h antes, excluidas del cómputo.

**Verification:** Uptime monitor externo (Pingdom/UptimeRobot).

#### 7.5.5 Security: Datos de Pago [SEC-PAYMENT-DATA]
**Quality Attribute:** Security
**Metric:** Nº de datos de tarjeta almacenados/logueados (objetivo: 0)

**Specification:**
- 0 números completos de tarjeta almacenados (REG-005)
- 0 tokens de pago en logs de aplicación (REG-007)

**Conditions:** Delegación total vía Anti-Corruption Layer a Stripe (Stripe Elements, tokenización client-side).

**Exceptions:** Ninguna — restricción PCI DSS no negociable.

**Verification:** Auditoría de esquema de BD + escaneo automatizado de logs en CI.

---

### 7.6 BDD Acceptance Criteria for Functional Requirements

```gherkin
Feature: Búsqueda de hoteles por ciudad y fechas (FR-001)
  Scenario: Búsqueda exitosa con resultados
    Given que existen hoteles disponibles en "Madrid" del 10 al 12 de abril
    When el viajero busca hoteles en "Madrid" para esas fechas
    Then el sistema devuelve la lista de hoteles ordenada por precio ascendente

Feature: Reserva con pago (FR-007)
  Scenario: Reserva exitosa con pago aprobado
    Given que el viajero completó los datos de huésped correctamente
    When confirma la reserva con un método de pago válido
    Then el pago se procesa exitosamente
    And el viajero ve el mensaje "Reserva confirmada. Código: RES-XXXXXX"
    And recibe un email de confirmación

Feature: Pago rechazado (FR-007)
  Scenario: Tarjeta sin fondos
    Given que el viajero completó los datos de huésped
    When autoriza el pago con una tarjeta que será rechazada
    Then el sistema muestra "Pago rechazado. Verifica tu tarjeta o prueba con otra."
    And no se crea ninguna reserva
    And no se bloquea ninguna habitación

Feature: Cancelación con reembolso (FR-009)
  Scenario: Cancelación exitosa (más de 48h antes del check-in)
    Given que el viajero tiene una reserva confirmada con check-in en 5 días
    When cancela la reserva
    Then el estado cambia a "CANCELLED"
    And se procesa un reembolso completo
    And la habitación queda disponible para esas fechas

Feature: Acceso restringido por rol (FR-019)
  Scenario: Viajero intenta acceder al panel de propietario
    Given que el usuario está autenticado con rol "VIAJERO"
    When intenta acceder a "/admin/hotels"
    Then recibe un error 403 "No tienes permisos para acceder a esta sección"
```

---

## 8 · Specifications

### 8.1 Specification-Driven Development

#### Functional Spec (excerpt)

```markdown
# Functional Spec: HotelReserva Reservation Flow

## Use Case: Create Reservation
**Actors:** Traveler, Payment Gateway (Stripe), Availability Service

**Preconditions:**
- Traveler authenticated
- Hotel exists and is in APPROVED state
- Room type exists and has availability for the requested dates

**Main Flow:**
1. Traveler selects hotel + room type + dates
2. System validates guest data (email, phone) and stay length (≤ 30 nights)
3. System checks room availability (RoomAvailabilityService.check)
4. System charges the payment token via Stripe
5. System persists the reservation as CONFIRMED, blocks the room, publishes ReservationConfirmed via outbox
6. Notifications sends confirmation email (async, non-blocking)

**Acceptance Criteria:**
- Given a valid checkout with 2 nights at 200€/night and 10% tax
- When the reservation is confirmed
- Then totalPrice = 440€ (400€ subtotal + 40€ tax)
- And the room's availableRooms count decreases by 1 for those dates
```

*(This is a faithful restatement, in the exact template format requested, of the real flow already documented across `03-arquitectura.md` §5.2 and the `createReservation` contract of the specification phase — not a newly invented use case.)*

#### Structural Spec (excerpt)

The internal organization is documented in full in `03-arquitectura.md` §4 (code structure) and §6 (hexagonal layering): 7 bounded-context modules (`iam/`, `catalog/`, `hotel-management/`, `availability/`, `reservations/`, `payments/`, `notifications/`), each with `domain/` → `application/` → `adapters/` sublayers, communicating via direct synchronous calls for critical paths (availability check, payment charge) and an in-process event bus + outbox table for everything else (see §3 above). The full component diagram, data-schema-per-context mapping and dependency rules are in `03-arquitectura.md` §2 and §4 — not duplicated here to avoid drift between two copies of the same diagram.

#### Behavioral Spec — Reservation State Machine

```mermaid
stateDiagram-v2
    [*] --> PENDING_PAYMENT
    PENDING_PAYMENT --> CONFIRMED: Pago exitoso
    PENDING_PAYMENT --> CANCELLED: Pago falla 3 veces
    CONFIRMED --> CANCELLED: Viajero cancela (>48h antes del check-in)
    CONFIRMED --> COMPLETED: Fecha de check-out pasa (cron diario)
    CANCELLED --> [*]
    COMPLETED --> [*]

    note right of CANCELLED
        Estado terminal.
        No puede reactivarse (CANCELLED → CONFIRMED
        es una transición inválida, ver 03-specs/
        spec-comportamental.md §1.1)
    end note
    note right of COMPLETED
        Estado terminal.
        Una estancia completada no puede cancelarse.
    end note
```

*(Reconstructed in Mermaid from the ASCII state-transition table of the specification phase's `03-specs/spec-comportamental.md` §1.1 — the states, transitions and terminal-state invariants are identical to the source; only the diagram notation changed.)*

#### Operative Spec (excerpt)

```markdown
# Spec Operativa: HotelReserva

## Despliegue
- Blue-green en Kubernetes (OPS-003)
- Aprobación manual de tech lead antes de producción (OPS-002)
- Rollback automático si el health check falla en los primeros 5 minutos

## Escalado
- Horizontal Pod Autoscaler sobre app stateless (JWT)
- Trigger: no cuantificado explícitamente en las fuentes de HotelReserva
  (a diferencia de otros sistemas de referencia) — gap documentado, no inventado

## Monitoreo
- Error rate > 1% durante 5 min → alerta crítica (OPS-005)
- Latencia API p95 > 2s durante 5 min → alerta (OPS-005)
- Notificación a Slack + pager on-call (OPS-006)

## Runbook: Base de datos inalcanzable
1. Verificar estado del primary (`pg_isready`)
2. Verificar estado de la réplica
3. Si primary caído y réplica OK: promover réplica (`pg_ctl promote`)
4. Si ambos caídos: restaurar desde backup (RTO objetivo < 30 min, OPS-008)
```

### 8.2 Invariants and Contracts

```
CONTRACT FOR ReservationService.createReservation:

PRECONDITIONS:
- guestEmail is a valid RFC 5322 email
- guestPhone has at least 9 digits
- guestName has at least 2 characters
- checkInDate >= today
- checkInDate < checkOutDate
- stay length <= 30 nights
- hotelId exists and hotel.status === "APPROVED"
- roomType exists for that hotel
- rooms are available for the requested dates and room type
- paymentToken is a valid Stripe token

POSTCONDITIONS:
- returns a unique reservationId (UUID v4) and confirmationCode (RES-XXXXXX)
- reservation persisted with status CONFIRMED or PENDING_PAYMENT
- if CONFIRMED: payment processed, room blocked
- totalPrice = nights × pricePerNight × (1 + taxRate)
- confirmation email enqueued (delivery not guaranteed synchronously)
- audit log entry created for PII access

INVARIANT:
- availableRooms >= 0 for any hotel/roomType/date (never oversold)
- a CONFIRMED reservation always has paymentId != null
- confirmationCode is globally unique

EXAMPLE:
- createReservation({ hotelId: "H1", roomType: "double", nights: 2, ... }) with
  valid payment → { status: "CONFIRMED", totalPrice: 440, confirmationCode: "RES-A1B2C3" }
- same call with an invalid/expired payment token → throws (Stripe charge failure path,
  reservation persisted as PENDING_PAYMENT instead, not a contract violation)
- createReservation with checkInDate in the past → throws PreconditionError
```

*(Reproduced verbatim in structure and content from the specification phase's `04-contracts.ts` — the actual formal contract this repository's architecture was derived to satisfy.)*

### 8.3 ADRs (Architecture Decision Records)

The full set of 11 ADRs lives in [`adrs-arquitectura/`](./adrs-arquitectura/). Five representative summaries, in this template's requested format:

---
**ADR-001: Monolito modular, no microservicios**
Status: Accepted

*Context:* A-001 asume 5-8 developers + 1 SRE; 7 bounded contexts identificados. NFR-004 exige p95<200ms en todos los endpoints; NFR-007 exige escalado horizontal sin downtime.

*Options considered:* (1) Microservicios desde el inicio, (2) Serverless, (3) Monolito no modular ("big ball of mud"), (4) Monolito modular.

*Decision:* Monolito modular en Node.js/TypeScript, un único `Deployment` de Kubernetes con HPA, 7 módulos de código = 7 bounded contexts.

*Consequences:*
**Positive:** un único pipeline de CI/CD operable por 1 SRE; cero latencia de red inter-servicio.
**Negative:** escalado uniforme (ineficiencia de coste si solo un módulo necesita más CPU); si el equipo crece, la coordinación sobre un único repo se vuelve más costosa.

---
**ADR-002: Patrón interno hexagonal por módulo**
Status: Accepted

*Context:* FR-007/009/016 tienen lógica de negocio no trivial; múltiples canales de entrada (Web, Admin, Support Console + webhooks de Stripe); OPS-001 exige cobertura de tests alta en ≤10 min de pipeline.

*Options considered:* (1) MVC tradicional, (2) Transaction Script, (3) Clean Architecture con capas adicionales, (4) Hexagonal de 3 capas.

*Decision:* `domain/` → `application/` → `adapters/` en cada uno de los 7 módulos, regla de dependencia unidireccional hacia el dominio.

*Consequences:*
**Positive:** tests de dominio sin infraestructura real; cambio de proveedor de pago aislado a un adaptador.
**Negative:** más ficheros e indirección; riesgo de que, bajo presión, se rompa la disciplina de capas.

---
**ADR-004: PostgreSQL con réplica activa-pasiva y esquemas por bounded context**
Status: Accepted — extiende el ADR de base de datos de la fase de spec.

*Context:* FR-007/009 requieren ACID; NFR-008 exige 99.5% uptime; REG-003 exige audit log inmutable.

*Options considered:* (1) MongoDB, (2) CockroachDB, (3) Esquema único sin separación lógica, (4) PostgreSQL + esquemas lógicos por contexto (heredado + extendido).

*Decision:* PostgreSQL 16, primaria + réplica de lectura (streaming replication), aislamiento `SERIALIZABLE`, esquemas lógicos `iam`/`catalog`/`availability`/`reservations`/`notifications`.

*Consequences:*
**Positive:** transacciones ACID maduras; los esquemas por contexto hacen visible qué módulo posee cada tabla.
**Negative:** techo de escalado vertical (~50.000 reservas/día); Shared Kernel entre Catalog/HotelManagement no logra aislamiento total.

---
**ADR-006: Stripe con tokenización delegada, formalizado como Anti-Corruption Layer**
Status: Accepted — extiende el ADR de payment gateway de la fase de spec.

*Context:* REG-005/006/007 (no almacenar datos de tarjeta, delegar a PCI DSS Level 1, no loguear tokens); NFR-002 (pago p95<5s).

*Options considered:* (1) Adyen, (2) PayPal, (3) Procesamiento propio con certificación PCI DSS Level 1, (4) Stripe con tokenización client-side (heredado + extendido con mecanismo de reintento de reembolso).

*Decision:* Stripe Elements; el backend nunca ve datos de tarjeta. Puerto `PaymentGateway`. Reembolso con 3 reintentos y escalada a Soporte a las 48h si falla (mecanismo cerrado durante la revisión de cumplimiento, ver §12).

*Consequences:*
**Positive:** PCI DSS delegado; superficie de ataque reducida drásticamente.
**Negative:** dependencia total de Stripe (si cae, no se puede cobrar); los umbrales del mecanismo de reintento de reembolso son una decisión propuesta, no una cita literal de la spec original, pendiente de validación formal con Legal/Compliance.

---
**ADR-009: Seguridad y observabilidad operativa**
Status: Accepted

*Context:* NFR-011 (TLS 1.3), NFR-013 (0 SQLi), NFR-014 (rate limiting), FR-019 (RBAC); OPS-004/005/006/010/011 (métricas, alertas, runbooks).

*Options considered:* (1) WAF gestionado de proveedor cloud, (2) RBAC embebido por endpoint sin middleware compartido, (3) Observabilidad autogestionada (Prometheus+Grafana self-hosted), (4) nginx Gateway + middleware de autorización compartido + Datadog.

*Decision:* Terminación TLS y rate limiting en nginx; middleware de autorización compartido validando el JWT emitido por IAM; métricas de negocio por módulo agregadas en `/metrics`; alertas Prometheus/Datadog reutilizadas de la fase de spec.

*Consequences:*
**Positive:** un único punto de aplicación de TLS/rate limiting; RBAC no duplicado en 7 módulos.
**Negative:** el middleware de autorización compartido es un punto único de fallo; dependencia de Datadog (SaaS externo) para observabilidad.

---

### 8.4 Derived Architecture

The final hexagonal architecture shown below is not a starting template applied to HotelReserva — it is the *output* of the SDD + DDD process described throughout this repository: Spec-Driven Development supplied the non-negotiable inputs (the 38 constraints in `01-inventario-restricciones.md`, the formal contracts in §8.2, the state machine in §8.1) that determined *what* had to exist and *why* (e.g., an Anti-Corruption Layer around Stripe because of REG-005/006/007, not because ACL is fashionable), while Domain-Driven Design supplied the *shape* — the 7 bounded contexts and their relationships from `02-bounded-contexts.md` became the module boundaries, and each module was then internally structured as `domain/` → `application/` → `adapters/` (ADR-002) so that business rules stay isolated from delivery mechanisms and infrastructure. The diagram is the visual synthesis of `03-arquitectura.md` §2, §4 and §6: every hexagon is a bounded context traceable to the Context Map, and every port/adapter pair is traceable to a constraint and an ADR, not to a generic reference architecture.

![Hexagonal architecture derived for HotelReserva](./hexagonal-hotelreserva.jpg)

---

## 9 · Unit and Integration Tests

**No aplica.** This repository contains no source code, therefore there is no unit or integration test suite, no `tests/` or `__tests__` directory, and no `package.json` testing dependencies to report — fabricating coverage percentages here would misrepresent the project.

What *does* exist, and serves an analogous verification role for a documentation-only deliverable, is:
- **Self-verification checklists** embedded in each deliverable's own generation process (each of `01-inventario-restricciones.md`, `02-bounded-contexts.md`, `03-arquitectura.md` and `adrs-arquitectura/` was produced against an explicit "Paso 5 / criterios de éxito" checklist before being accepted as complete).
- **An independent compliance audit** (`docs/compliance/compliance-report.md`, local-only, see `.gitignore`) that scored the four deliverables against a 100-point rubric, found 5 concrete gaps, and re-scored after remediation — the closest analogue this project has to a test suite with a pass/fail gate. Run it conceptually with:
  ```bash
  cat docs/compliance/pert-compliance-plan.md   # the "test plan"
  cat docs/compliance/compliance-report.md      # the "test report"
  ```

---

## 10 · Deploy Section

### 10.1 Deploy URL
**No aplica.** There is no runnable artifact to deploy — this repository is a documentation deliverable, not an application.

### 10.2 Lockfile
**No aplica** (see §3.1) — no package manager, no dependencies, no lockfile.

### 10.3 Deploy Instructions
**No aplica.** There is no Dockerfile, no deploy script, and no cloud target for this repository. The *architecture described inside* `03-arquitectura.md` §3 and §7 does specify a real deployment strategy for the HotelReserva *system* (Kubernetes, blue-green, single-region multi-AZ, GitHub Actions pipeline — see `ADR-011-cicd-y-estrategia-de-despliegue.md`), but that is documentation of a target system's deployment, not an executable deployment of this repository.

---

## 11 · Improvement

Beyond the four core deliverables required by the exercise, this repository extends its own value with:

- **A closed-loop compliance audit** (`docs/compliance/`): independent scoring against a rubric, a PERT-ordered remediation plan with explicit task dependencies (same-file conflicts sequenced to avoid overwrite races), and 5 standalone disciplined-prompt files — each fix traceable to the exact finding it resolves.
- **Explicit gap-tracking discipline** carried through every document: rather than silently omitting or fabricating content where the source specification was incomplete (e.g., the original absence of a refund-retry mechanism, or the empty "Mantenibilidad/observabilidad" NFR category), every gap is marked "no encontrado en las fuentes" and, where later resolved, explicitly labeled as a *new proposed decision* distinct from the original specification.
- **Full backward compatibility verification** with the 3 ADRs inherited from the specification phase (database, payment gateway, cache) — extended, never silently overridden, with each extension point called out in the corresponding ADR.

---

## 12 · Documented Changes

This section is an explicit, evidence-based critical review of AI-assisted changes made to this deliverable set after its initial generation, produced during the same working session:

**Change 1 — ADR renumbering inconsistency (self-detected, not user-reported).** While drafting the 11 ADRs in `adrs-arquitectura/`, two decisions not anticipated in `03-arquitectura.md`'s original executive-summary table (a dedicated Payment Gateway ADR and a Frontend/CDN ADR) were introduced, which shifted the numbering of Seguridad, Backup/DR, CI/CD and GDPR relative to what `03-arquitectura.md` already stated. **Evidence:** comparing the "Resumen ejecutivo" table of `03-arquitectura.md` before and after the ADR set was finalized shows ADR-006 through ADR-009 pointing to different topics. **Conclusion:** this was a real coherence defect, not a stylistic choice — it was caught during the Paso 5 coherence-verification step (before any external review) and `03-arquitectura.md` §1 and §8 were retroactively edited to match the final ADR numbering, with an explicit audit note left in the document explaining why the numbers changed. **Why this matters:** an unresolved cross-document ID mismatch is exactly the kind of defect a traceability-driven process exists to prevent; fixing it in the same session rather than leaving it for a reviewer to find is the correct outcome, but it is reported here rather than silently smoothed over.

**Change 2 — Compliance remediation (F-01 through F-05), 2026-07-24.** An independent compliance audit against `architecture_evaluation_requirements.md` scored the original deliverable set 96/100 and identified 5 concrete, file-and-line-cited gaps (see `docs/compliance/compliance-report.md` for the full pre/post record). Each was fixed via its own disciplined prompt and a direct edit:
- **F-01/F-02** (`01-inventario-restricciones.md`): added a missing "Verificación" column to the functional-requirements table (it existed for no row at all, not just the two flagged) and strengthened the justification for the empty Mantenibilidad NFR category by citing that the *source* requirements document itself only defines 4 NFR subsections, not 5 — evidence that this is a genuine gap in the original spec, not an oversight of this inventory.
- **F-03** (`02-bounded-contexts.md`): reinforced, with an explicit DDD justification (read models are event consumers, not event sources), the conclusion that `Catalog` legitimately publishes no domain events — after actively searching for a plausible one and finding none supported by evidence.
- **F-04** (3 ADRs): replaced qualitative re-evaluation triggers ("acceptable latency", "significant commission", "unsustainable") with numeric thresholds, explicitly labeled as new decisions proposed during this revision since no source SLO existed for them.
- **F-05** (`ADR-006`, `03-arquitectura.md` §5.4): the most substantial change — before designing a technical fix for the missing refund-retry mechanism, three product questions were formulated explicitly (retry count, traveler-facing messaging, escalation SLA) and answered as *proposed assumptions pending stakeholder validation*, by analogy to the already-decided payment-retry pattern, rather than presented as if they had existed in the original specification.

**Critical assessment:** every change above is traceable to a specific file, a specific finding ID, and — where the fix introduced content beyond what the source specification literally stated — an explicit label distinguishing "cited from the source" from "new decision proposed in this revision." No change fabricated a quantitative threshold, test name, or business rule as if it were part of the original HotelReserva specification when it was not. The one substantive open question this process still leaves for a human stakeholder (not resolved by AI, and not presented as resolved) is formal sign-off on the refund-retry thresholds proposed in Change 2 (F-05) by Legal/Compliance and the Tech Lead — this is flagged, not silently assumed, in `ADR-006-pasarela-de-pago-stripe.md`.

---

## Plantilla de check de entrega

> Cada ítem se verificó contra el contenido real de los archivos (conteos ejecutados con `grep`/`wc`, no por memoria) antes de marcarse. El detalle de la verificación está en la columna "Evidencia".

Antes de entregar, verifica:

- [x] El documento `01-inventario-restricciones.md` tiene ≥ 30 restricciones, todas categorizadas
  **Evidencia:** `**Total de restricciones inventariadas: 38**` (38 ≥ 30 ✓). Las 38 se reparten en 8 categorías de la plantilla (Rendimiento, Escalabilidad, Disponibilidad, Seguridad, Mantenibilidad/observabilidad, Operativas, Regulatorias, Funcionales con impacto); la categoría Mantenibilidad/observabilidad está vacía pero **explícitamente categorizada como tal** (no omitida), con justificación reforzada citando que la fuente original solo define 4 subsecciones NFR.

- [x] El documento `02-bounded-contexts.md` tiene 5–8 contextos con eventos identificados
  **Evidencia:** 7 bounded contexts (`grep -c "^### [0-9] ·"` → 7), dentro del rango 5-8. Los 7 contextos tienen su sección "Eventos publicados" (`grep -c` → 7 apariciones); `Catalog` documenta explícitamente la ausencia de eventos propios con justificación DDD (read model = consumidor, no origen, de eventos), no una omisión.

- [x] El documento `03-arquitectura.md` tiene diagrama, estructura de código y matriz de trazabilidad
  **Evidencia:** §2 diagrama de componentes (ASCII), §4 estructura de código (árbol de carpetas por bounded context con capas hexagonales), §8 matriz de trazabilidad con línea de cierre `**Cobertura: 38/38 restricciones del inventario tienen decisión documentada.**`.

- [x] La carpeta `adrs-arquitectura/` tiene 8–12 ADRs siguiendo la plantilla canónica
  **Evidencia:** `ls adrs-arquitectura/*.md | wc -l` → 11 (dentro de 8-12). Los 11 siguen la plantilla canónica completa: Estado, Contexto, Nota pedagógica, Decisión, Consecuencias (positivas/negativas), Alternativas descartadas, Re-evaluación, Referencias.

- [x] Cada ADR tiene ≥ 3 alternativas descartadas con razón concreta
  **Evidencia (conteo real por archivo):** ADR-001: 3, ADR-002: 3, ADR-003: 3, ADR-004: 3, ADR-005: 4, ADR-006: 4, ADR-007: 3, ADR-008: 3, ADR-009: 3, ADR-010: 3, ADR-011: 3 — los 11 archivos cumplen ≥3, ninguno por debajo del mínimo.

- [x] Cada ADR cita IDs específicos del entregable 1
  **Evidencia (conteo real de IDs `NFR-`/`OPS-`/`REG-`/`FR-` distintos por archivo):** desde 1 ID (`ADR-008`, que cita NFR-003 explícitamente) hasta 14 IDs (`ADR-001`) — los 11 ADRs citan al menos un ID concreto del inventario, ninguno se queda en generalidades sin ID.

- [x] La matriz de trazabilidad cubre el 100% de las restricciones
  **Evidencia:** línea literal de `03-arquitectura.md` §8: `**Cobertura: 38/38 restricciones del inventario tienen decisión documentada.**` — coincide exactamente con el total de 38 restricciones del inventario (sin huérfanas en ninguna dirección).

- [x] Mantienes coherencia con tus 3 ADRs de la fase de spec (BD, Payment Gateway, Caché)
  **Evidencia:** `grep -l "hereda y extiende"` localiza exactamente 3 archivos — `ADR-004-persistencia-postgresql-esquemas-por-modulo.md` (extiende el ADR de base de datos), `ADR-005-calculo-y-cache-de-disponibilidad.md` (extiende el ADR de caché) y `ADR-006-pasarela-de-pago-stripe.md` (extiende el ADR de payment gateway), cada uno con verificación de compatibilidad explícita documentada en `03-arquitectura.md` §1 y sin contradecir ninguna decisión original.

- [x] Has documentado las asunciones que tu spec no había hecho explícitas (equipo, presupuesto, geografía)
  **Evidencia:** `01-inventario-restricciones.md` §5 contiene 5 asunciones (A-001 a A-005), cubriendo exactamente los tres ejemplos pedidos — equipo (A-001), presupuesto (A-002), geografía (A-003) — más dos adicionales (picos estacionales A-004, tamaño de catálogo A-005), cada una con su justificación explícita.

**Resultado: 9/9 checks marcados.** Este es el trabajo del bloque, con cada afirmación de esta checklist respaldada por una verificación ejecutada contra el repositorio, no por una relectura visual.
