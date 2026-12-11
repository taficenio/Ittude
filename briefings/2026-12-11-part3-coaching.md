# Parte 3: Pipeline y Coaching - Viernes, 11 de Diciembre de 2026

**Gate de calidad:** `plan-carrera.md` tiene datos reales (no placeholders) — se continúa con detección de persona y coaching. `historial-entrevistas.md` está vacío (0 entrevistas, solo placeholders de template) — se saltea la sección de coaching de debilidades de entrevista. No existe `app-tracker.md` — el resumen del pipeline se construyó desde `empresas-objetivo.md`, `rastreador-conexiones.md`, `historial-entrevistas.md` y los briefings de hoy (Parte 1 y Parte 2).

---

## Resumen del Pipeline

| Etapa | Cantidad | Detalles |
|---|---|---|
| Postulado (esperando) | 0 | — |
| Referido solicitado | 0 | `rastreador-conexiones.md` no tiene ningún pedido de referido registrado como enviado |
| Entrevista programada | 0 | — |
| Entrevistado (esperando resultado) | 0 | — |
| Etapa de oferta | 0 | — |
| Rechazado esta semana | 0 | — |

**Total de postulaciones activas:** 0
**Entrevistas esta semana:** 0

Contexto (de Parte 1 y Parte 2 de hoy): día 124 del sistema, semana 18, **0 postulaciones enviadas desde el día 1** (2026-08-10). `rastreador-conexiones.md` no se tocó en 120 días. Sin embargo, el sistema ya tiene **3 CVs adaptados y verificados** y **17 mensajes de pedido de referido redactados** de corridas anteriores que nunca salieron del sistema — el cuello de botella no es falta de material, es que el material no se envía.

---

## Verificación de Salud del Pipeline

**TU CUELLO DE BOTELLA: Volumen.** Sin postulaciones aún esta semana (ni en 124 días). Enviar al menos 2 hoy.

Matiz importante basado en los datos reales de hoy: esto no es un problema de generación de material — ya hay 3 CVs listos y 6 contactos de referido rankeados por prioridad (ver `rastreador-conexiones.md`). El problema es puramente de ejecución (enviar lo que ya existe). Antes de pedir más roles o ajustar criterios en `plan-carrera.md`, la prioridad es sacar del sistema lo que ya está construido.

Nota aparte (no es el cuello de botella principal, pero bloquea verificación): `job-boards.greenhouse.io` no resolvió hoy en la red de este entorno, lo que impide confirmar directamente 5 leads de Tier 1 (GitLab, VTEX, HubSpot, Nubank, Notion) en su fuente oficial. Ver Parte 1 de hoy para detalle.

---

## Coaching de Persona

**Modo detectado: Candidato Remoto** (`plan-carrera.md`: "Remoto excluyente — filtro duro", actualizado 2026-08-12).

- Parte 1 de hoy confirma que el filtro duro de modalidad se está aplicando correctamente: varios leads revisados fueron descartados o marcados por modalidad híbrida/presencial (Kavak "AI Product Manager" en Buenos Aires — 3 días de oficina; Nubank migrando a 2 días de oficina desde julio 2026; Mercado Libre — único rol de producto visible es híbrido/presencial).
- Parte 2 de hoy confirma que el plan de asignación de solicitudes de conexión ponderó por Modo Remoto: 60% del lote de 25 (GitLab, Deel, Atlassian, Shopify) va a empresas remote-friendly confirmadas, por encima del mínimo de 50%.

No aplican los demás modos de persona: no hay career gap significativo (gap real ~1 mes, ver `plan-carrera.md` Debilidad 2), no hay empleo actual que proteger (Modo Director+/Empleado no aplica), y no hay historial de founder.

---

## Coaching de Debilidades de Entrevista

Salteado — `historial-entrevistas.md` no tiene entrevistas registradas (0 de 0, solo placeholders de template). Esta sección se activa automáticamente una vez que haya al menos 3 entrevistas reales registradas vía `/debrief-entrevista`.

---

## Stack de Prioridades de Hoy

1. **Pedir referido a los 6 contactos ya rankeados en `rastreador-conexiones.md`.** Empezar con **Elena Yndurain** (Microsoft, Director AI Product Management — match directo con tu especialización en IA) y **Pedro Alejandro Santamarina** (Mercado Libre, Sr. Product Development Manager — el contacto de Product más senior en tu red). Ejecutar `/pedir-referido` para cada uno. Es la acción de mayor apalancamiento del sistema hoy — nada nuevo que investigar, solo ejecutar.
2. **Enviar los 3 CVs ya adaptados y verificados que están completos pero nunca salieron del sistema.** Al enviarlos, correr `/rastrear-postulaciones agregar` para cada uno — así Parte 1 de mañana puede calcular antigüedad real en el pipeline en vez de seguir reportando "0 postulaciones, día N".
3. **Revisar los 2 leads abiertos de hoy no bloqueados por red:** Deel "Country Product Manager - LATAM" (vía a16z Jobs, remoto, USD 65,000-105,000 — pendiente verificar JD completo en deel.com/careers) y, si querés sumarlo a la lista objetivo, Caylent "Product Manager, Remote - Argentina" (fuera de `empresas-objetivo.md`, pero 100% remoto y pago en USD).
4. **Si hay tiempo:** decidir si habilitar `job-boards.greenhouse.io` en la configuración de red del entorno cloud para que las próximas corridas puedan verificar directamente GitLab, VTEX, HubSpot, Nubank y Notion en su fuente oficial, en vez de quedar en "requiere verificación manual".

Tiempo estimado: 30-40 minutos total.
