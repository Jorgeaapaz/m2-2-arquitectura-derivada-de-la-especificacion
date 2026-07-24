# ADR-011 · CI/CD y estrategia de despliegue: pipeline con gate manual + blue-green en Kubernetes

## Estado
Aceptada · 2026-07-24

## Contexto

OPS-001 exige que todo merge a `main` dispare un pipeline de CI (lint, tests unitarios, tests de integración, build, deploy a staging) en ≤10 minutos. OPS-002 exige que el deploy a producción sea manual (aprobación de tech lead) con rollback automatizado si el health check falla en los primeros 5 minutos. OPS-003 exige deploys blue-green con zero downtime. NFR-007 exige escalado horizontal sin downtime — restricción que la estrategia de despliegue debe respetar además de la de escalado en sí (ya cubierta en ADR-001/ADR-004).

Estas tres restricciones operativas ya están detalladas en `03-specs/spec-operativa.md` §1 con el pipeline YAML completo (GitHub Actions + `kubectl rollout status`/`kubectl rollout undo`) — este ADR consolida esa decisión como parte formal del conjunto de arquitectura, en vez de dejarla dispersa solo en la spec operativa.

> 💡 **NOTA · V10** — Este es el ADR de cierre del proceso: recoge cómo se despliega, con qué garantías y con qué salvaguarda humana, todo lo que los ADR-001 a ADR-010 decidieron construir. Sin una estrategia de despliegue coherente con la granularidad (ADR-001) y la persistencia (ADR-004), el resto de decisiones quedarían en el papel.

## Decisión

- **Pipeline de CI** (GitHub Actions, heredado de la tabla de infraestructura de la fase de spec): `lint` → `typecheck` → `test:unit` (cobertura > 80%) → `test:integration` → `build` (Docker) → `push` a registry, con `timeout-minutes: 10` como límite duro (OPS-001).
- **Deploy a staging**: automático tras el build exitoso, con `kubectl rollout status` verificando el despliegue.
- **Deploy a producción**: requiere aprobación manual vía el `environment: production` de GitHub Actions (tech lead, OPS-002); ejecuta un **blue-green deploy** en Kubernetes (dos entornos completos, conmutación de tráfico tras health check de 5 minutos, OPS-003); si el health check falla, `kubectl rollout undo` automático (OPS-002).
- **Autoescalado horizontal (HPA)** sobre el `Deployment` de producción, consistente con NFR-005/NFR-007 (ADR-001) — el mismo pipeline de despliegue no debe interferir con el autoescalado ya en curso.

## Consecuencias

### Positivas
- El gate manual de aprobación reduce el riesgo de desplegar cambios no revisados a producción, especialmente relevante dado que el mismo desplegable contiene los 7 bounded contexts (ADR-001) — un fallo en el pipeline protege a todo el sistema, no solo a un módulo.
- El blue-green deploy con rollback automático cumple literalmente OPS-003 (zero downtime) sin depender de que el equipo reaccione manualmente ante un despliegue fallido.
- Reutilizar el pipeline YAML ya especificado en la fase de spec evita reinventar una decisión ya tomada, cumpliendo el principio de esta skill de no reescribir sin aportar nada nuevo.

### Negativas (trade-offs aceptados)
- El blue-green deploy duplica temporalmente los recursos de cómputo durante cada despliegue a producción (dos entornos completos activos simultáneamente) — coste adicional recurrente en cada release, no cuantificado en las fuentes pero relevante frente al presupuesto asumido (A-002).
- El gate manual de aprobación introduce una dependencia humana (tech lead) en el camino crítico de cada release a producción — con un equipo de 5-8 developers (A-001), si el tech lead no está disponible, los despliegues a producción se bloquean.
- El límite de 10 minutos para el pipeline de CI (OPS-001) presiona a mantener la suite de tests eficiente a medida que el sistema crece — sin un mecanismo de paralelización de tests descrito en las fuentes más allá de lo que GitHub Actions ofrezca por defecto.

## Alternativas descartadas

### A · Rolling update simple, sin blue-green
**Por qué se descartó:** un rolling update reemplaza pods gradualmente, lo que puede causar una breve coexistencia de versiones antigua/nueva sirviendo tráfico simultáneamente — no garantiza el "zero downtime" exigido literalmente por OPS-003 de la misma forma que blue-green (conmutación de tráfico atómica tras verificación completa).

### B · Despliegue continuo sin aprobación manual a producción
**Por qué se descartó:** contradice explícitamente OPS-002 ("El deploy a producción SHALL ser manual (aprobación de tech lead)") — no es una preferencia de este ADR, es una restricción literal del inventario que no admite reinterpretación.

### C · Canary releases graduales (desplegar a un % creciente de tráfico)
**Por qué se descartó:** añade complejidad operativa (enrutamiento por porcentaje, métricas comparativas entre versiones) que un equipo de 5-8 developers (A-001) no puede sostener de forma sana en un MVP de 3 meses, y ninguna restricción del inventario exige esa granularidad de control de despliegue — OPS-003 pide "zero downtime", no "despliegue gradual".

## Re-evaluación
Revisar si el pipeline de CI se acerca sistemáticamente al límite de 10 minutos (OPS-001) a medida que crece la suite de tests, momento en el que sería necesario paralelizar tests o revisar qué se ejecuta en cada etapa. Revisar también si la dependencia del gate manual de un único tech lead se vuelve un cuello de botella real (medible por tiempo de espera entre "listo para producción" y "desplegado"), señal de que el gate debería ampliarse a más de una persona aprobadora.

## Referencias
- Arquitectura: `03-arquitectura.md` (sección 3, sección 7 — filas OPS-001, OPS-002, OPS-003, NFR-007)
- ADRs relacionados: ADR-001 (granularidad), ADR-004 (persistencia), ADR-009 (seguridad y observabilidad)

---
