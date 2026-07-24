# ADR-001 · Granularidad: monolito modular, no microservicios

## Estado
Aceptada · 2026-07-24

## Contexto

`01-inventario-restricciones.md` documenta el tamaño del equipo como una asunción explícita (A-001): 5-8 developers + 1 SRE para un MVP de 3 meses. `02-bounded-contexts.md` identifica 7 bounded contexts (IAM, Catalog, HotelManagement, Availability, Reservations, Payments, Notifications). Operar 7 servicios independientes con ese tamaño de equipo exigiría, en el mejor caso, menos de un developer por servicio para cubrir desarrollo y operación simultáneamente.

Las restricciones de rendimiento NFR-004 (latencia de API p95 < 200ms, p99 < 1s en **todos** los endpoints) y NFR-005 (10.000 usuarios concurrentes) son alcanzables sin saltos de red entre bounded contexts si estos viven en el mismo proceso — un microservicio añadiría latencia de red inter-servicio exactamente en los flujos más sensibles al tiempo (crear reserva, verificar disponibilidad). NFR-007 exige escalado horizontal sin downtime, cumplible igualmente con un único desplegable stateless.

`02-bounded-contexts.md` ya documenta, sin embargo, una opcionalidad futura: Availability tiene un perfil de carga distinto al resto (alta concurrencia, aislamiento `SERIALIZABLE`), lo que podría justificar su extracción si ese perfil diverge lo suficiente — pero hoy, con la evidencia disponible, no hay una restricción de release diferenciada (pregunta 3 de granularidad) que fuerce esa separación: OPS-002 (deploy manual con aprobación) aplica de forma uniforme a todo el sistema, sin distinción por bounded context. Tampoco hay evidencia de un SLA distinto por contexto (pregunta 5): NFR-008 (99.5% uptime) se describe como "Uptime del sistema", en singular, sin diferenciación.

> 💡 **NOTA · V3** — Las cinco preguntas de granularidad no se responden con preferencia arquitectónica genérica ("microservicios son más escalables"), sino con la asunción de equipo real (A-001) y las restricciones cuantificadas del inventario. Con 5-9 personas, siete servicios independientes es una decisión que ningún inventario de restricciones de este proyecto respalda.

## Decisión

HotelReserva se construye como un **monolito modular** en Node.js 20 + TypeScript + Express, desplegado como un único `Deployment` de Kubernetes con autoescalado horizontal (HPA). El código se organiza en `src/contexts/`, con un directorio por bounded context (`iam/`, `catalog/`, `hotel-management/`, `availability/`, `reservations/`, `payments/`, `notifications/`), cada uno con sus propias carpetas `domain/`, `application/`, `adapters/` (ver ADR-002). La comunicación entre módulos es in-process (ver ADR-003), sin red entre ellos.

## Consecuencias

### Positivas
- Un único pipeline de CI/CD y un único conjunto de dashboards de observabilidad — operable por 1 SRE (A-001).
- Cero latencia de red entre bounded contexts — soporta NFR-004 sin esfuerzo adicional.
- Refactorizaciones cross-context (p. ej. cambiar cómo Reservations bloquea disponibilidad) son atómicas en un solo despliegue, sin coordinación entre repositorios/equipos.

### Negativas (trade-offs aceptados)
- Todo el sistema se despliega junto: un bug en Notifications puede, en el peor caso, degradar el rendimiento de Reservations al compartir proceso (mitigado por el aislamiento hexagonal de ADR-002 y por timeouts explícitos por dependencia, `06-resilience-spec.yaml`).
- El escalado es uniforme: si solo Catalog/Availability necesitan más CPU en un pico de búsquedas, se escala toda la aplicación por igual — ineficiencia de coste aceptada a cambio de simplicidad operativa.
- Si el equipo crece significativamente, la coordinación de cambios sobre un único repositorio/desplegable se vuelve más costosa que con servicios independientes.

## Alternativas descartadas

### A · Microservicios desde el inicio
**Por qué se descartó:**
- Con la asunción de equipo (A-001, 5-8 dev + 1 SRE) frente a 7 bounded contexts, no hay masa crítica para operar servicios independientes (observabilidad distribuida, versionado de contratos entre servicios, despliegues coordinados) sin comprometer el timeline de 3 meses.
- Introduciría latencia de red exactamente en los flujos con restricción de latencia más estricta (NFR-004, NFR-001 búsqueda <500ms).
- Ninguna restricción de release diferenciada (pregunta 3) lo exige hoy: OPS-002 aplica igual a todo el sistema.

### B · Serverless (funciones gestionadas por evento)
**Por qué se descartó:**
- Ninguna fuente (`01-inventario-restricciones.md`, `02-bounded-contexts.md`) documenta esta opción como decidida o evaluada.
- La transacción `SERIALIZABLE` de Availability (invariante `availableRooms >= 0`) y la conexión persistente a PostgreSQL encajan mal con el modelo de ejecución por invocación de funciones (cold starts, límites de conexión a BD).
- Los backups y el simulacro de DR trimestral (OPS-007, OPS-008, OPS-009) están pensados para una base de datos gestionada de forma tradicional, no para una arquitectura basada en funciones.

### C · Monolito no modular ("big ball of mud")
**Por qué se descartó:**
- Violaría NFR-013 (0 vulnerabilidades de inyección SQL) al no forzar ningún límite entre lógica de negocio y acceso a datos.
- Dificultaría aislar Payments como Anti-Corruption Layer, comprometiendo REG-005/REG-006/REG-007 (aislamiento de datos de tarjeta) al no existir una frontera de módulo clara que impida que otro módulo toque el flujo de pago directamente.

## Re-evaluación
Revisar esta decisión si: (a) el equipo supera las 15 personas, superando ampliamente la asunción A-001; o (b) el perfil de carga de Availability/Catalog diverge más de 10× del resto del sistema (p. ej. picos de búsqueda muy superiores a los de creación de reservas, medidos con las métricas `http_request_duration_seconds` y `reservations_created_total` de OPS-004), momento en el que la extracción de Availability/Catalog como servicio independiente — ya anticipada como opcionalidad en `02-bounded-contexts.md` — pasaría de opcional a justificada.

## Referencias
- Arquitectura: `03-arquitectura.md` (sección 1, sección 2.1)
- ADRs relacionados: ADR-002 (patrón interno), ADR-003 (comunicación), ADR-011 (CI/CD y despliegue)

---
