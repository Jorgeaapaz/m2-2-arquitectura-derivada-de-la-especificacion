# ADR-007 · Audit log inmutable y workflow de cumplimiento GDPR

## Estado
Aceptada · 2026-07-24

## Contexto

REG-003 exige un log de auditoría inmutable de todo acceso a PII (quién, cuándo, qué dato, desde qué IP) — ya cubierto por la tabla `audit_log` append-only del modelo de datos (`03-specs/spec-estructural.md` §3, `AuditEntry`), reutilizada sin cambios en ADR-004.

REG-001 (exportar todos los datos personales en JSON, ≤30 días según `01-requirements.md`, refinado a ≤72 horas en el criterio EARS-REG-001 de `02-acceptance-criteria.md`), REG-002 (eliminar PII en ≤30 días salvo obligación fiscal) y REG-004 (consentimiento explícito opt-in, versionado) quedaron documentados en `02-bounded-contexts.md` y en `03-arquitectura.md` §7/§8 como **gap abierto**: ninguna fuente describe un endpoint, job o módulo que los implemente. Este ADR cierra esa decisión pendiente, en vez de dejarla como nota permanente.

La PII de HotelReserva vive repartida en dos bounded contexts: `IAM` (aggregate root `User`: email, name, phone) y `Reservations` (`guestName`, `guestEmail`, `guestPhone` embebidos en cada `Reservation`, capturados como snapshot en el momento de la reserva — ver `02-bounded-contexts.md`, respuesta a la pregunta 3). Ningún bounded context existente es dueño natural de "orquestar" un export/borrado que cruza ambos.

> 💡 **NOTA · V2** — Las restricciones regulatorias no se pueden dejar como nota al margen: REG-001/002/004 son tan vinculantes como REG-005/006/007 (ya resueltas en ADR-006). No tener un ADR para ellas sería tratar el cumplimiento GDPR como opcional, cuando el inventario las marca con el mismo peso normativo.

## Decisión

Se añade un tercer conjunto de casos de uso dentro del módulo `iam/` (dueño natural de `User`, la entidad "raíz" de identidad de la persona) bajo `iam/application/compliance/`:

- **`ExportUserData`** (REG-001): job asíncrono que, al ser solicitado, consulta `User` (IAM) y las líneas de `Reservation` cuyo `guestUserId` coincide (Reservations, vía consulta de solo lectura cross-schema — no una nueva dependencia de escritura), ensambla un JSON, lo deja disponible para descarga y notifica al usuario. Target operativo: ≤72 horas (EARS-REG-001), dentro del máximo regulatorio de 30 días (REG-001 literal).
- **`DeleteUserData`** (REG-002): job que anonimiza `guestName`/`guestEmail`/`guestPhone` en las reservas del usuario (sustituidos por un marcador `ANONYMIZED`) y elimina el registro de `User` en IAM, **conservando** los campos económicos de la reserva (`total`, `tax`, fechas) requeridos por obligación fiscal, tal como exige literalmente REG-002 ("excepto los requeridos por obligación fiscal"). Cada ejecución queda registrada en `audit_log` (REG-003).
- **`ManageConsent`** (REG-004): módulo de consentimiento versionado — cada usuario tiene un registro de qué versión de la política aceptó y cuándo; toda comunicación comercial por email verifica el consentimiento vigente antes de encolarse en `Notifications`.

Estos tres casos de uso se publican como eventos vía el bus de ADR-003 (`UserDataExportRequested`, `UserDataDeletionRequested`) para que `Reservations` reaccione dentro de su propio módulo (anonimización de sus propios campos), en vez de que `iam/` escriba directamente sobre tablas de `Reservations` — preservando el aislamiento de bounded contexts de ADR-002.

## Consecuencias

### Positivas
- Cierra un gap regulatorio real en vez de dejarlo como nota permanente — reduce el riesgo legal explícitamente señalado en las entrevistas de stakeholders (Ana Torres, Legal/Compliance).
- Reutiliza el mecanismo de eventos ya decidido (ADR-003) en vez de introducir un mecanismo de comunicación nuevo solo para GDPR.
- El registro en `audit_log` de cada borrado/exportación da trazabilidad legal completa (quién solicitó qué y cuándo).

### Negativas (trade-offs aceptados)
- `ExportUserData` requiere una consulta de solo lectura que cruza el esquema de `iam` y el de `reservations` — un acoplamiento de lectura que el resto de la arquitectura evita deliberadamente (Shared Kernel solo entre Catalog/HotelManagement/Availability). Se acepta aquí porque no hay alternativa razonable: GDPR exige una vista consolidada de la persona, no fragmentada por bounded context.
- No hay evidencia en las fuentes de un plazo objetivo distinto para `DeleteUserData`; se usa el máximo regulatorio de 30 días como SLO por defecto, sin un target más ambicioso como el de exportación (72h) por falta de evidencia que lo justifique.
- Este ADR toma una decisión de diseño (dónde vive el código, cómo se orquesta) sin que las fuentes originales lo hayan especificado — es una decisión razonada, no una restricción literal, y debe validarse con Legal/Compliance (Ana Torres) antes de implementarse.

## Alternativas descartadas

### A · Gestión manual vía tickets de soporte
**Por qué se descartó:** no escala con el crecimiento de usuarios y no garantiza de forma auditable el cumplimiento del plazo de 30 días (REG-001/002) a medida que el volumen de solicitudes crece — riesgo legal inaceptable frente a una obligación regulatoria explícita.

### B · Cada bounded context expone su propio endpoint público de export/delete, sin orquestador
**Por qué se descartó:** fragmenta la experiencia del usuario (tendría que solicitar el borrado por separado en IAM y en Reservations) y dificulta auditar de extremo a extremo que un borrado se completó en todos los lugares donde vive su PII.

### C · Borrado físico total sin conservar registros fiscales
**Por qué se descartó:** contradice literalmente REG-002 ("excepto los requeridos por obligación fiscal") — un borrado total violaría la propia restricción que se intenta cumplir.

## Re-evaluación
Revisar si el volumen de solicitudes de exportación/borrado crece lo suficiente como para que el job asíncrono necesite paralelización explícita, o si Legal/Compliance define un SLO propio para `DeleteUserData` (hoy asumido en 30 días por defecto, sin evidencia de un target más estricto).

## Referencias
- Arquitectura: `03-arquitectura.md` (sección 7, sección 8 — filas REG-001, REG-002, REG-003, REG-004)
- Bounded contexts: `02-bounded-contexts.md` (gap abierto señalado en la sección de advertencias)
- ADRs relacionados: ADR-002 (patrón interno), ADR-003 (comunicación/eventos), ADR-004 (persistencia/audit_log)

---
