# Parte 3: Pipeline y Coaching - Lunes, 30 de Noviembre de 2026

## Gate de Calidad

- `plan-carrera.md`: datos reales — OK.
- `historial-entrevistas.md`: **vacío** (0 entrevistas, solo placeholders de template). La sección de Coaching de Debilidades de Entrevista se saltea más abajo — no bloquea el resto del briefing.
- No existe `app-tracker.md` en el repo, y `empresas-objetivo.md` no tiene campos de Estado poblados por postulación. El resumen del pipeline de abajo se armó desde fuentes alternativas: `empresas-objetivo.md` (generado 2026-08-10), `historial-entrevistas.md` (0 registros) y `rastreador-conexiones.md` (última actualización real: 2026-08-13 — **109 días sin tocar**). Consistente con lo que reportan Parte 1 y Parte 2 de hoy.

---

## Resumen del Pipeline

| Etapa | Cantidad | Detalles |
|---|---|---|
| Postulado (esperando) | 0 | — |
| Referido solicitado | 0 | — |
| Entrevista programada | 0 | — |
| Entrevistado (esperando resultado) | 0 | — |
| Etapa de oferta | 0 | — |
| Rechazado esta semana | 0 | — |

**Total de postulaciones activas:** 0
**Entrevistas esta semana:** 0

**Contexto que el tracker no captura:** según Parte 1 de hoy, hay **3 CVs ya verificados (score de cobertura ≥70)** y **16 mensajes de networking/referido ya redactados** esperando envío humano. Ninguno de los dos está "en pipeline" porque nada se envió — pero tampoco es trabajo pendiente de generar. Es trabajo pendiente de ejecutar.

---

## Verificación de Salud del Pipeline

**TU CUELLO DE BOTELLA: Volumen.** Semana 17, día 113 del sistema, **0 postulaciones enviadas desde el día 1** (2026-08-10). No es un problema de generación — el sistema ya produjo 3 CVs verificados y 16 mensajes listos. Es un problema de que nada de eso salió de este repo hacia una postulación real, un mensaje real o una solicitud real.

Enviar al menos 2 postulaciones hoy. Si ninguno de los roles detectados hoy en Parte 1 llega a 70+ en `/puntuar-oferta` (hoy no se pudo puntuar ninguno por falta de verificación directa — ver nota abajo), la prioridad no es seguir ampliando la lista de targets: es resolver el bloqueo técnico que impide verificar los leads que ya existen (ver Stack de Prioridades).

**Nota sobre el lead de Deel:** "Country Product Manager - LATAM" sigue siendo el lead más fuerte acumulado (remoto, México/Argentina/Paraguay, USD 65,000–105,000), pero Parte 1 de hoy no pudo reconfirmarlo en `deel.com/careers` por el bloqueo de `WebFetch` en este entorno — la búsqueda de hoy en ese dominio devolvió un posting de Italia, no de LATAM. Re-verificar manualmente antes de invertir más tiempo del sistema en re-chequearlo.

---

## Coaching de Persona

### Candidato Remoto

`plan-carrera.md` confirma modalidad **remoto excluyente** (filtro duro, actualizado 2026-08-12) — MODO REMOTO activado, consistente con Parte 1 y Parte 2 de hoy.

- Parte 1 de hoy ya aplicó el filtro correctamente: descartó Mercado Libre (mayoría de roles híbridos según fuente citada), Microsoft (match más cercano es presencial/pre-sales), Atlassian (roles remotos anclados a India/US, no LatAm) y mantuvo activo solo el lead de Globant (remoto dentro de Argentina, aunque stale desde enero 2026) y el de Deel (remoto explícito LatAm, pendiente de reverificación).
- Parte 2 de hoy confirmó que el próximo lote de 25 solicitudes de conexión prioriza empresas remote-friendly (Deel, GitLab, Nubank, VTEX, Kavak, Atlassian, Shopify, Stripe — ≥50% del lote, cumpliendo el umbral de MODO REMOTO).
- No hay nada que corregir acá: el filtro duro de modalidad se está aplicando de forma consistente en ambas partes de hoy. El riesgo no es que se cuele un rol híbrido — es que el volumen de leads remotos verificados sigue siendo bajo por el bloqueo de `WebFetch` en el entorno.

*(Career Returner, Director+/Empleado y Founder-a-Empleado: no aplican. El gap de empleo real es de ~1 mes — `plan-carrera.md` aclara explícitamente que esto no amerita modo returner. El usuario no está empleado actualmente, así que tampoco aplica el modo Director+/Empleado. No hay datos de experiencia como founder/CEO en la biblioteca de experiencias.)*

---

## Coaching de Debilidades de Entrevista

Salteado — `historial-entrevistas.md` tiene 0 entrevistas registradas (solo placeholders de template). No hay datos de debilidades de entrevista todavía sobre los cuales construir coaching. Esta sección se activará automáticamente después de la primera entrevista real registrada vía `/debrief-entrevista`.

---

## Stack de Prioridades de Hoy

1. **Enviar lo que ya está listo.** Revisar los 3 CVs con score de cobertura ≥70 y los 16 mensajes de networking/referido ya redactados en briefings anteriores, y enviar al menos 2 postulaciones + los mensajes a los 6 contactos prioritarios (Elena Yndurain – Microsoft, Virginia Silvero y Bernardo Manzella – Globant, Melina Ruggeri – Salesforce, Maria Jose Trejo Conde y Pedro Alejandro Santamarina – Mercado Libre) y las 5 reactivaciones existentes (Amazon, Apple, Google, Salesforce, Atlassian) hoy. Esta es la única acción que rompe la racha de 113 días / 0 postulaciones.
2. **Reverificar manualmente el lead de Deel** ("Country Product Manager - LATAM") en `deel.com/careers`, dado que la búsqueda automatizada de hoy no pudo confirmarlo y encontró en su lugar un posting de Italia. Si sigue activo, correr `/puntuar-oferta` y `/adaptar-cv` sobre él de inmediato.
3. **Actualizar `rastreador-conexiones.md`** exportando conexiones nuevas de LinkedIn (109 días sin tocar) y correr las 8 búsquedas propuestas en Parte 2 para desbloquear el próximo lote real de 25 solicitudes de conexión, en vez de seguir generando mensajes sobre datos de agosto.
4. *(Si hay tiempo)* Ejecutar `/rastrear-postulaciones agregar` para cada postulación que se envíe hoy, de forma que la Parte 3 de mañana pueda construirse desde `app-tracker.md` en vez de fuentes alternativas.

Tiempo estimado: 30-40 minutos
