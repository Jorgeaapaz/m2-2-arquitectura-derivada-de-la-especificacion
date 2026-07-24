# ADR-010 · Backup y Disaster Recovery

## Estado
Aceptada · 2026-07-24

## Contexto

OPS-007 exige backups de base de datos horarios (incremental) y diarios (completo), con retención de 30 días. OPS-008 exige que el sistema pueda restaurarse desde backup en un entorno limpio en menos de 30 minutos (RTO). OPS-009 exige un simulacro de disaster recovery cada trimestre, documentando el resultado. NFR-009 (RTO < 30 minutos) y NFR-010 (RPO < 5 minutos) son las restricciones cuantificadas que estas prácticas operativas deben satisfacer, ya heredadas y decididas a nivel de base de datos en ADR-004.

`03-specs/spec-comportamental.md` §4 ya razona explícitamente por qué un solo datacenter con réplica es suficiente frente a NFR-008 (99.5%), evitando así la necesidad de multi-región activo-activo — este ADR no reabre esa decisión, solo la instrumenta operativamente.

> 💡 **NOTA · V1** — El RTO y el RPO no son aspiraciones: son números que ya limitan qué estrategia de backup es aceptable. Un backup solo diario, sin WAL continuo, no puede cumplir un RPO de 5 minutos por definición — no es una cuestión de cuidado en la implementación, es matemáticamente imposible.

## Decisión

- **Backups incrementales**: WAL archiving continuo + `pg_basebackup` horario, retención 7 días (nivel operativo, heredado de `03-specs/spec-operativa.md` §4).
- **Backups completos**: `pg_dump` comprimido diario a las 03:00 UTC, subido a un bucket S3 dedicado (`hotelreserva-backups`), retención 30 días (OPS-007).
- **Simulacro de DR trimestral** (OPS-009): entorno aislado reproducible en un namespace de Kubernetes dedicado (`dr-test`), siguiendo el procedimiento ya documentado en `03-specs/spec-operativa.md` §4 (restaurar desde el último backup completo, verificar integridad por checksums, ejecutar smoke tests, medir el tiempo total, documentar resultado).
- **Runbook de restauración** (`runbook-db-unreachable.md`, heredado de la fase de spec) es el procedimiento operativo que un SRE sigue para cumplir el RTO de 30 minutos (NFR-009/OPS-008) ante un fallo real, no solo en el simulacro trimestral.

## Consecuencias

### Positivas
- El WAL archiving continuo cumple NFR-010 (RPO < 5 minutos) por construcción — la pérdida máxima de datos está acotada por la frecuencia de envío de segmentos WAL, no por la frecuencia de un backup completo.
- El simulacro trimestral obligatorio convierte el RTO de 30 minutos en un número verificado empíricamente, no una aspiración de diseño nunca probada.
- Reutilizar el runbook ya existente de la fase de spec evita duplicar procedimientos operativos entre la fase de spec y esta arquitectura.

### Negativas (trade-offs aceptados)
- La retención de 30 días para backups completos y 7 días para incrementales significa que una corrupción de datos detectada tardíamente (más de 30 días después) no es recuperable desde backup — riesgo aceptado, sin evidencia en las fuentes de un requisito de retención más largo.
- El simulacro trimestral consume tiempo de ingeniería (SRE + equipo de desarrollo) cada trimestre — con un equipo de 1 SRE (A-001), esto representa una carga operativa no trivial frente a otras prioridades.
- El entorno `dr-test` en Kubernetes replica la infraestructura de producción a un coste adicional durante cada simulacro — no cuantificado en las fuentes, pero relevante frente al presupuesto asumido (A-002).

## Alternativas descartadas

### A · Backups solo diarios, sin incremental
**Por qué se descartó:** no puede cumplir NFR-010 (RPO < 5 minutos) — la pérdida máxima de datos ante un fallo justo antes del siguiente backup diario sería de hasta 24 horas, muy por encima del objetivo.

### B · Replicación síncrona multi-región (activo-activo)
**Por qué se descartó:** ya razonado explícitamente en la spec comportamental de la fase de spec: NFR-008 (99.5%, ≤3.6h downtime/mes) no exige esa complejidad; sería sobreingeniería frente al SLO real, con un coste de infraestructura y latencia de escritura (consenso entre regiones) no justificado por ninguna restricción del inventario.

### C · Snapshot manual sin automatización
**Por qué se descartó:** no es repetible ni auditable de forma consistente, incompatible con la exigencia de OPS-009 de documentar el resultado de un simulacro trimestral de forma sistemática, y con el propio RTO de 30 minutos (OPS-008), que requiere un procedimiento automatizado y ensayado, no una tarea manual ad-hoc.

## Re-evaluación
Revisar si algún simulacro trimestral (OPS-009) no logra cumplir el RTO de 30 minutos de forma medida — señal de que la estrategia de backup o el runbook necesitan ajuste antes del siguiente incidente real. Revisar también si el volumen de datos crece lo suficiente como para que `pg_dump` diario deje de completarse en la ventana operativa esperada.

## Referencias
- Arquitectura: `03-arquitectura.md` (sección 7 — filas OPS-007, OPS-008, OPS-009, sección 3)
- ADRs relacionados: ADR-004 (persistencia, RTO/RPO a nivel de base de datos), ADR-009 (seguridad y observabilidad, runbooks)

---
