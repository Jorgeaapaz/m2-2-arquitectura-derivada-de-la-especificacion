# 01 · Inventario de restricciones arquitectónicas — HotelReserva

> Entregable 1 — Aplicación del Vídeo 2.
> Input: SRS de HotelReserva. Output: restricciones que mandan sobre la arquitectura.
>
> Fuentes procesadas: `01-requirements.md`, `02-acceptance-criteria.md`, `03-specs/spec-funcional.md`, `03-specs/spec-estructural.md`, `03-specs/spec-comportamental.md`, `03-specs/spec-operativa.md`, `04-contracts.ts`, `05-adrs/ADR-001-base-de-datos.md`, `05-adrs/ADR-002-payment-gateway.md`, `05-adrs/ADR-003-estrategia-cache.md`, `06-resilience-spec.yaml`, `07-traceability-matrix.md`, `08-validation-gate.md`. No falta ninguna de las fuentes esperadas por la plantilla.

## 1 · Quality Attributes y NFRs cuantificados

### Rendimiento

| ID | Requisito | Condición de carga | Verificación |
|---|---|---|---|
| NFR-001 | Tiempo de respuesta de búsqueda de hoteles: p95 < 500ms | 100 usuarios concurrentes (Medición); hasta 10.000 usuarios concurrentes sin degradación (EARS-NFR-001) | k6 load test, 100 usuarios concurrentes |
| NFR-002 | Tiempo de respuesta de procesamiento de pago: p95 < 5s | Durante el procesamiento de un pago vía `/api/reservations` (patrón State-driven, EARS-NFR-002); sin cifra de concurrencia específica en las fuentes | k6 load test, endpoint `/api/reservations` |
| NFR-003 | Tiempo de carga de la página principal < 2s | Conexión 4G | Lighthouse, Web Vitals (LCP) |
| NFR-004 | Latencia de API (todos los endpoints): p95 < 200ms, p99 < 1s | Tráfico general de la API; sin condición de carga cuantificada explícita en las fuentes | APM (Datadog/New Relic) |

### Escalabilidad

| ID | Requisito | Verificación |
|---|---|---|
| NFR-005 | El sistema SHALL soportar 10.000 usuarios concurrentes sin degradación. | k6 stress test |
| NFR-006 | El sistema SHALL soportar 1.000 reservas/día sin colas. | Monitorización de throughput |
| NFR-007 | El sistema SHALL permitir escalado horizontal (añadir nodos) sin downtime. | Prueba de scaling en staging |

### Disponibilidad

| ID | Requisito | Verificación |
|---|---|---|
| NFR-008 | Uptime del sistema: 99.5% mensual (≤ 3.6h downtime/mes). | Uptime monitor (Pingdom/UptimeRobot) (EARS-NFR-008) |
| NFR-009 | RTO (Recovery Time Objective) < 30 minutos. | Simulacro trimestral de DR |
| NFR-010 | RPO (Recovery Point Objective) < 5 minutos de datos. | Verificación de backups incrementales (EARS-NFR-010) |

### Seguridad

| ID | Requisito | Verificación |
|---|---|---|
| NFR-011 | Datos en tránsito cifrados: 100% TLS 1.3 (rechazo de TLS 1.2 o inferior). | SSL Labs scan (EARS-NFR-011) |
| NFR-012 | Datos en reposo cifrados: AES-256 para PII y datos de pago. | Auditoría de cifrado |
| NFR-013 | Protección contra inyección SQL: 0 vulnerabilidades críticas. | OWASP ZAP scan semanal |
| NFR-014 | Rate limiting en API: máx. 100 req/min por IP en búsqueda, 10 req/min en pago. | Test de rate limiting (EARS-NFR-014) |

### Mantenibilidad / observabilidad

*No encontrado en las fuentes — confirmado en revisión de cumplimiento (F-02, 2026-07-24).* `01-requirements.md` §4 ("Requisitos No-Funcionales") solo contiene 4 subsecciones explícitas en la fuente original: 4.1 Rendimiento, 4.2 Escalabilidad, 4.3 Disponibilidad y 4.4 Seguridad — **no existe una subsección "4.5 Mantenibilidad" en el documento de requisitos**, a diferencia de las otras cuatro categorías, que sí están numeradas y tituladas explícitamente por los propios autores de la spec. Esto no es una omisión de este inventario: es una propiedad verificable de la fuente.

Se revisaron adicionalmente `03-specs/spec-operativa.md` y `02-acceptance-criteria.md` en busca de una restricción de mantenibilidad no capturada con ID propio. El único candidato es el detalle "cobertura > 80%" que aparece en `03-specs/spec-operativa.md` §1 (paso `test:unit` del pipeline YAML) — pero es una **elaboración de implementación de OPS-001** (que ya exige "tests unitarios, tests de integración" en el pipeline de CI), no una restricción con ID propio en `01-requirements.md`. Documentarlo aquí como un NFR nuevo violaría la regla de oro de no inventar IDs que no existen literalmente en las fuentes; se mantiene clasificado bajo OPS-001 en la Sección 2, sin duplicarlo.

**Conclusión:** la categoría vacía es correcta y defendible — es un hueco real de la fase de requisitos de HotelReserva (los autores de la spec no definieron NFRs de mantenibilidad con SLO propio), no un hueco de este proceso de inventario.

## 2 · Restricciones operativas

| ID | Restricción | Implicación arquitectónica esperada |
|---|---|---|
| OPS-001 | Todo merge a `main` dispara pipeline de CI (lint, tests unitarios, tests de integración, build, deploy a staging) en ≤ 10 minutos. | Exige suite de tests rápida y paralelizable, y pipeline de CI con presupuesto de tiempo ajustado |
| OPS-002 | Deploy a producción manual (aprobación de tech lead) con rollback automatizado si el health check falla en los primeros 5 minutos. | Requiere gate de aprobación humana en el pipeline y un orquestador con capacidad de rollback automático (health checks + `rollout undo`) |
| OPS-003 | El sistema SHALL soportar deploys blue-green con zero downtime. | Exige infraestructura con múltiples réplicas activas y enrutamiento capaz de conmutar tráfico sin interrupción (p. ej. Kubernetes) |
| OPS-004 | Exponer métricas Prometheus: latencia por endpoint, tasa de errores, CPU/memoria, conexiones DB activas, cola de emails pendientes. | Requiere instrumentación uniforme (`/metrics`) en todos los servicios y almacenamiento de series temporales |
| OPS-005 | Alertas configuradas: error rate > 1% (5 min), latencia p95 > 2s (5 min), CPU > 80% (10 min), disco > 90%, certificado TLS < 14 días. | Exige motor de reglas de alerta sobre las métricas expuestas (Prometheus Alertmanager o equivalente) |
| OPS-006 | Toda alerta crítica notifica al canal de Slack `#hotelreserva-alerts` y al pager de SRE on-call. | Requiere integración con sistema de notificación/incident management y rotación on-call |
| OPS-007 | Backups de base de datos horarios (incremental) y diarios (completo), con retención de 30 días. | Exige estrategia de backup automatizada (WAL archiving + `pg_dump`) con almacenamiento externo duradero (S3) |
| OPS-008 | El sistema SHALL poder restaurarse desde backup en un entorno limpio en menos de 30 minutos (RTO). | Requiere procedimiento de recuperación probado, reproducible y con tiempos acotados |
| OPS-009 | Simulacro de disaster recovery cada trimestre, documentando resultado y actualizando runbook. | Exige entorno aislado reproducible (namespace `dr-test`) para pruebas de DR sin afectar producción |
| OPS-010 | Cada alerta crítica tiene un runbook asociado (síntomas, diagnóstico, remediación, criterios de escalada). | Exige documentación operativa estructurada y mantenida junto al código, mapeada 1:1 con las reglas de alerta |
| OPS-011 | Los runbooks se almacenan en el repositorio junto al código y se revisan en cada post-mortem. | Implica proceso de mejora continua integrado en el flujo de desarrollo (documentación como código) |

## 3 · Restricciones regulatorias

| ID | Regulación | Requisito técnico derivado |
|---|---|---|
| REG-001 | GDPR Art. 20 — Portabilidad: exportar todos los datos personales en JSON en ≤ 30 días. | Job asíncrono de exportación de datos personales con notificación de disponibilidad (EARS-REG-001) |
| REG-002 | GDPR Art. 17 — Derecho al olvido: eliminar PII en ≤ 30 días salvo obligación fiscal. | Proceso de borrado con retención selectiva (anonimización de registros financieros exigidos por ley) |
| REG-003 | GDPR Art. 30 — Registro de actividades: log de auditoría inmutable de todo acceso a PII. | Tabla append-only (`AuditEntry`) con accessor, timestamp, dato accedido, IP origen y propósito |
| REG-004 | GDPR Art. 7 — Consentimiento explícito (opt-in, no premarcado) antes de comunicaciones comerciales. | Módulo de gestión de consentimiento versionado, con re-consentimiento ante cambios de política |
| REG-005 | PCI DSS Req. 3.4 — No almacenar números completos de tarjeta; solo los últimos 4 dígitos. | Delegación total del almacenamiento de datos de tarjeta a un proveedor externo tokenizador |
| REG-006 | PCI DSS Req. 3.1 — Todo procesamiento de pago delegado a un gateway certificado PCI DSS Level 1. | El backend nunca toca datos de tarjeta directamente; integración exclusiva vía SDK/Elements del proveedor |
| REG-007 | PCI DSS Req. 4.1 — Tokenizar datos de pago antes de transmitirlos; no loguear tokens de pago. | Tokenización client-side + sanitización activa de logs de aplicación (alerta si aparece un token) |
| REG-008 | WCAG 2.1 nivel AA: contraste ≥ 4.5:1, navegación completa por teclado, textos alternativos en imágenes. | Requisitos de accesibilidad exigibles en la capa de frontend/UI |

## 4 · Restricciones funcionales con impacto arquitectónico

| ID | Requisito funcional | Impacto arquitectónico | Verificación |
|---|---|---|---|
| FR-007 | El viajero confirma la reserva y autoriza el pago; el sistema procesa el pago vía payment gateway y retorna un código de confirmación único. | Exige orquestación transaccional entre reserva, disponibilidad y pago, con estado intermedio `PENDING_PAYMENT` y reintento asíncrono si el gateway no responde (patrón saga / reconciliación de estado, ver contrato `createReservation` en [[04-contracts.ts]]) | `reservation.e2e.spec.ts` (`07-traceability-matrix.md`) |
| FR-008 | El sistema envía un email de confirmación al viajero con código de reserva, fechas, hotel, precio y política de cancelación. | Asincronía aceptable → requiere cola de notificación persistente (Redis + backup en PostgreSQL) desacoplada del flujo síncrono de creación de reserva, para no bloquear la confirmación si el email falla | `email.integration.spec.ts` (no crítico, `07-traceability-matrix.md`) |
| FR-009 | El viajero cancela una reserva hasta 48h antes del check-in; el sistema procesa el reembolso completo y libera la habitación. | Exige transacción de reembolso contra el payment gateway coordinada con la liberación atómica de disponibilidad y la transición de estado de la reserva (invariante: `CANCELLED` es estado terminal) | `cancellation.e2e.spec.ts` (`07-traceability-matrix.md`) |
| FR-016 | El staff de soporte modifica una reserva existente (fechas, habitación); el sistema recalcula el precio y notifica al viajero. | Introduce necesidad de mantener consistencia entre la reserva modificada, la disponibilidad liberada/re-reservada y la notificación asíncrona resultante — mismo patrón de coordinación que FR-007/FR-009 pero disparado por un actor distinto (soporte) | Test de modificación de reserva: recálculo de precio + reasignación de disponibilidad + notificación asíncrona (`modify-reservation.e2e.spec.ts`) — **propuesto en esta revisión de cumplimiento (F-01)**, no existe en `07-traceability-matrix.md` original |
| FR-019 | El sistema soporta tres roles (VIAJERO, PROPIETARIO, SOPORTE) y restringe el acceso a funcionalidades según el rol. | Exige una capa transversal de autorización (RBAC) aplicada de forma consistente en el API Gateway y en cada servicio, no solo en el frontend | Test de autorización por rol sobre endpoints protegidos: acceso permitido/rechazado según rol, cubriendo el escenario BDD "Acceso restringido por rol" (`rbac.integration.spec.ts`) — **propuesto en esta revisión de cumplimiento (F-01)**, no existe en `07-traceability-matrix.md` original |

## 5 · Asunciones explícitas

- **A-001** — Tamaño del equipo: se asume un rango de 5-8 developers + 1 SRE. *Justificación:* las fuentes no cuantifican el equipo (solo listan 7 stakeholders con roles como Tech Lead, SRE/Ops, PO), pero el MVP de 3 meses y el alcance de 19 FR + 14 NFR + 8 REG + 11 OPS son coherentes con un equipo pequeño, en línea con la referencia de dominio de la skill.
- **A-002** — Presupuesto de infraestructura: se asume un rango de 300-500 €/mes. *Justificación:* las fuentes no indican cifra alguna; el rango es razonable para un MVP con un solo clúster PostgreSQL+réplica, Redis, y despliegue Kubernetes de tamaño reducido (sin multi-región), consistente con NFR-008 (99.5%, no 99.99%) que explícitamente descarta arquitecturas multi-región activo-activo más costosas.
- **A-003** — Geografía de los usuarios: se asume España como mercado inicial, con posible ampliación a la UE. *Justificación:* las fuentes no lo declaran explícitamente, pero el soporte de español e inglés (fuera de alcance: "multi-idioma" más allá de esos dos) y el cumplimiento GDPR apuntan a un mercado inicial español con proyección europea.
- **A-004** — Pico estacional de demanda: se asume un multiplicador de x2-3 sobre la carga normal en fines de semana largos y temporada vacacional (Semana Santa, verano, Navidad). *Justificación:* ninguna fuente cuantifica un pico (a diferencia de NFR-005, que da la cifra de usuarios concurrentes en general, sin distinguir temporada alta); se asume un multiplicador moderado típico del dominio de reservas de viaje por planificación anticipada, sin la magnitud extrema de un pico de e-commerce tipo Black Friday.
- **A-005** — Tamaño del catálogo de hoteles: no cuantificado en las fuentes. Se asume una escala inicial de cientos a pocos miles de hoteles activos, coherente con un MVP de 1.000 reservas/día (NFR-006). *Justificación:* relevante para la decisión de caché (ADR-003) y para descartar Elasticsearch en favor de PostgreSQL + Redis, tal como el propio ADR-003 argumenta ("nuestras búsquedas son por campos estructurados, no full-text").

## Resumen ejecutivo

| Categoría | Nº | Decisiones que tienden a generar |
|---|---|---|
| Rendimiento | 4 | Caché de lecturas, indexación, presupuesto de latencia por endpoint |
| Escalabilidad | 3 | Escalado horizontal sin estado, monitorización de throughput |
| Disponibilidad | 3 | Réplica de lectura con failover, estrategia de backup/DR con RTO/RPO |
| Seguridad | 4 | Cifrado en tránsito/reposo, rate limiting, protección ante inyección |
| Mantenibilidad / observabilidad | 0 | — (sin restricciones NFR en esta categoría; cubierto parcialmente por OPS-004/005) |
| Operativas | 11 | Pipeline CI/CD con gate manual y rollback, blue-green deploy, alerting y runbooks |
| Regulatorias | 8 | Delegación de datos de pago a PSP certificado, audit trail append-only, consentimiento versionado |
| Funcionales con impacto | 5 | Orquestación transaccional reserva+pago, colas de notificación asíncrona, RBAC transversal |

**Total de restricciones inventariadas: 38**

---

### Notas de verificación (Paso 5 de la skill)

- **Conteo total:** 38 restricciones (≥ 30 requerido). ✅
- **Trazabilidad de IDs:** todos los NFR (001-014), REG (001-008) y OPS (001-011) presentes en `01-requirements.md` están incluidos en el inventario. De los IDs citados en `07-traceability-matrix.md`, los NFR (001, 002, 005, 008, 011), REG (001, 002, 003, 005, 006) y OPS (001, 002, 004, 005, 007, 010) referenciados aparecen todos en las Secciones 1-3. En la Sección 4, la matriz también cita FR-001, FR-005, FR-017 y FR-018, que se excluyeron deliberadamente del inventario de impacto arquitectónico: FR-001 (búsqueda) y FR-005 (cálculo de precio) ya están cubiertos por NFR-001/ADR-003 y por el contrato `calculatePrice` respectivamente sin introducir una decisión arquitectónica adicional; FR-017/FR-018 (registro/login) son la base funcional de la restricción de acceso ya capturada de forma más general en FR-019 (RBAC).
- **Métodos de verificación:** todos definidos. FR-007/008/009 citan el test literal de `07-traceability-matrix.md`; FR-016 y FR-019 no tenían test en la fuente original y se les asignó un método propuesto en la revisión de cumplimiento del 2026-07-24 (`docs/compliance/001_fr_verification_methods_fn_prompt.md`), marcado explícitamente como tal para no aparentar que proviene de las fuentes.
- **Asunciones:** documentadas en la Sección 5 con justificación, sin mezclarse con las restricciones de las Secciones 1-4.
- **Dato inventado:** ninguno; todo valor cuantitativo citado (SLO, umbral, %, tiempo) proviene literalmente de las fuentes indicadas.
- **Advertencia heredada del Gate de Validación (`08-validation-gate.md`):** el resultado del gate es ✅ GO (no condicional, sin gaps abiertos documentados), por lo que no aplica ninguna advertencia adicional sobre secciones incompletas del inventario.
