---
id: m22-arquitectura-derivada-v1
version: 1.0
language: es
sections:
  constraints_inventory:
    title: "Inventario de restricciones"
    weight: 0.15
    source: repo
  bounded_contexts:
    title: "Mapa de bounded contexts"
    weight: 0.15
    source: repo
  architecture_document:
    title: "Documento de arquitectura"
    weight: 0.25
    source: repo
  adrs:
    title: "ADRs"
    weight: 0.35
    source: repo
  quality_and_coherence:
    title: "Calidad y coherencia general"
    weight: 0.10
    source: repo
rules:
  round: integer
---

# Rúbrica · M2.2 Arquitectura Derivada (HotelReserva)

> Evalúa el trabajo "Arquitectura derivada para HotelReserva" del bloque de Arquitectura. Los pesos siguen la rúbrica del enunciado (15/15/25/35/10). Sin nota mínima.

---

## Reglas generales

- **Notas enteras** (0-10), sin decimales.
- **Sin nota mínima**.
- **Cada check vale 1 punto**.
- **Tres niveles** por sección (Base / Notable / Excepcional).
- **La trazabilidad manda**: una decisión arquitectónica sin restricción que la motive es una decisión arbitraria y NO suma.
- **No copiar del ejemplo OMS**: si el inventario o los ADRs son idénticos a los del OMS, el trabajo está reprobado (no es HotelReserva).

---

## Ejes y pesos (espejo del enunciado)

| Eje | Peso | Conversión enunciado |
|---|---|---|
| **Inventario de restricciones** | 15% | 15 pts |
| **Mapa de bounded contexts** | 15% | 15 pts |
| **Documento de arquitectura** | 25% | 25 pts |
| **ADRs** | 35% | 35 pts |
| **Calidad y coherencia** | 10% | 10 pts |

**Nota final** = `0.15 × NotaInv + 0.15 × NotaBC + 0.25 × NotaArq + 0.35 × NotaADR + 0.10 × NotaCal`

---

<!-- section: constraints_inventory -->

## Inventario de restricciones (15%)

### Base — 1 pt cada uno (máx 5)
- [ ] `inv_doc_canonico` — Documento `01-inventario-restricciones.md` existe y sigue la plantilla canónica del enunciado.
- [ ] `inv_min_30_restricciones` — ≥ 30 restricciones inventariadas (por debajo de 20 = casi seguro hay olvidos).
- [ ] `inv_categorias_obligatorias` — Categorías obligatorias presentes: Rendimiento, Escalabilidad, Disponibilidad, Seguridad, Mantenibilidad.
- [ ] `inv_categoria_operativa` — Categoría "Restricciones operativas" cubre OPS-XXX de la spec previa.
- [ ] `inv_categoria_regulatoria` — Categoría "Restricciones regulatorias" cubre GDPR + PCI DSS + WCAG (REG-001 a REG-008).

### Notable — 1 pt cada uno (máx 3)
- [ ] `inv_ids_trazables` — Cada restricción con ID único trazable a la spec original (NFR-XXX, OPS-XXX, REG-XXX, FR-XXX).
- [ ] `inv_metodo_verificacion` — Cada restricción con método de verificación explícito (load test, audit log, automated check, etc.).
- [ ] `inv_tabla_resumen_conteos` — Tabla resumen final con conteo por categoría.

### Excepcional — 1 pt cada uno (máx 2)
- [ ] `inv_asunciones_explicitas` — Asunciones implícitas documentadas como tales (tamaño de equipo 5-8, presupuesto 300-500€/mes, geografía, multiplicador de pico) — no asumidas en silencio.
- [ ] `inv_fr_impacto_arquitectonico` — Restricciones funcionales con impacto arquitectónico identificadas (FR-007 atomicidad reserva+pago, FR-008 email asíncrono, FR-009 cancelación + reembolso).

**Total máximo: 10 pts**

---

<!-- section: bounded_contexts -->

## Mapa de bounded contexts (15%)

### Base — 1 pt cada uno (máx 5)
- [ ] `bc_doc_con_vista_general` — Documento `02-bounded-contexts.md` con vista general (diagrama ASCII o textual).
- [ ] `bc_entre_5_y_8` — Entre 5 y 8 bounded contexts (más = sobreingeniería para MVP de 3 meses).
- [ ] `bc_responsabilidad_clara` — Cada contexto con responsabilidad en una frase clara.
- [ ] `bc_aggregate_root` — Cada contexto con su aggregate root identificado.
- [ ] `bc_contextos_minimos` — Catalog, Reservations y Payments aparecen como contextos (mínimo razonable del dominio).

### Notable — 1 pt cada uno (máx 3)
- [ ] `bc_decision_availability` — Decisión justificada sobre Availability: si es contexto propio o vive dentro de Catalog/Reservations, con argumento (perfil de carga, criticidad).
- [ ] `bc_eventos_publicados_consumidos` — Eventos publicados/consumidos por cada contexto (ReservationConfirmed, PaymentSucceeded, RoomBlocked, etc.).
- [ ] `bc_context_map_tipos` — Context Map explícito con tipo de relación por arista (síncrona / evento / ACL / shared kernel).

### Excepcional — 1 pt cada uno (máx 2)
- [ ] `bc_hotel_habitacion_distinto` — Diferenciación de qué significa "Hotel" y "Habitación" en cada contexto (Catalog vs Reservations vs HotelManagement) — exactamente lo que el V6 enseña.
- [ ] `bc_mapeo_a_modulos` — Mapeo a módulos del monolito previsto, anticipando ADR-001 (granularidad).

**Total máximo: 10 pts**

---

<!-- section: architecture_document -->

## Documento de arquitectura (25%)

### Base — 1 pt cada uno (máx 5)
- [ ] `arq_doc_8_secciones` — Documento `03-arquitectura.md` con la estructura mínima del enunciado (8 secciones).
- [ ] `arq_resumen_ejecutivo` — Resumen ejecutivo con tabla "Aspecto → Decisión → ADR".
- [ ] `arq_diagrama_componentes` — Diagrama de componentes (vista lógica) consistente con los bounded contexts.
- [ ] `arq_diagrama_completo` — Diagrama incluye CDN/SPA, API Gateway, Monolito modular, Event bus + outbox, PostgreSQL multi-AZ, Redis, Stripe, servicio de email.
- [ ] `arq_estructura_codigo` — Estructura de código propuesta (árbol de carpetas) que refleja la arquitectura.

### Notable — 1 pt cada uno (máx 3)
- [ ] `arq_vista_comunicacion` — Vista de comunicación entre módulos con al menos 3 flujos clave (crear reserva, confirmar pago, cancelación) — síncronos vs asíncronos.
- [ ] `arq_vista_capas_hexagonal` — Vista de capas hexagonales por módulo (dominio / aplicación / adapters in / adapters out).
- [ ] `arq_vista_despliegue` — Vista de despliegue con regiones, AZs, autoescalado, RTO/RPO.

### Excepcional — 1 pt cada uno (máx 2)
- [ ] `arq_matriz_trazabilidad_100` — Matriz de trazabilidad restricción ↔ decisión que cubre el 100% de las restricciones del entregable 1 — sin huérfanas, sin componentes huérfanos.
- [ ] `arq_vistas_no_incluidas` — Sección "Vistas no incluidas" listada explícitamente (deuda transparente, no oculta).

**Total máximo: 10 pts**

---

<!-- section: adrs -->

## ADRs (35%)

### Base — 1 pt cada uno (máx 4)
- [ ] `adr_entre_8_y_12` — Carpeta `adrs-arquitectura/` con entre 8 y 12 ADRs (menos = incompleto; más = sobreingeniería).
- [ ] `adr_plantilla_canonica` — Cada ADR sigue exactamente la plantilla canónica (Estado+fecha, Contexto, Decisión, Consecuencias +/-, Alternativas, Re-evaluación, Referencias).
- [ ] `adr_obligatorios_presentes` — ADRs obligatorios presentes: Granularidad, Patrón interno (hexagonal), Comunicación, Persistencia, Disponibilidad+caché, Pago (Stripe), Audit+GDPR, Frontend.
- [ ] `adr_compatibles_con_spec` — Compatibilidad con los 3 ADRs previos de la fase de spec (BD, Payment Gateway, Caché) — referenciados o renumerados, no contradichos.

### Notable — 1 pt cada uno (máx 3)
- [ ] `adr_cita_ids_concretos` — Cada ADR cita IDs específicos del inventario en el Contexto (NFR-XXX, REG-XXX, FR-XXX) — no opiniones genéricas.
- [ ] `adr_min_3_alternativas` — Cada ADR con ≥ 3 alternativas descartadas y razón concreta (número, restricción, no "lo descartamos porque sí").
- [ ] `adr_consecuencias_honestas` — Cada ADR con consecuencias negativas honestas (mínimo 2 por ADR, idealmente 4-6 como en el ejemplo OMS).

### Excepcional — 1 pt cada uno (máx 3)
- [ ] `adr_availability_cache` — ADR específico de Availability + caché justificado por NFR-001 (búsqueda < 500ms) y FR-001, con política de invalidación explícita y consistencia eventual aceptada con cota temporal.
- [ ] `adr_trigger_reevaluacion_accionable` — Trigger de re-evaluación accionable en cada ADR ("cuando equipo > 25 personas", "cuando latencia p95 > 700ms") — no "se revisará si toca".
- [ ] `adr_comentario_pedagogico` — Comentario pedagógico al final de cada ADR que conecta con un vídeo concreto del bloque (V1-V10).

**Total máximo: 10 pts**

---

<!-- section: quality_and_coherence -->

## Calidad y coherencia general (10%)

### Base — 1 pt cada uno (máx 5)
- [ ] `cal_escritura_clara` — Escritura clara, sin ambigüedad (criterio V6 aplicado al texto del propio entregable).
- [ ] `cal_coherencia_spec` — Coherencia con la spec del bloque anterior (no contradice FRs/NFRs/REGs ya definidos).
- [ ] `cal_sin_contradicciones_adr` — Sin contradicciones entre ADRs (revisable: si ADR-003 dice "comunicación síncrona", ADR-009 no puede asumir eventos para lo mismo).
- [ ] `cal_sin_cajas_huerfanas` — Sin "cajas sin justificación" en el diagrama (no aparece Kafka, Elasticsearch o Mongo solo porque quedan bien).
- [ ] `cal_sin_adr_implementacion` — Sin "ADRs sobre detalles de implementación" (nombres de variable, versión exacta de librería — eso no es ADR).

### Notable — 1 pt cada uno (máx 3)
- [ ] `cal_detalle_comparable_oms` — Estilo de detalle comparable al ejemplo OMS (no más superficial).
- [ ] `cal_honestidad_comparable_oms` — Honestidad sobre consecuencias negativas comparable al ejemplo OMS (no solo positivas).
- [ ] `cal_asunciones_consistentes` — Asunciones documentadas se mantienen consistentes en todos los entregables (mismo tamaño de equipo, mismo presupuesto a lo largo del trabajo).

### Excepcional — 1 pt cada uno (máx 2)
- [ ] `cal_revision_cruzada` — Revisión cruzada entregada (`04-revision-cruzada.md`) con compañero distinto al autor, los 4 pasos del V10 ejecutados, y cambios derivados aplicados.
- [ ] `cal_diferencias_oms_hotel` — El trabajo explicita las diferencias entre OMS y HotelReserva que llevan a decisiones distintas — demuestra que no se ha copiado.

**Total máximo: 10 pts**

---

## Antipatrones específicos que penalizan

- **Inventario que copia el de OMS**: distinto sistema → distintas restricciones. Calcado = suspenso de oficio en esta sección.
- **ADR con "consecuencias positivas" solamente** = marketing. Cada ADR debe doler un poco.
- **"Alternativas descartadas porque sí"** = la alternativa no se descartó, se ignoró.
- **Mezclar restricciones con decisiones**: "Usar Redis para cachear" NO es restricción; NFR-001 (latencia < 500ms) sí lo es.
- **Más de 10 bounded contexts**: sobreingeniería pura para 3 meses de MVP.
- **No identificar Availability** como concepto de primera clase: el sistema se quema en producción y el alumno demuestra que no entendió el V6.
- **Re-evaluación vacía** ("se revisará si toca"): no vale, tiene que ser accionable con números o eventos concretos.
