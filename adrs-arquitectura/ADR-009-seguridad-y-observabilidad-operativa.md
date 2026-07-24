# ADR-009 · Seguridad y observabilidad operativa

## Estado
Aceptada · 2026-07-24

## Contexto

NFR-011 exige TLS 1.3 en tránsito (rechazo de TLS 1.2 o inferior); NFR-013 exige 0 vulnerabilidades críticas de inyección SQL; NFR-014 exige rate limiting (100 req/min por IP en búsqueda, 10 req/min en pago); FR-019 exige que el sistema restrinja el acceso a funcionalidades según tres roles (VIAJERO, PROPIETARIO, SOPORTE). OPS-004 exige métricas Prometheus (latencia, error rate, CPU/memoria, conexiones DB, cola de emails); OPS-005 exige alertas sobre umbrales concretos; OPS-006 exige notificación a Slack y pager on-call; OPS-010/OPS-011 exigen runbooks versionados y revisados en post-mortem.

`03-specs/spec-estructural.md` §1 ya sitúa "Rate limiting · TLS termination · Auth middleware (JWT validation)" en el API Gateway (nginx), y la tabla de infraestructura ya decide Datadog para observabilidad — este ADR consolida esas piezas dispersas en una decisión única y coherente, con la matriz de trazabilidad de `03-arquitectura.md` §8 como respaldo de qué restricción cubre cada práctica.

> 💡 **NOTA · V2** — La seguridad operativa no es una lista de buenas prácticas genéricas: cada práctica de este ADR está aquí porque una restricción concreta la exige (NFR-011, NFR-013, NFR-014, FR-019, OPS-004/005/006/010/011), no porque "es lo que se suele hacer".

## Decisión

- **Terminación TLS 1.3 y rate limiting** en el API Gateway (nginx), antes de que cualquier request llegue a los módulos del monolito — un único punto de aplicación, no siete implementaciones distintas.
- **RBAC transversal**: middleware de autorización compartido (`platform/auth-middleware/`) que valida el JWT emitido por IAM (ADR-001, relación Open Host Service/Conformist de `02-bounded-contexts.md`) y expone el rol (`VIAJERO`/`PROPIETARIO`/`SOPORTE`) a cada `adapters/http/` de cada módulo, que decide localmente qué operaciones permite ese rol.
- **Protección contra inyección SQL**: estructural, heredada de ADR-002 — el SQL solo existe en `adapters/persistence/`, siempre parametrizado (nunca concatenación de strings), reforzado con `OWASP ZAP scan` semanal (NFR-013) en el pipeline de CI/CD (ADR-011).
- **Observabilidad**: cada módulo instrumenta sus propias métricas de negocio (`reservations_created_total`, `payments_processed_total`, `email_queue_size`) además de las métricas HTTP genéricas (`http_request_duration_seconds`), todas expuestas en un único endpoint `/metrics` agregado (dado que es un monolito, ADR-001) y recolectadas por Datadog.
- **Alertas y runbooks**: reglas Prometheus/Datadog reutilizadas literalmente de `03-specs/spec-operativa.md` §2.2 (sin reinventarlas), notificando a `#hotelreserva-alerts` y al pager de SRE on-call; cada alerta crítica referencia un runbook en `docs/runbooks/` (ya existen `runbook-db-unreachable.md` y `runbook-payment-failure.md` de la fase de spec).

## Consecuencias

### Positivas
- Un único punto de aplicación de TLS/rate limiting reduce el riesgo de que un módulo lo omita por descuido.
- El middleware de autorización compartido evita duplicar lógica de RBAC en 7 módulos — un cambio en la política de roles se hace en un solo lugar.
- Las métricas de negocio (no solo HTTP genéricas) permiten diagnosticar problemas específicos del dominio (p. ej. `email_queue_size` creciendo indica un problema de Notifications, no del sistema en general).

### Negativas (trade-offs aceptados)
- El middleware de autorización compartido es un punto único de fallo para RBAC: un bug ahí afecta a los 7 módulos simultáneamente — se mitiga con cobertura de tests alta (ADR-002, condición 5) específicamente sobre este componente.
- Depender de Datadog (SaaS externo) para observabilidad introduce una dependencia externa adicional — si Datadog tiene una interrupción, se pierde visibilidad (no el servicio en sí, solo la observabilidad), sin que las fuentes describan un plan de contingencia para ese escenario específico.
- El endpoint `/metrics` agregado del monolito expone métricas de los 7 módulos en un único lugar — si se extrae un módulo como servicio independiente en el futuro (ADR-001), habrá que separar también la instrumentación.

## Alternativas descartadas

### A · WAF gestionado de un proveedor cloud en lugar de nginx + reglas propias
**Por qué se descartó:** coste adicional no justificado por el presupuesto asumido (A-002, 300-500 €/mes) para el volumen de tráfico esperado (NFR-005, 10.000 usuarios concurrentes); nginx con TLS termination + rate limiting ya cubre NFR-011/NFR-014 sin necesidad de un servicio gestionado adicional.

### B · RBAC embebido por endpoint sin middleware compartido
**Por qué se descartó:** duplicaría la lógica de autorización en los 7 módulos, aumentando el riesgo de que un endpoint quede insuficientemente protegido por un descuido local en vez de por una decisión centralizada — inconsistente con el patrón hexagonal de ADR-002, que busca precisamente evitar lógica transversal dispersa.

### C · Observabilidad autogestionada (Prometheus + Grafana self-hosted) en vez de Datadog
**Por qué se descartó:** mayor carga operativa para un equipo de 1 SRE (A-001) que ya debe operar backups, DR y el pipeline de CI/CD; Datadog ya está decidido en la tabla de infraestructura de la fase de spec (`03-specs/spec-estructural.md` §4), y este ADR no encuentra evidencia para reabrir esa elección.

## Re-evaluación
**Umbral cuantificado (revisión de cumplimiento F-04, 2026-07-24):** ninguna fuente cuantifica "insostenible" ni "rentable", así que se proponen aquí dos umbrales concretos como decisión nueva de esta revisión:
- **Volumen de alertas:** revisar si el 1 SRE en rotación (A-001) recibe **más de 10 alertas críticas por semana durante 3 semanas consecutivas** — señal de que el equipo de SRE necesita crecer o de que las reglas de alerta de `03-specs/spec-operativa.md` §2.2 generan demasiado ruido/falsos positivos.
- **Coste de Datadog:** revisar si el coste mensual de Datadog **supera el 20% del presupuesto de infraestructura asumido (A-002, 300-500 €/mes)** — es decir, ~60-100 €/mes — a medida que el sistema crece más allá de NFR-005/NFR-006.

## Referencias
- Arquitectura: `03-arquitectura.md` (sección 6, sección 7 — filas NFR-011, NFR-013, NFR-014, FR-019, OPS-004/005/006/010/011)
- ADRs relacionados: ADR-001 (granularidad), ADR-002 (patrón interno), ADR-006 (pasarela de pago, sanitización de logs)

---
