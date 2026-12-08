# Parte 3: Pipeline y Coaching - Martes, 8 de Diciembre de 2026

## Gate de Calidad

- **plan-carrera.md:** datos reales, no placeholders. Se usa para detección de persona y coaching.
- **historial-entrevistas.md:** vacío (solo placeholders de template, "Total de entrevistas: 0"). La sección de Coaching de Debilidades de Entrevista se saltea abajo — no hay datos para analizar.
- **app-tracker.md:** no existe en el repo. El resumen de pipeline se armó desde fuentes alternativas: `empresas-objetivo.md`, `rastreador-conexiones.md`, `historial-entrevistas.md` y los briefings de hoy (Parte 1 y Parte 2).

---

## Resumen del Pipeline

**No hay ninguna postulación, referido pedido, entrevista programada u oferta registrada en ningún archivo del sistema.** Esto no es necesariamente la realidad — es lo que el sistema puede ver. `rastreador-conexiones.md` no se actualiza desde 2026-08-13 (118 días), y no existe `app-tracker.md` para registrar acciones. Si ya enviaste postulaciones, pediste referidos o tuviste entrevistas fuera de este sistema, no están reflejadas aquí.

| Etapa | Cantidad | Detalles |
|---|---|---|
| Postulado (esperando) | 0 | Sin registro de postulaciones enviadas (confirmado en `briefings/2026-12-08-part1-roles.md`: "0 postulaciones enviadas") |
| Referido solicitado | 0 | Ningún campo "Referido solicitado: [fecha]" poblado en `rastreador-conexiones.md` |
| Entrevista programada | 0 | — |
| Entrevistado (esperando resultado) | 0 | — |
| Etapa de oferta | 0 | — |
| Rechazado esta semana | 0 | — |

**Total de postulaciones activas:** 0
**Entrevistas esta semana:** 0

**Lo que sí existe y está listo para salir, según Parte 1 y Parte 2 de hoy:**
- 3 CVs ya verificados (score de cobertura ≥70) de corridas anteriores, sin enviar.
- 17 mensajes de networking/referido redactados en corridas anteriores, sin enviar.
- 6 conexiones tibias de alta prioridad identificadas en `rastreador-conexiones.md` sin ningún pedido de referido corrido: Elena Yndurain (Microsoft), Virginia Silvero (Globant), Melina Ruggeri (Salesforce), Maria Jose Trejo Conde (Mercado Libre), Bernardo Manzella (Globant), Pedro Alejandro Santamarina (Mercado Libre).

---

## Verificación de Salud del Pipeline

**TU CUELLO DE BOTELLA: Volumen.** Cero postulaciones enviadas, día 121 del sistema (semana 18). Pero esto no es un problema de generación — es un problema de ejecución. El sistema ya produjo 3 CVs verificados y 17 mensajes de outreach que llevan dos días o más esperando envío humano, según `briefings/2026-12-08-part1-roles.md`. Antes de pedir otra corrida de research o generar material nuevo: **enviar lo que ya está listo.**

No se activa el framing estándar de "expandir la lista de targets" — el problema de hoy no es falta de roles 70+, es que el material ya calificado no salió del sistema.

---

## Coaching de Persona

### Candidato Remoto — ACTIVO

`plan-carrera.md` marca modalidad remota como filtro duro ("Remoto excluyente", actualizado 2026-08-12): ningún rol híbrido o presencial se considera, sin importar el resto del fit.

- **Escaneo de roles (Parte 1):** correctamente aplicó el filtro. Dos leads fueron descartados explícitamente por modalidad: Kavak ("AI Product Manager" en Buenos Aires, híbrido 3 días de oficina) y Salesforce ("Product Manager | Corporate Strategy" en Buenos Aires, marcado In-Office). El filtro duro está funcionando como se definió.
- **Networking (Parte 2):** priorizó correctamente empresas remote-friendly — 68% del batch sugerido de 25 solicitudes de conexión (17/25) fue asignado a GitLab, Deel, Atlassian, Shopify, Nubank, Anthropic y VTEX, todas confirmadas remote-friendly en `empresas-objetivo.md`.

Sin acción adicional requerida — el modo remoto está bien aplicado en ambas partes de hoy.

---

## Coaching de Debilidades de Entrevista

**Salteado.** `historial-entrevistas.md` tiene 0 entrevistas registradas (solo placeholders de template). No hay datos de patrones de debilidad para generar drills. Esta sección se activará automáticamente una vez que corras `/debrief-entrevista` después de tu primera entrevista real.

---

## Stack de Prioridades de Hoy

1. **Enviar las 3 postulaciones con CV ya verificado.** Son las únicas acciones que mueven el conteo de "Postulado" de 0 a algo real hoy. Si alguna quedó desactualizada (oferta cerrada, requisitos cambiados), correr `/puntuar-oferta` de nuevo antes de enviar — no enviar a ciegas.
2. **Correr `/pedir-referido` para 2-3 de las 6 conexiones tibias de alta prioridad** (sugerido: Elena Yndurain — Microsoft, Pedro Alejandro Santamarina — Mercado Libre, Virginia Silvero — Globant). Son conexiones de 1er grado ya aceptadas; el pedido de referido es la acción de mayor conversión disponible y no requiere generación nueva.
3. **Enviar al menos 5 de los 17 mensajes de networking/referido ya redactados.** Llevan dos o más días esperando. Cada día adicional sin enviar es oportunidad perdida, no trabajo ahorrado.
4. **Si hay tiempo:** actualizar `rastreador-conexiones.md` con fechas reales de solicitudes/aceptaciones (lleva 118 días sin tocar) y correr `/rastrear-postulaciones agregar` para las 3 postulaciones del punto 1 — esto es lo que va a permitir que el resumen de pipeline de mañana sea real, no reconstruido desde archivos secundarios.

Tiempo estimado: 30-40 minutos (son todas acciones de envío/ejecución, no de generación).
