# Parte 3: Pipeline y Coaching - Jueves, 10 de Diciembre de 2026

## Gate de Calidad

- **plan-carrera.md:** datos reales, no placeholders. Se usa para detección de persona y coaching. Función objetivo detectada: Product Manager / Product Owner (IC senior, Lead/Head, o especialización en IA — los tres caminos quedan abiertos en el plan).
- **historial-entrevistas.md:** vacío (solo placeholders de template, "Total de entrevistas: 0"). La sección de Coaching de Debilidades de Entrevista se saltea abajo — no hay datos para analizar.
- **app-tracker.md:** no existe en el repo. El resumen de pipeline se armó desde fuentes alternativas: `empresas-objetivo.md`, `rastreador-conexiones.md`, `historial-entrevistas.md` y los briefings de hoy (Parte 1 y Parte 2).

---

## Resumen del Pipeline

**No hay ninguna postulación, referido pedido, entrevista programada u oferta registrada en ningún archivo del sistema.** Esto no es necesariamente la realidad — es lo que el sistema puede ver. `rastreador-conexiones.md` no se actualiza desde 2026-08-13 (120 días a hoy), y no existe `app-tracker.md` para registrar acciones. Si ya enviaste postulaciones, pediste referidos o tuviste entrevistas fuera de este sistema, no están reflejadas aquí.

| Etapa | Cantidad | Detalles |
|---|---|---|
| Postulado (esperando) | 0 | Sin registro de postulaciones enviadas (confirmado en `briefings/2026-12-10-part1-roles.md`: "Postulaciones enviadas: 0") |
| Referido solicitado | 0 | Ningún campo "Referido solicitado: [fecha]" poblado en `rastreador-conexiones.md` |
| Entrevista programada | 0 | — |
| Entrevistado (esperando resultado) | 0 | — |
| Etapa de oferta | 0 | — |
| Rechazado esta semana | 0 | — |

**Total de postulaciones activas:** 0
**Entrevistas esta semana:** 0

**Lo que sí existe y está listo para salir, según Parte 1 y Parte 2 de hoy:**
- 3 CVs ya verificados (score de cobertura ≥70) de corridas anteriores, sin enviar — ahora con un día más acumulado de espera (16 días consecutivos según `briefings/2026-12-10-part1-roles.md`).
- 17 mensajes de networking/referido redactados en corridas anteriores, sin enviar.
- 6 conexiones tibias de alta prioridad identificadas en `rastreador-conexiones.md` sin ningún pedido de referido corrido: Elena Yndurain (Microsoft), Virginia Silvero (Globant), Melina Ruggeri (Salesforce), Maria Jose Trejo Conde (Mercado Libre), Bernardo Manzella (Globant), Pedro Alejandro Santamarina (Mercado Libre).

---

## Verificación de Salud del Pipeline

**TU CUELLO DE BOTELLA: Volumen.** Cero postulaciones enviadas, día 123 del sistema (semana 18, día 4). Van ya tres días consecutivos con este mismo diagnóstico (ver `briefings/2026-12-08-part3-coaching.md` y `briefings/2026-12-09-part3-coaching.md`) sin que cambie el conteo. Pero esto sigue sin ser un problema de generación — es un problema de ejecución. El sistema ya tiene 3 CVs verificados y 17 mensajes de outreach esperando envío humano desde hace varios días, según `briefings/2026-12-10-part1-roles.md`.

No se activa el framing estándar de "expandir la lista de targets" — el problema no es falta de roles 70+ ni de empresas objetivo (ya hay 108 mapeadas), es que el material ya calificado no salió del sistema. `briefings/2026-12-10-part1-roles.md` confirma además que hoy la búsqueda corrió sin bloqueo técnico (`WebSearch` sin errores) y aun así no apareció ningún rol nuevo verificable — descarta la hipótesis de "falta de research" como causa. Pedir otra corrida de research antes de enviar lo que ya existe no mueve la aguja.

---

## Coaching de Persona

### Candidato Remoto — ACTIVO

`plan-carrera.md` marca modalidad remota como filtro duro ("Remoto excluyente", actualizado 2026-08-12): ningún rol híbrido o presencial se considera, sin importar el resto del fit.

- **Escaneo de roles (Parte 1 de hoy):** el filtro se aplicó correctamente. Nubank quedó descartado por modalidad (el rol en Colombia migró a esquema híbrido de 2 días de oficina desde julio 2026), y Kavak se descartó de nuevo por su esquema híbrido de 3 días. Ningún lead nuevo violó el filtro duro.
- **Networking (Parte 2 de hoy):** priorizó correctamente empresas remote-friendly para el batch sugerido de 25 solicitudes de conexión — 68% (17/25) asignado a GitLab, Deel, Atlassian, Shopify, Nubank, Anthropic y VTEX, todas confirmadas remote-friendly en `empresas-objetivo.md`.

Sin acción adicional requerida — el modo remoto se está aplicando de forma consistente en ambas partes de hoy, igual que en corridas anteriores.

---

## Coaching de Debilidades de Entrevista

**Salteado.** `historial-entrevistas.md` tiene 0 entrevistas registradas (solo placeholders de template). No hay datos de patrones de debilidad para generar drills ni prep urgente. Esta sección se activará automáticamente una vez que corras `/debrief-entrevista` después de tu primera entrevista real.

---

## Stack de Prioridades de Hoy

1. **Enviar las 3 postulaciones con CV ya verificado.** Son las únicas acciones que mueven el conteo de "Postulado" de 0 a algo real. Si alguna oferta quedó desactualizada (cerrada, requisitos cambiados), correr `/puntuar-oferta` de nuevo antes de enviar — no enviar a ciegas. Cada día que pasa sin enviarlas es tiempo de ventana perdido, no trabajo ahorrado.
2. **Correr `/pedir-referido` para 2-3 de las 6 conexiones tibias de alta prioridad** (sugerido: Elena Yndurain — Microsoft, Pedro Alejandro Santamarina — Mercado Libre, Virginia Silvero — Globant). Son conexiones de 1er grado ya aceptadas; el pedido de referido es la acción de mayor conversión disponible y no requiere generación nueva.
3. **Enviar al menos 5 de los 17 mensajes de networking/referido ya redactados.** Llevan varios días esperando envío humano.
4. **Si hay tiempo:** actualizar `rastreador-conexiones.md` con fechas reales de solicitudes/aceptaciones (120 días sin tocar) y correr `/rastrear-postulaciones agregar` para las 3 postulaciones del punto 1 — esto es lo que va a permitir que el resumen de pipeline de los próximos briefings sea real, no reconstruido desde archivos secundarios cada vez.

Tiempo estimado: 30-40 minutos (son todas acciones de envío/ejecución, no de generación).
