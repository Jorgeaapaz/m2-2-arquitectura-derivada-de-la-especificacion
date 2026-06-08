# Trabajo del bloque · Arquitectura derivada para HotelReserva

> **Bloque:** Arquitectura derivada (Vídeos 1–10)
> **Sistema objetivo:** HotelReserva (continuación del módulo de Requisitos y Especificación)
> **Modalidad:** trabajo individual, entregable final del bloque
> **Plazo orientativo:** 5–10 horas de trabajo distribuidas a lo largo del bloque
> **Referencia:** ejemplo completo del proyecto OMS (entregado por el equipo docente)

---

## Qué tienes que producir

Aplicar el proceso de derivación arquitectónica del Vídeo 2 sobre la especificación de **HotelReserva** que ya completaste en el bloque anterior, y entregar **cuatro artefactos**:

| # | Entregable | Vídeo del bloque que lo justifica |
|---|------------|-----------------------------------|
| 1 | Inventario de restricciones arquitectónicas | V1, V2 |
| 2 | Mapa de bounded contexts | V6 |
| 3 | Documento de arquitectura con diagrama de componentes | V3, V4, V5, V7 |
| 4 | Conjunto de ADRs (8–10) justificando cada decisión clave | V1, V2, V10 |
| (5) | Revisión cruzada con checklist firmado | V10 |

**Lo que tienes ya:**

- `01-requirements.md` — FRs, NFRs, REGs, OPS de HotelReserva
- `02-acceptance-criteria.md` — escenarios BDD + EARS
- `03-specs/` — especificaciones funcional, estructural, comportamental, operativa
- `04-contracts.ts` — contratos de las operaciones críticas
- `05-adrs/` — 3 ADRs de la fase de spec (BD, payment gateway, caché)
- `06-resilience-spec.yaml` — patrones de resiliencia
- `07-traceability-matrix.md` — matriz que conecta requisitos con derivados
- `08-validation-gate.md` — checklist de "spec ready"

**Lo que tienes como referencia:**

El ejemplo completo del proyecto OMS, en la carpeta del docente, como modelo de cómo se ven los entregables terminados. **No lo copies**: tu sistema (HotelReserva) tiene restricciones distintas y derivará decisiones distintas.

---

## Resumen del sistema HotelReserva (recordatorio)

| Aspecto | Valor de tu spec |
|---------|------------------|
| Dominio | Plataforma de reservas de hoteles online |
| Stakeholders | Viajero, Propietario, Soporte, PO, Tech Lead, Compliance, SRE |
| Escala normal | 10.000 usuarios concurrentes, 1.000 reservas/día |
| Pico previsto | (a inferir de tu spec — vacaciones, fines de semana largos) |
| Equipo | (no especificado en la spec — asunción que debes hacer y documentar) |
| Time-to-market | MVP en 3 meses |
| Stack base | TypeScript, Node.js, PostgreSQL, Redis |
| Pago | Stripe (decidido en `05-adrs/ADR-002-payment-gateway.md`) |

Tu trabajo arquitectónico **no contradice** lo que ya decidiste en la fase de spec, sino que lo extiende y consolida en una arquitectura completa justificada.

---

# ENTREGABLE 1 · Inventario de restricciones arquitectónicas

> 📹 **Repaso · V1, V2** — Antes de tomar UNA decisión arquitectónica, hay que tener todas las restricciones encima de la mesa. Cada decisión que tomes debe poder trazarse a una restricción de este inventario; si no, esa decisión es arbitraria.

## Qué incluir

Debes producir un único documento (`01-inventario-restricciones.md`) que clasifique TODAS las restricciones de tu spec en las siguientes categorías:

### Plantilla del documento

```markdown
# 01 · Inventario de restricciones arquitectónicas — HotelReserva

> Entregable 1 — Aplicación del Vídeo 2.
> Input: SRS de HotelReserva. Output: restricciones que mandan sobre la arquitectura.

## 1 · Quality Attributes y NFRs cuantificados

### Rendimiento
| ID | Requisito | Condición de carga | Verificación |
| ... |

### Escalabilidad
| ID | Requisito | Verificación |
| ... |

### Disponibilidad
| ID | Requisito | Verificación |
| ... |

### Seguridad
| ID | Requisito | Verificación |
| ... |

### Mantenibilidad / observabilidad
| ID | Requisito | Verificación |
| ... |

## 2 · Restricciones operativas
| ID | Restricción | Implicación arquitectónica esperada |
| ... |

## 3 · Restricciones regulatorias
| ID | Regulación | Requisito técnico derivado |
| ... |

## 4 · Restricciones funcionales con impacto arquitectónico
| ID | Requisito funcional | Impacto arquitectónico |
| ... |

## 5 · Asunciones explícitas
- A-001 — ...
- A-002 — ...

## Resumen ejecutivo
| Categoría | Nº | Decisiones que tienden a generar |
| ... |

**Total de restricciones inventariadas: N**
```

## Pistas específicas para HotelReserva

Mira tu `01-requirements.md` y repasa qué restricciones caen en cada categoría:

- **Rendimiento** → NFR-001 a NFR-004 son tu punto de partida.
- **Escalabilidad** → NFR-005 a NFR-007 (10K usuarios concurrentes, 1K reservas/día).
- **Disponibilidad** → NFR-008 a NFR-010 (99.5%, RTO 30 min, RPO 5 min).
- **Seguridad** → NFR-011 a NFR-014.
- **Operativas** → OPS-001 a OPS-011.
- **Regulatorias** → REG-001 a REG-008 (GDPR + PCI DSS + WCAG).
- **Funcionales con impacto** → FR-007 (reserva + pago atómicos), FR-008 (email asíncrono), FR-009 (cancelación con reembolso). Pregúntate cuáles introducen acoplamientos, asincronía o picos de carga.

## Asunciones que tu spec NO documenta y debes explicitar

Tu spec deja varias cosas sin definir. Antes de derivar la arquitectura, hazlas explícitas como asunciones (categoría "Asunciones explícitas"):

- **Tamaño del equipo** — ¿2 personas? ¿8? ¿20? Esto manda mucho. Asunción razonable: **5–8 developers + 1 SRE** dado el alcance MVP en 3 meses.
- **Presupuesto de infraestructura** — ¿200 €/mes? ¿2.000 €/mes? Asume un rango y documéntalo. Razonable para un MVP: **300–500 €/mes**.
- **Geografía de los usuarios** — la spec no lo dice. ¿Solo España? ¿Europa? Para GDPR y elección de regiones esto importa.
- **Pico de Black Friday / vacaciones** — ¿qué multiplicador sobre la carga normal esperas? Para HotelReserva, los picos de búsquedas son altos (planificación de vacaciones).

## Criterio de éxito del entregable

- [ ] **≥ 30 restricciones** inventariadas (por debajo de 20, casi seguro te dejas cosas)
- [ ] Cada restricción tiene **ID único trazable** (NFR-XXX, OPS-XXX, REG-XXX, FR-XXX)
- [ ] Cada restricción tiene **método de verificación**
- [ ] Las **asunciones implícitas** de la spec se documentan explícitamente
- [ ] La tabla resumen muestra **conteo por categoría**

---

# ENTREGABLE 2 · Mapa de bounded contexts

> 📹 **Repaso · V6** — Antes de decidir granularidad o patrón interno, hay que saber cuántos modelos de dominio coherentes tenemos. Un bounded context puede acabar siendo un módulo dentro del monolito hoy y un servicio independiente mañana — pero la decisión de qué constituye un contexto debe ser estable.

## Qué incluir

Documento `02-bounded-contexts.md` que descomponga el dominio de HotelReserva en zonas coherentes con sus relaciones explícitas.

### Plantilla del documento

```markdown
# 02 · Mapa de Bounded Contexts — HotelReserva

## Vista general
[Diagrama ASCII o textual mostrando los contextos y sus relaciones]

## Cada contexto en detalle

### 1 · <NombreContexto>

**Responsabilidad:** [una frase clara]

**Entidades / Value Objects principales:**
| Tipo | Nombre | Notas |
| ... |

**Eventos publicados:**
- EventoX(...)
- EventoY(...)

**Eventos a los que reacciona:**
- ...

**Dependencias hacia otros contextos:** [síncronas / asíncronas / por evento]

> 💡 NOTA · V6 — [pequeño comentario relacionando con el vídeo]

### 2 · <NombreContexto>
...

## Relaciones entre contextos (Context Map)
| De → A | Tipo de relación | Mecanismo concreto |
| ... |

## Mapeo a módulos del monolito
| Bounded Context | Módulo | Esquema BD |
| ... |
```

## Pistas específicas para HotelReserva

Identifica los bounded contexts. Una propuesta razonable (no la única):

1. **Catalog** — hoteles y tipos de habitación (lo que el viajero busca).
2. **Availability** — disponibilidad de habitaciones por fechas (cálculo crítico).
3. **Reservations** — reservas, estados, cancelaciones — núcleo del dominio.
4. **Payments** — Stripe + pagos (ACL).
5. **Notifications** — emails de confirmación, cancelación, recordatorios.
6. **IAM** — usuarios, autenticación, roles VIAJERO / PROPIETARIO / SOPORTE.
7. **HotelManagement** — gestión por parte del propietario (dashboard, fechas bloqueadas).

**Atención:** considera si **Availability** debe ser un bounded context aparte de **Catalog** y **Reservations**, o si vive dentro de uno de ellos. Argumenta tu decisión: el cálculo de disponibilidad es crítico (FR-001) y tiene un perfil de carga muy distinto al resto.

### Preguntas clave que debe responder tu mapa

1. ¿Qué significa "Hotel" en cada contexto? ¿Es lo mismo en Catalog que en HotelManagement?
2. ¿Qué significa "Habitación"? ¿Tiene los mismos atributos en Availability que en Reservations?
3. ¿Cómo se referencia un hotel desde Reservations? (por ID, por snapshot, por objeto completo)
4. ¿Quién publica `ReservationConfirmed` y quién reacciona?
5. ¿Las cancelaciones son síncronas (FR-009 dice "procesar reembolso") o asíncronas (Stripe puede tardar)?
6. ¿Soporte (FR-015, FR-016) es un bounded context aparte o vive dentro de Reservations con una vista privilegiada?

## Criterio de éxito del entregable

- [ ] Entre **5 y 8 bounded contexts** (menos = poco granular; más = sobreingeniería para 3 meses de MVP)
- [ ] Cada contexto con su **aggregate root** identificado
- [ ] Cada contexto con sus **eventos** publicados y consumidos
- [ ] **Context Map** explícito con tipo de relación por arista (síncrona, evento, ACL, shared kernel)
- [ ] Decisión justificada sobre **Availability**: contexto propio o parte de otro
- [ ] Mapeo a **módulos** previsto (vinculará con ADR-001)

---

# ENTREGABLE 3 · Documento de arquitectura

> 📹 **Repaso · V3, V4, V5, V7** — Aquí derivas la arquitectura concreta a partir de los entregables 1 y 2. Cada caja del diagrama y cada flecha tiene detrás un ADR con su trazabilidad a una restricción concreta.

## Qué incluir

Documento `03-arquitectura.md` que recoja:

### Estructura mínima

```markdown
# 03 · Documento de Arquitectura — HotelReserva

## 1 · Resumen ejecutivo
| Aspecto | Decisión | ADR |
| Granularidad | ¿? | ADR-001 |
| Patrón interno | ¿? | ADR-002 |
| Comunicación | ¿? | ADR-003 |
| ...

## 2 · Diagrama de componentes (vista lógica)
[Diagrama ASCII como en el ejemplo OMS]

## 3 · Vista de despliegue
[Cómo se despliega: regiones, AZs, autoescalado]

## 4 · Estructura de código (proyecto)
[Árbol de carpetas que refleje la arquitectura]

## 5 · Vista de comunicación entre módulos
[Flujos síncronos y asíncronos clave: crear reserva, confirmar pago, cancelación]

## 6 · Vista de capas (cada módulo)
[Cómo se ven las capas hexagonales dentro de un módulo]

## 7 · Decisiones operativas
[Pipeline, observabilidad, seguridad operativa, backup/DR]

## 8 · Trazabilidad: matriz restricción ↔ decisión
| Restricción | Decisión que la cumple | ADR |
| ... |

## 9 · Vistas no incluidas en este entregable
[Lo que quede para módulos posteriores]
```

## Pistas específicas para HotelReserva

### Sobre granularidad (ADR-001)

Aplica las **cinco preguntas del Vídeo 3** sobre tu spec:

1. ¿Cuántos developers en los próximos 2 años? — depende de tu asunción
2. ¿Hay módulos con cargas muy distintas? — **sí**: la búsqueda + cálculo de disponibilidad es órdenes de magnitud más caliente que el resto. Esto es información clave.
3. ¿Restricciones de release diferenciadas? — Payments tiene PCI; el resto no.
4. ¿Plataforma operativa madura? — para un MVP de 3 meses, claramente no.
5. ¿SLA uniforme? — sí, NFR-008 dice 99.5% para todo el sistema.

**Pista fuerte:** para un MVP de 3 meses con equipo pequeño, monolito modular es la elección casi forzada. Pero la pregunta 2 sobre cargas distintas merece ADR específico — ¿extraer search/availability más adelante? Documenta la opcionalidad.

### Sobre patrón interno (ADR-002)

¿Hexagonal sí o hexagonal no? Aplica las **cinco condiciones del Vídeo 5**:

1. ¿Lógica de negocio significativa? — sí (cálculo de disponibilidad, transiciones de reserva, política de cancelación)
2. ¿Múltiples canales de entrada? — HTTP + emails + posibles webhooks de Stripe = sí
3. ¿Sistema de larga vida? — el MVP es de 3 meses pero el sistema está pensado para crecer
4. ¿Cambio de proveedores? — Stripe está hoy, pero ADR-002 de tu fase previa ya menciona Adyen como alternativa
5. ¿Testabilidad alta? — NFR-MAINT-002 (cobertura del dominio) impone esto

### Sobre comunicación (ADR-003)

Identifica al menos:

- **Flujos síncronos críticos** — buscar disponibilidad, crear reserva (con reserva atómica de habitación), procesar pago
- **Flujos asíncronos** — enviar email de confirmación (FR-008, plazo amplio), generar factura, notificar al propietario
- **Webhooks de Stripe** — entran al sistema y deben tratarse como evento

### Sobre persistencia (ADR-004)

Tu spec ya tiene un `ADR-001-base-de-datos.md` de la fase anterior. **Reúsalo y profundiza** — ¿multi-AZ activo-pasivo? ¿Réplica de lectura para el dashboard del propietario (FR-014)? ¿Esquemas separados por bounded context?

### Sobre el cálculo de disponibilidad

**Ojo aquí.** El cálculo "¿esta habitación está libre del 12 al 15 de marzo?" es **el punto caliente del sistema**. Considera:

- ¿Va siempre a la BD relacional? → puede ser un cuello de botella en NFR-005 (10K concurrentes)
- ¿Usar índices de rangos de fechas en PostgreSQL? (extensión `btree_gist` con `tsrange`)
- ¿Caché de disponibilidad en Redis? → invalidación al confirmar/cancelar reservas
- ¿Materialización pre-calculada por hotel + mes?

Probablemente esto merezca **un ADR propio** sobre el modelo de disponibilidad y caché.

### Diagrama de componentes mínimo

Tu diagrama debe contemplar al menos:

- CDN para assets + SPA (si decides que el frontend va separado)
- API Gateway / Load Balancer
- Monolito modular con sus módulos
- Event bus interno (in-process) + outbox
- PostgreSQL multi-AZ
- Redis (caché de disponibilidad y catálogo)
- Stripe (externo)
- Servicio de email (SendGrid, SES o equivalente — la spec no lo concreta)

## Criterio de éxito del entregable

- [ ] Diagrama de componentes claro y consistente con los bounded contexts
- [ ] Estructura de código propuesta refleja la arquitectura
- [ ] **Matriz de trazabilidad** que cubre el 100% de las restricciones del entregable 1
- [ ] **Sin componentes huérfanos** (cada componente justificado por al menos una restricción)
- [ ] **Sin restricciones huérfanas** (cada restricción tiene al menos una decisión que la cumple)
- [ ] Compatibilidad con tus 3 ADRs de la fase anterior (BD, Payment Gateway, Caché)

---

# ENTREGABLE 4 · ADRs justificando cada decisión clave

> 📹 **Repaso · V1, V2, V10** — Cada ADR es la prueba de que la decisión está justificada. Sin ADRs, vuestra arquitectura es opinión. Con ADRs, es ingeniería.

## Qué incluir

Una carpeta `adrs-arquitectura/` con **8–10 ADRs** numerados, cada uno en un fichero markdown. Si quieres, integra los 3 ADRs que ya tienes de la fase de spec (BD, payment gateway, caché) renumerándolos para que el conjunto sea coherente.

### Plantilla canónica de ADR (sigue exactamente esta estructura)

```markdown
# ADR-XXX · [Título conciso de la decisión]

## Estado
[Propuesta | Aceptada | Supersedida por ADR-YYY] · YYYY-MM-DD

## Contexto
[Las restricciones, requisitos y circunstancias que motivan la decisión.
Cita IDs concretos: NFR-XXX, OPS-XXX, REG-XXX, FR-XXX. 2-4 párrafos.]

> 💡 NOTA · V[N] — [conexión con el vídeo del bloque que justifica el razonamiento]

## Decisión
[Qué se va a hacer. Específico, accionable.
La parte que un developer puede leer y empezar a implementar.]

## Consecuencias

### Positivas
- ...

### Negativas
- ...

## Alternativas descartadas

### A · [Alternativa 1]
**Por qué se descartó:**
- [Razón concreta con números o referencias a restricciones]

### B · [Alternativa 2]
...

## Re-evaluación
[Cuándo volver a mirar esta decisión. Qué cambio invalidaría la decisión.]

## Referencias
- Inventario: ...
- Bounded contexts: ...
- ADRs relacionados: ...

---

> 💡 NOTA PEDAGÓGICA — Vídeo [N]
> [Comentario que conecta esta decisión con conceptos del vídeo, ayudando al lector a ubicar el aprendizaje.]
```

## Lista mínima de ADRs que debes producir

> El número exacto depende de tu sistema, pero estos son los temas que casi seguro merecen ADR en HotelReserva. Marca los que apliquen.

### ADR obligatorios (8 mínimo)

| # | Tema | Por qué es necesario |
|---|------|----------------------|
| 1 | **Granularidad: monolito modular vs. microservicios** | Decisión central — V3 |
| 2 | **Patrón interno: hexagonal por módulo** | V4, V5 |
| 3 | **Comunicación entre módulos: síncrono + eventos + outbox** | V3, V6, V7 |
| 4 | **Persistencia: PostgreSQL multi-AZ + esquemas por módulo** | NFR-008, NFR-009, NFR-010, OPS-007 |
| 5 | **Cálculo y caché de disponibilidad** | NFR-001 (búsqueda < 500ms) + FR-001 |
| 6 | **Pago: Stripe con tokenización delegada** | REG-005, REG-006, REG-007 |
| 7 | **Audit log inmutable y workflow GDPR** | REG-001, REG-002, REG-003 |
| 8 | **Frontend SPA + CDN o SSR** | NFR-003 (carga < 2s en 4G) |

### ADRs adicionales recomendados (1–2)

| # | Tema | Cuándo aplica |
|---|------|---------------|
| 9 | **Estrategia de búsqueda (Elasticsearch, full-text PostgreSQL)** | Si tu interpretación de FR-001 lo justifica |
| 10 | **Webhooks de Stripe: idempotencia + reintentos** | Si decides documentarlo aparte del ADR-006 |
| 11 | **Estrategia de despliegue (rolling, blue-green) + ventanas** | Heredado de OPS-002, OPS-003 |
| 12 | **Notificaciones por email: SendGrid vs. SES** | Si quieres dejar la decisión justificada |

## Pistas específicas para HotelReserva por ADR

### ADR-001 · Granularidad

- Tu equipo es pequeño (asunción explicitada en el entregable 1)
- Time-to-market 3 meses (descarta plataforma compleja)
- NFR-005 (10K concurrentes) **NO** descarta monolito modular si va stateless
- **Conclusión esperable:** monolito modular con preparación para extraer search/availability

### ADR-005 · Disponibilidad

Este es el ADR más interesante de tu sistema, porque es el cuello de botella.

- Compara: query directa con `tsrange && tsrange` en PostgreSQL vs. caché Redis con clave compuesta `(hotelId, date)`
- Considera el ratio lectura/escritura: la spec dice 1.000 reservas/día (escritura) y miles de búsquedas/min (lectura) → caché es muy útil
- Política de invalidación: cada `ReservationConfirmed` o `ReservationCancelled` invalida claves específicas
- Aceptable consistencia eventual? **Sí** durante segundos, pero la confirmación final de la reserva debe ir contra la BD con lock pesimista o `INSERT ... WHERE NOT EXISTS` para evitar overbooking

### ADR-007 · GDPR + audit

Tu spec tiene REG-001 a REG-004 (GDPR completo). El reto es:

- Audit log inmutable (REG-003)
- Borrado en cascada en 30 días (REG-002) — **excepto** datos fiscales (facturas)
- Export de datos (REG-001)
- Consent versionado (REG-004)

Si miras el ADR-010 del ejemplo OMS, verás cómo se estructura. Adáptalo a HotelReserva.

## Criterio de éxito del entregable

Para cada ADR:

- [ ] Estado y fecha
- [ ] Contexto cita **IDs específicos** del entregable 1
- [ ] Decisión es **accionable** (un developer podría empezar a implementar)
- [ ] **Mínimo 3 alternativas descartadas** con razón concreta (no "lo descartamos porque sí")
- [ ] **Consecuencias negativas honestas** (si solo escribes positivas, es marketing)
- [ ] Trigger de **re-evaluación** definido
- [ ] **Comentario pedagógico** al final que conecte con un vídeo del bloque

Para el conjunto:

- [ ] Mínimo **8 ADRs**, máximo **12** (más que esto suele ser sobreingeniería)
- [ ] Cobertura del 100% de las **decisiones clave** del documento de arquitectura
- [ ] **Sin contradicciones** entre ADRs (revisa antes de entregar)
- [ ] Compatibilidad con los **3 ADRs previos** de la fase de spec

---

# ENTREGABLE OPCIONAL · Revisión cruzada

> 📹 **Repaso · V10, sección 5** — La revisión cruzada es lo que valida que el conjunto es coherente. Si el bloque incluye trabajo en pareja, es obligatoria; si no, opcional pero muy recomendable (revisión por pares).

## Qué incluir

Documento `04-revision-cruzada.md` con:

1. **Quién revisó** — al menos un compañero del máster que NO sea el autor
2. **Resultado de los 4 pasos del Vídeo 10:**
   - ¿El documento se entiende sin que el autor lo explique?
   - ¿Cada ADR está completo (contexto, decisión, alternativas, consecuencias, re-evaluación)?
   - ¿Cada restricción del entregable 1 tiene una decisión que la cumple?
   - ¿Hay contradicciones entre decisiones?
3. **Hallazgos cualitativos** — qué pidió cambiar el revisor, qué cambiaste, qué dejaste igual y por qué
4. **Aprobación final**

## Plantilla mínima

```markdown
# 04 · Revisión cruzada — HotelReserva

## Revisores
- [Nombre del autor] (autor)
- [Nombre del compañero] (revisor)

Fecha: YYYY-MM-DD

## Paso 1 · ¿Comprensible sin explicación?
[Veredicto del revisor + observaciones]

## Paso 2 · Checklist por ADR
| ADR | Contexto cita IDs | Decisión accionable | Consecuencias +/- | Alternativas razonadas | Re-evaluación |
| ... |

## Paso 3 · Cobertura restricción → decisión
[Tabla con todas las restricciones del entregable 1 y qué ADR/sección las cumple]

## Paso 4 · Búsqueda de contradicciones
[Análisis de potenciales contradicciones identificadas + resolución]

## Cambios derivados de la revisión
| # | Cambio solicitado | Estado |

## Aprobación
| Revisor | Decisión | Fecha |
```

---

# Cómo se evalúa este trabajo

Tu trabajo se evalúa sobre **100 puntos** según los siguientes criterios:

## Inventario de restricciones (15 pts)

- 5 pts — completitud (≥ 30 restricciones, todas las categorías cubiertas)
- 5 pts — trazabilidad (cada restricción con ID y método de verificación)
- 5 pts — asunciones documentadas explícitamente

## Mapa de bounded contexts (15 pts)

- 5 pts — descomposición razonable (5–8 contextos justificados)
- 5 pts — context map con tipos de relación correctos
- 5 pts — eventos publicados/consumidos identificados

## Documento de arquitectura (25 pts)

- 5 pts — diagrama de componentes consistente
- 5 pts — estructura de código que refleja la arquitectura
- 5 pts — vista de comunicación (flujos críticos)
- 5 pts — vista de capas hexagonales
- 5 pts — matriz de trazabilidad 100%

## ADRs (35 pts)

- 5 pts — número adecuado (8–12)
- 10 pts — estructura canónica respetada en cada ADR
- 5 pts — alternativas descartadas con razón concreta
- 5 pts — consecuencias negativas honestas
- 5 pts — coherencia entre ADRs (sin contradicciones)
- 5 pts — comentarios pedagógicos que conectan con vídeos del bloque

## Calidad general (10 pts)

- 5 pts — escritura clara, sin ambigüedad (V6 aplicado)
- 5 pts — coherencia con la spec del bloque anterior

---

# Mapa de retorno a los vídeos del bloque

Si te atascas en algún punto, este es el orden de retorno a las clases:

| Si tienes dudas sobre... | Vuelve al vídeo |
|--------------------------|-----------------|
| Por qué la arquitectura se deriva en lugar de inventarse | V1 |
| El proceso paso a paso de derivación | V2 |
| Si elegir monolito o microservicios | V3 |
| Por qué el dominio no debe importar Stripe ni Express | V4 |
| Qué son ports y adapters y cómo organizarlos | V5 |
| Bounded contexts, aggregates, eventos, value objects | V6 |
| Cómo evitar dependencias circulares entre módulos | V7 |
| Hexagonal aplicado a Node.js / Express | V8 |
| Hexagonal aplicado a Java / Spring Boot | V9 |
| Cómo se ve un proyecto integrado completo | V10 + ejemplo OMS |

---

# Errores comunes que verás (y debes evitar)

> Estos son los errores que el equipo docente ve repetirse cada año. Si tu entregable cae en alguno, te lo van a marcar.

## En el inventario

- **Mezclar restricciones con decisiones** — "Usar Redis para cachear" NO es una restricción; la restricción es NFR-001 (latencia). Redis es la decisión del ADR.
- **Ambigüedad** — "el sistema debe ser rápido" no es una restricción; "p95 < 500ms" sí lo es. Tu spec ya cumple esto, mantén el estándar.
- **Olvidar las asunciones implícitas** — equipo, presupuesto, geografía. Sin ellos, las decisiones flotan.

## En los bounded contexts

- **Demasiados contextos** (10+) para un MVP de 3 meses → sobreingeniería pura.
- **Un solo modelo "Hotel"** que aspira a ser correcto en todos los contextos → vuelve al V6, esto es exactamente el antipatrón.
- **No identificar Availability** como concepto de primera clase → tu sistema se va a quemar en producción.

## En el documento de arquitectura

- **Cajas sin justificación** — añadir "Kafka" porque queda bien. Si no hay restricción que lo exija, fuera.
- **Diagramas bonitos pero sin trazabilidad** — el dibujo es secundario; la matriz restricción ↔ decisión es lo crítico.
- **Solapamiento con tu fase de spec sin referencia** — si decidiste Stripe en `05-adrs/ADR-002` de la fase previa, **referénciate a ti mismo**, no inventes una decisión nueva.

## En los ADRs

- **Marketing en lugar de honestidad** — si solo escribes consecuencias positivas, es propaganda. Cada ADR del ejemplo OMS tiene 4–6 negativas porque las hay.
- **Alternativas descartadas con "porque no"** — si no puedes nombrar la razón concreta (con número, referencia o restricción), la alternativa no se descartó: se ignoró.
- **ADRs sobre detalles de implementación** — el nombre de una variable o la versión de una librería NO son ADR. Solo decisiones costosas de revertir (V1).
- **Trigger de re-evaluación vacío** — "se revisará si toca" no vale. Tiene que ser accionable: "cuando equipo > 25 personas", "cuando latencia p95 > 700ms".

## En la revisión cruzada

- **Auto-revisión** — si te revisas tú solo, no es una revisión. Pide a un compañero.
- **"Todo está bien"** — una revisión que no encuentra mejoras no es una revisión. Cada documento entregado tendrá al menos 3 cosas que cambiar.

---

# Plantilla de check de entrega

Antes de entregar, verifica:

- [ ] El documento `01-inventario-restricciones.md` tiene ≥ 30 restricciones, todas categorizadas
- [ ] El documento `02-bounded-contexts.md` tiene 5–8 contextos con eventos identificados
- [ ] El documento `03-arquitectura.md` tiene diagrama, estructura de código y matriz de trazabilidad
- [ ] La carpeta `adrs-arquitectura/` tiene 8–12 ADRs siguiendo la plantilla canónica
- [ ] Cada ADR tiene ≥ 3 alternativas descartadas con razón concreta
- [ ] Cada ADR cita IDs específicos del entregable 1
- [ ] La matriz de trazabilidad cubre el 100% de las restricciones
- [ ] Mantienes coherencia con tus 3 ADRs de la fase de spec (BD, Payment Gateway, Caché)
- [ ] Has documentado las asunciones que tu spec no había hecho explícitas (equipo, presupuesto, geografía)
- [ ] (Opcional pero recomendable) Has hecho revisión cruzada con un compañero

Cuando todos los checks estén marcados, ese es tu trabajo del bloque.

---

# Sobre el ejemplo OMS

Tienes acceso al **proyecto OMS completo** como referencia. Úsalo así:

1. **Léelo entero** antes de empezar. Te da el modelo mental de lo que se espera.
2. **Identifica las diferencias** entre OMS y HotelReserva — son sistemas distintos, derivarán arquitecturas distintas.
3. **Copia la estructura, NO el contenido**. Si tu inventario sale exactamente igual al de OMS, hay un problema (o has copiado o tu sistema es idéntico, que no lo es).
4. **Compara estilos al final** — ¿tu nivel de detalle es comparable? ¿Tu honestidad sobre consecuencias negativas es comparable?

---

> *"Sin esa matriz [restricción ↔ decisión] no hay arquitectura justificada."*
> — Vídeo 10, sección 8.
>
> *"Documenta decisiones cuyo 'por qué' no es obvio en el código."*
> — Vídeo 1, principio del ADR.
>
> Buen trabajo.
