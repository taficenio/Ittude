# Parte 3: Pipeline y Coaching - Viernes, 25 de Diciembre de 2026

## Gate de Calidad

- **plan-carrera.md:** datos reales, sin placeholders — gate pasa, se puede hacer detección de persona y coaching.
- **historial-entrevistas.md:** vacío (0 entrevistas registradas, solo placeholders de template). No bloquea el resto del briefing, pero la sección "Coaching de Debilidades de Entrevista" se saltea más abajo (regla: menos de 3 entrevistas registradas).
- **app-tracker.md:** no existe en el repo. El resumen del pipeline de abajo se arma desde fuentes alternativas: `empresas-objetivo.md`, `rastreador-conexiones.md`, `historial-entrevistas.md` y los briefings de hoy (Parte 1 y Parte 2).

---

## Resumen del Pipeline

| Etapa | Cantidad | Detalles |
|---|---|---|
| Postulado (esperando) | 0 | Sin postulaciones registradas — Parte 1 de hoy confirma 0 postulaciones enviadas en 138 días de sistema |
| Referido solicitado | 0 | 0 pedidos de referido documentados como enviados en `rastreador-conexiones.md` |
| Entrevista programada | 0 | Ninguna |
| Entrevistado (esperando resultado) | 0 | Ninguna |
| Etapa de oferta | 0 | Ninguna |
| Rechazado esta semana | 0 | Ninguna |

**Total de postulaciones activas:** 0
**Entrevistas esta semana:** 0

**Nota de contexto (no es que falte trabajo hecho):** el sistema ya tiene **3 CVs con score de cobertura ≥70 construidos y verificados** (2 para Deel — "Country Product Manager - LATAM", 1 para VTEX) y **6 mensajes de reactivación de LinkedIn redactados** para contactos de alta prioridad (Elena Yndurain/Microsoft, Virginia Silvero/Globant, Melina Ruggeri/Salesforce, Maria Jose Trejo Conde/Mercado Libre, Bernardo Manzella/Globant, Pedro Santamarina/Mercado Libre) — ninguno salió todavía del sistema hacia una postulación real o un mensaje real en LinkedIn. Esto no es un problema de research o redacción; es que nada de lo ya construido se envió.

---

## Verificación de Salud del Pipeline

**TU CUELLO DE BOTELLA: Volumen.** Cero postulaciones esta semana (y en 138 días de sistema). La regla del OS para este caso dice "enviar al menos 2 hoy" o, si no hay roles 70+, "expandir la lista de targets o ajustar criteria" — pero ese no es el diagnóstico real acá: **ya hay 3 CVs con score ≥70 listos** (2 Deel, 1 VTEX). El cuello de botella real tiene dos capas:

1. **Capa de ejecución humana:** los 3 CVs verificados y los 6 mensajes de reactivación están redactados pero no salieron del sistema hacia LinkedIn, el ATS de la empresa, o el portal de postulación real. Nadie los envió todavía.
2. **Capa estructural (de la corrida automática, no del usuario):** Parte 1 confirma que el entorno de red de esta sesión (`env_01Nhdo2EgVvLZqjunnHQhba5`, `allowed_hosts: []`) bloquea `WebFetch` contra portales de carreras (ej. `jobs.a16z.com`), y que una corrida automática sin el usuario presente no puede abrir el diálogo de aprobación de `update_environment`. Esto limita lo que las próximas corridas automáticas pueden verificar o descubrir — pero **no bloquea en absoluto que el usuario envíe hoy, manualmente, lo que ya está construido.**

No hace falta más investigación ni más CVs nuevos antes de actuar. Lo de mayor apalancamiento hoy es sacar del sistema lo que ya existe.

---

## Coaching de Persona

### Candidato Remoto — Activo
`plan-carrera.md` marca "Remoto excluyente" como filtro duro (actualizado 2026-08-12): cualquier rol con presencia física regular, aunque sea 1-2 días/semana, se descarta directo.

- **Escaneo de roles de Parte 1 — advertencias de híbrido/presencial detectadas y aplicadas correctamente:** Kavak ("AI Product Manager", Buenos Aires, Hybrid) y Salesforce ("Product Manager, Corporate Strategy", Buenos Aires, confirmado hoy como "In-Office") fueron descartados de forma directa por modalidad, sin puntuarse ni avanzar a adaptación de CV. El filtro duro se está aplicando bien.
- **Parte 2 priorizó empresas remote-friendly:** confirmado — se probaron hoy específicamente GitLab (100% remota desde su fundación) y Deel (full-remote), las dos marcadas en `empresas-objetivo.md` como la mayor afinidad cultural con el historial real del usuario de trabajo remoto sin relocalización.
- **Dato nuevo a vigilar:** Parte 1 señala que el modelo de PM en Nubank parece ser híbrido de facto ("cada 8-12 semanas remoto, una semana en oficina"), según un agregador — sin vacante concreta todavía para aplicar el filtro, pero marcado para verificar si aparece una vacante puntual.

No aplican los otros perfiles de persona: no hay evidencia de gap de carrera extendido (el gap real es de ~1 mes, confirmado 2026-08-11), no hay nivel Director+ ni empleo actual, y no es founder en transición. `plan-carrera.md` tampoco indica carrera temprana (menos de 3 años de experiencia) — el usuario tiene 15+ años, así que el ritmo de "carrera temprana, semanas iniciales" tampoco aplica.

---

## Coaching de Debilidades de Entrevista

**Salteado.** `historial-entrevistas.md` tiene 0 entrevistas registradas (solo placeholders de template) — menos de 3 entrevistas registradas, regla del OS indica saltear esta sección por completo. No hay datos de patrones de debilidad todavía porque no hubo entrevistas reales que debriefear.

---

## Stack de Prioridades de Hoy

1. **Enviar manualmente los 3 CVs con score ≥70 ya construidos y verificados** (2 para Deel "Country Product Manager - LATAM", 1 para VTEX) a sus canales reales de postulación. Son trabajo ya hecho y validado — el único paso que falta es la acción de enviarlos, algo que ninguna corrida automática puede hacer por el usuario.
2. **Enviar los 6 mensajes de reactivación de LinkedIn ya redactados** (Elena Yndurain, Virginia Silvero, Melina Ruggeri, Maria Jose Trejo Conde, Bernardo Manzella, Pedro Santamarina). Antes de enviar a Melina Ruggeri y Maria Jose Trejo Conde, verificar el país para confirmar tratamiento vos/tú (marcado [VERIFICAR] en Parte 2 de hoy).
3. **Exportar un `Connections.csv` fresco de LinkedIn** e importarlo para actualizar `rastreador-conexiones.md`, que no se toca desde 2026-08-13 (134 días). Esto desbloquea la detección de conexiones aceptadas, respuestas a los mensajes de reactivación, y mediría progreso real en vez de que el sistema repita el mismo diagnóstico corrida tras corrida.
4. **Si hay tiempo:** abrir una sesión interactiva de Claude Code para revisar/aprobar un cambio de entorno de red (agregar hosts de portales de carreras: Greenhouse, Lever, `jobs.a16z.com`, dominios propios de las empresas Tier 1) — esto es lo único que desbloquearía que las próximas corridas automáticas puedan verificar vacantes por sí solas en vez de depender de `WebSearch` sin `WebFetch`.

Tiempo estimado: 30-35 minutos total (envío de CVs y mensajes es la mayor parte; el export de CSV es rápido; el punto 4 es opcional y solo aplica si el usuario abre una sesión interactiva hoy).
