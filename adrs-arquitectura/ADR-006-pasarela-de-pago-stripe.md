# ADR-006 · Pasarela de pago: Stripe con tokenización delegada, formalizada como Anti-Corruption Layer

## Estado
Aceptada · 2026-07-24 — **hereda y extiende** la decisión de la fase de spec (`ADR-002-payment-gateway.md`, aceptada 2026-03-18), renumerada como ADR-006 en este conjunto.

## Contexto

**Heredado de la fase de spec:** REG-005 (no almacenar números completos de tarjeta), REG-006 (delegar a un gateway PCI DSS Level 1), REG-007 (tokenizar, no loguear tokens), NFR-002 (pago p95 < 5s), FR-009 (reembolsos en cancelación).

**Extensión de la fase de arquitectura:** `02-bounded-contexts.md` formaliza Payments como bounded context propio y como Anti-Corruption Layer explícito, sin entidad de dominio propia más allá de un puerto (`PaymentGateway`) — evidencia de que las fuentes no describen un modelo de datos de `Payment` independiente, solo `paymentId`/`refundId` embebidos en `Reservation`. `03-arquitectura.md` §5.6 añade el tratamiento explícito del webhook entrante de Stripe como evento externo no confiable, y §5.4 documenta que el reembolso (a diferencia del cobro) es síncrono según el propio contrato `cancelReservation`.

> 💡 **NOTA · V2** — Este ADR no es solo una elección de proveedor: REG-005/006/007 son restricciones regulatorias, no negociables. La arquitectura no reabre "¿qué proveedor?" (ya decidido en la fase de spec) — decide "¿cómo se integra sin que el resto del sistema toque un dato de tarjeta ni una vez?".

## Decisión

Se mantiene **Stripe con tokenización client-side (Stripe Elements)** heredado sin cambios del ADR original: el frontend captura los datos de tarjeta, genera un `paymentToken`, y el backend nunca ve ni toca datos de tarjeta reales.

Se extiende formalizando la integración como el módulo `payments/` de `src/contexts/` (ADR-002, patrón hexagonal): un puerto `PaymentGateway` (`charge`, `refund`) implementado por el adaptador `adapters/stripe/`, y un `webhook handler` dedicado que:
1. Recibe el webhook HTTP de Stripe.
2. Valida su firma antes de procesar cualquier contenido (práctica estándar de Stripe; las fuentes solo mencionan la existencia del webhook sin detallar el mecanismo de validación — se señala como práctica recomendada, no como cita literal de una fuente).
3. Traduce el webhook validado en un evento interno (`PaymentSucceeded`/`PaymentFailed`) publicado en el bus de eventos de ADR-003 — nunca ejecuta lógica de negocio directamente desde el payload del webhook sin ese paso de traducción.

El cobro inicial (`charge`) es síncrono con timeout 10s y circuit breaker (heredado de `06-resilience-spec.yaml`).

**Reembolso — mecanismo de reintento (cerrado en revisión de cumplimiento F-05, 2026-07-24; originalmente gap abierto):** antes de diseñar la solución técnica, se formularon tres preguntas de producto que ninguna fuente respondía:

1. ¿Cuántos reintentos automáticos son aceptables antes de escalar a un humano?
2. ¿Qué le comunica el sistema al viajero mientras el reembolso está en curso?
3. ¿Hay un plazo máximo tras el cual un reembolso fallido se convierte en incidente crítico?

**Respuestas propuestas — asunción pendiente de validación con Ana Torres (Legal/Compliance) y Carlos Ruiz (Tech Lead), por analogía con patrones ya decididos en las fuentes para el cobro:**

1. **3 reintentos automáticos** con backoff exponencial (2s, 4s, 8s) — mismo patrón y `failure_threshold` que el circuit breaker de Stripe ya definido en `06-resilience-spec.yaml` para el cobro, aplicado aquí por analogía, no por cita literal.
2. El estado principal de la reserva pasa a `CANCELLED` **inmediatamente** al solicitarse la cancelación (la habitación se libera de inmediato, sin esperar al reembolso — esto no cambia respecto al contrato original). Se añade un campo auxiliar `refundStatus: "PENDING" | "SUCCEEDED" | "FAILED"` en la entidad `Reservation` (no se toca la máquina de estados principal, que sigue teniendo `CANCELLED` como terminal). Mientras `refundStatus = "PENDING"`, el viajero ve: "Tu reembolso está siendo procesado, recibirás confirmación por email" — mensaje análogo al ya usado para el cobro pendiente.
3. **SLA de 48h** desde la solicitud de cancelación: si `refundStatus` sigue `"PENDING"` o pasa a `"FAILED"` tras los 3 reintentos y no se resuelve en 48h, se dispara una alerta crítica **análoga a `PaymentFailureSpike`** (`03-specs/spec-operativa.md` §2.2), escalando a Soporte con un runbook dedicado (`runbook-refund-failure.md`, análogo a `runbook-payment-failure.md`).

**Mecanismo técnico:** `Payments.refund()` se invoca síncronamente en `CancelReservation` (sin cambio); si falla, se encola una tarea de reintento (mismo patrón asíncrono que el cobro, gestionado dentro del módulo `payments/`). Al agotar los 3 reintentos, se publica `RefundRetryExhausted` vía el patrón outbox (ADR-003), consumido por `Notifications` para alertar a Soporte (no al viajero, que ya vio el mensaje del punto 2). Nueva métrica: `refunds_processed_total{result="success|retry|failed"}`.

## Consecuencias

### Positivas (heredadas)
- PCI DSS delegado a Stripe (Level 1) sin que el equipo deba certificarse.
- Idempotency keys resuelven el escenario de doble cobro.
- Bizum vía Stripe evita un segundo proveedor.

### Positivas (nuevas de esta extensión)
- Formalizar Payments como Anti-Corruption Layer con un puerto tipado hace explícito, a nivel de código, que ningún otro módulo puede invocar Stripe directamente — solo a través de `payments/`.
- Tratar el webhook como evento externo no confiable (en vez de una llamada directa de confianza ciega) reduce la superficie de ataque frente a webhooks falsificados.

### Negativas (heredadas)
- Comisión de 1.5% + 0.25€ por transacción europea.
- Dependencia total de Stripe para pagos nuevos — si Stripe cae, no se puede cobrar (mitigado con circuit breaker + `PENDING_PAYMENT`).
- Rate limits de Stripe (100 req/s), suficiente para 1.000 reservas/día pero a vigilar si crece el volumen.

### Negativas (nuevas de esta extensión)
- **[Resuelto en revisión de cumplimiento F-05, 2026-07-24 — histórico conservado por trazabilidad]** El reembolso síncrono (`refund`) originalmente **no tenía** el mismo mecanismo de reintento asíncrono que sí existe para el cobro fallido (`PENDING_PAYMENT` + job cada 1 min × 5). Este gap se cerró con el mecanismo de reintento descrito en la sección "Decisión" (3 reintentos, campo `refundStatus`, escalada a Soporte a las 48h) — pero los umbrales concretos (3 reintentos, 48h) son una **decisión propuesta en esta revisión**, no una cita literal de las fuentes de HotelReserva, y sigue pendiente de validación formal con Legal/Compliance (Ana Torres) y Tech Lead (Carlos Ruiz).
- El nuevo campo `refundStatus` introduce un segundo eje de estado en `Reservation` (además de `status`), lo que añade una combinación de estados a testear (`CANCELLED` + `refundStatus=PENDING/FAILED/SUCCEEDED`) que no existía en el modelo original de `03-specs/spec-estructural.md`.

## Alternativas descartadas

### A · Adyen — heredada
**Por qué se descartó:** API más compleja, documentación menos clara, sin experiencia previa del equipo; se reconsiderará si se necesitan métodos de pago locales (iDEAL, Bizum específico) al expandir mercado.

### B · PayPal — heredada
**Por qué se descartó:** comisiones más altas; el checkout con redirect rompe el flujo integrado deseado; disputas más complejas de gestionar.

### C · Procesamiento propio (certificación PCI DSS Level 1 propia) — heredada
**Por qué se descartó:** certificación de $50k-200k/año, auditoría anual, responsabilidad legal — inviable para un MVP de 3 meses con el presupuesto asumido (A-002, 300-500 €/mes).

### D · Publicar webhooks directamente al bus de eventos sin adaptador de validación — nueva de esta extensión
**Por qué se descartó:** aceptaría eventos potencialmente falsificados como confiables sin ninguna verificación de origen, contradiciendo el principio explícito de la fase 2.3 de tratar los webhooks como "eventos entrantes desde proveedores externos", no como llamadas de confianza ciega.

## Re-evaluación
**Umbral cuantificado (revisión de cumplimiento F-04, 2026-07-24):** ninguna fuente define un margen de negocio ni un umbral de coste de comisión, así que se propone aquí como decisión nueva de esta revisión: revisar esta decisión si el **coste mensual total de comisiones de Stripe supera el 15% del presupuesto de infraestructura asumido (A-002, 300-500 €/mes)** — es decir, aproximadamente 45-75 €/mes en comisiones — medido trimestralmente sobre `payments_processed_total`. Revisar también si se expande a mercados que requieren métodos de pago locales no soportados igual de bien por Stripe (señal cualitativa ya presente en el ADR original: iDEAL, Bizum específico). Adicionalmente (nuevo en esta extensión): resolver el gap del reembolso sin reintento asíncrono antes de que el volumen de cancelaciones haga visible el problema en producción — tratado en el entregable de cumplimiento (`docs/compliance/005_payment_refund_retry_fn_prompt.md`), no diferido indefinidamente.

## Referencias
- Arquitectura: `03-arquitectura.md` (sección 2.3, sección 5.4, sección 5.6)
- Fase de spec: `ADR-002-payment-gateway.md` (decisión original, íntegramente incorporada aquí)
- ADRs relacionados: ADR-002 (patrón interno/ACL), ADR-003 (comunicación/webhooks como eventos)

---
