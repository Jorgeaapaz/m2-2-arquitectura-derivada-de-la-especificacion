# ADR-008 · Frontend SPA sin CDN dedicado en el MVP

## Estado
Aceptada · 2026-07-24

## Contexto

NFR-003 exige que la página principal cargue en < 2s en conexión 4G, medido con Lighthouse/Web Vitals (LCP). La tabla de infraestructura de `03-specs/spec-estructural.md` §4 solo evidencia **AWS S3** como componente de almacenamiento (fotos de hoteles) — ninguna fuente de HotelReserva menciona CloudFront, Fastly, ni ningún otro CDN, a diferencia de otros sistemas de referencia que sí lo deciden explícitamente. `03-arquitectura.md` §2 ya señaló esta ausencia como deliberada, para no incluir un componente huérfano sin restricción que lo respalde.

El stack de frontend (React, SPA) está decidido por el CTO/Tech Lead según `03-specs/spec-estructural.md` §1 ("Web App (React)"), sin mención de Server-Side Rendering.

> 💡 **NOTA · V1** — No incluir un componente no es una omisión: es una decisión tan real como incluirlo, y merece su propio ADR con las mismas alternativas descartadas y la misma honestidad sobre consecuencias negativas que cualquier otra.

## Decisión

Para el MVP, la SPA de React se sirve como **assets estáticos alojados en S3, sin CDN por delante**. NFR-003 se cumple principalmente en la capa de frontend (bundle ligero, code-splitting, caché de navegador) y con payloads ligeros del lado de Catalog (`SearchResponse` ya es un JSON compacto, sin sobre-fetching, según `03-specs/spec-funcional.md` §1). No se introduce CloudFront ni ningún otro CDN en este entregable.

## Consecuencias

### Positivas
- Cero coste adicional de CDN, coherente con el presupuesto de infraestructura asumido (A-002: 300-500 €/mes) y con la asunción de mercado inicial España/UE (A-003) — sin usuarios muy alejados geográficamente del único datacenter que lo justifiquen hoy.
- Menos infraestructura que operar y monitorizar con un equipo de 1 SRE (A-001).

### Negativas (trade-offs aceptados)
- Sin CDN, usuarios geográficamente lejanos al datacenter único (single-region, ver ADR-004) experimentarán mayor latencia de carga de assets estáticos que con un CDN — riesgo aceptado hoy porque A-003 asume mercado inicial España/UE, pero **queda expuesto si el mercado se expande** fuera de esa geografía.
- NFR-003 (carga < 2s en 4G) depende casi enteramente de la disciplina de frontend (tamaño de bundle, lazy loading) sin la red de seguridad que un CDN aporta en redes móviles de alta latencia — si el equipo de frontend no optimiza el bundle, este ADR no lo compensa.
- Fotos de hoteles servidas directamente desde S3 (sin CDN) pueden ser el cuello de botella más visible de NFR-003 en la página principal, dado que son el contenido más pesado.

## Alternativas descartadas

### A · CloudFront (u otro CDN) desde el día 1
**Por qué se descartó:** ninguna fuente evidencia que esta decisión ya se haya tomado ni que la restricción de presupuesto (A-002, 300-500 €/mes) la contemple; añadir un componente y un coste recurrente sin evidencia que lo respalde violaría la regla de oro de esta skill ("cada componente debe poder justificarse con al menos una restricción").

### B · Server-Side Rendering (Next.js u otro framework SSR)
**Por qué se descartó:** exigiría reescribir el frontend ya decidido como SPA React por el CTO/Tech Lead en la fase de spec — fuera de alcance de un MVP de 3 meses, y ninguna restricción del inventario exige SSR específicamente (NFR-003 se puede cumplir con una SPA bien optimizada).

### C · Servir la SPA desde el mismo clúster Kubernetes del backend
**Por qué se descartó:** acoplaría el ciclo de vida y el escalado de assets estáticos al del backend transaccional (ADR-001), sin necesidad — S3 es más simple y más barato para contenido estático puro, y ya está decidido en la tabla de infraestructura de la fase de spec para las fotos de hoteles.

## Re-evaluación
Revisar esta decisión si: (a) las mediciones de Lighthouse/Web Vitals (método de verificación de NFR-003) muestran incumplimiento sistemático, especialmente desde regiones fuera de España/UE; o (b) la asunción A-003 (geografía de usuarios) se invalida y el mercado se expande fuera de la UE, escenario en el que un CDN pasaría de "no justificado" a "necesario".

## Referencias
- Arquitectura: `03-arquitectura.md` (sección 2, nota sobre ausencia de CDN)
- ADRs relacionados: ADR-004 (persistencia, single-region), ADR-005 (caché de disponibilidad/búsqueda)

---
