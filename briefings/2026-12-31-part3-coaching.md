# Parte 3: Pipeline y Coaching - Jueves, 31 de Diciembre de 2026

## Resumen del Pipeline

**No existe `app-tracker.md` ni `rastrear-postulaciones.md`** (el archivo de storage real que define el skill `/rastrear-postulaciones` — ver `.claude/skills/rastrear-postulaciones/SKILL.md`). Nunca se creó en los 143 días de sistema (desde 2026-08-10). Reconstruido desde fuentes alternativas: `empresas-objetivo.md` (generado 2026-08-10, sin campo de Estado poblado), `rastreador-conexiones.md` (última actualización real 2026-08-13, 140 días sin tocar), `historial-entrevistas.md` (0 entrevistas, solo placeholders) y los briefings de Parte 1/Parte 2 de hoy.

| Etapa | Cantidad | Detalles |
|---|---|---|
| Postulado (esperando) | 0 | Sin postulaciones confirmadas como enviadas en ningún registro |
| Referido solicitado | 0 | 0 pedidos de referido documentados como enviados |
| Entrevista programada | 0 | — |
| Entrevistado (esperando resultado) | 0 | — |
| Etapa de oferta | 0 | — |
| Rechazado esta semana | 0 | — |

**Total de postulaciones activas:** 0
**Entrevistas esta semana:** 0

**Lo que sí existe, listo para salir pero sin confirmación de envío:**
- 2 CVs adaptados para Deel ("Country Product Manager - LATAM", score ≥70, generados en agosto) + 1 para VTEX.
- 6 mensajes de reactivación de LinkedIn redactados hoy (Parte 2): Elena Yndurain (Microsoft), Virginia Silvero (Globant), Melina Ruggeri (Salesforce), Maria Jose Trejo Conde (Mercado Libre), Bernardo Manzella (Globant), Pedro Santamarina (Mercado Libre).
- 0 pedidos de referido enviados pese a tener 2 contactos de alto valor identificados (Pedro Santamarina, Bernardo Manzella).

---

## Verificación de Salud del Pipeline

**TU CUELLO DE BOTELLA: Volumen.** Sin postulaciones enviadas esta semana (ni en ninguna semana de los 143 días de sistema).

Con un matiz importante que distingue esto del caso genérico de "cero volumen": **no es un problema de falta de roles 70+.** Ya existen 2 CVs con score ≥70 generados en agosto (Deel) y 1 para VTEX, listos para enviar. La Parte 1 de hoy confirma además que ampliar la búsqueda a 12 empresas Tier 1 no produjo ningún lead nuevo que cumpla el filtro duro (función PM + remoto Argentina/LatAm + vigencia verificable) — expandir la lista de targets no es la palanca correcta todavía.

El cuello de botella real es de **ejecución, no de información**: el mismo patrón se documentó en 20+ corridas consecutivas anteriores (ver `2026-12-30-part3-coaching.md`). Antes de generar más research, antes de expandir `empresas-objetivo.md`, la acción de mayor apalancamiento es sacar del sistema lo que ya está construido — enviar los CVs de Deel (verificando primero que el posting siga abierto) y los mensajes de reactivación.

---

## Coaching de Persona

### Candidato Remoto (activo)

`plan-carrera.md` marca "Remoto excluyente" como filtro duro (actualizado 2026-08-12) — cualquier rol con presencia física regular se descarta sin importar el resto del fit.

- **Parte 1 de hoy aplicó el filtro correctamente:** Nubank (híbrida a nivel compañía), Kavak (AI PM en Buenos Aires pero 3 días/semana en oficina), Notion (99% presencial en EE.UU.) y varios roles US/EMEA-only fueron descartados por modalidad o geografía, no por fit de seniority.
- **Parte 2 de hoy priorizó correctamente empresas remote-friendly confirmadas** en `empresas-objetivo.md` para los 6 mensajes de reactivación: GitLab (100% remota desde su fundación), Deel (full-remote), Mercado Libre, Globant, Microsoft, Salesforce.
- Sin señales de incumplimiento del filtro remoto en ninguna parte revisada hoy.

No aplica ninguna otra persona hoy: `plan-carrera.md` no indica Director+/empleado actual, gap de carrera extendido (el gap real es de ~1 mes, no un gap que active el modo Career Returner), ni trayectoria de founder/CEO.

---

## Coaching de Debilidades de Entrevista

**Sección salteada.** `historial-entrevistas.md` tiene 0 entrevistas registradas (se requieren al menos 3 para generar patrones de debilidad, y el flujo exige 1+ para esta sección). Correrá en cuanto haya una entrevista real debriefeada con `/debrief-entrevista` — lo cual depende, a su vez, de que primero haya postulaciones enviadas y entrevistas agendadas.

---

## Stack de Prioridades de Hoy

1. **Verificar vigencia del posting de Deel ("Country Product Manager - LATAM", jobs.a16z.com) y, si sigue abierto, enviar los 2 CVs ya adaptados** (score ≥70, generados en agosto). La Parte 1 de hoy no pudo verificar esto vía `WebFetch` (host bloqueado en la red de la sesión) — requiere verificación manual del usuario. No necesita research nueva. Confirmar envío con `/rastrear-postulaciones add`.
2. **Enviar los 6 mensajes de reactivación de LinkedIn redactados hoy** (Parte 2) — verificar tratamiento vos/tú por país antes de enviar (Melina Ruggeri y Maria Jose Trejo Conde tienen país sin confirmar en el tracker).
3. **Exportar un CSV fresco de `Connections.csv` desde LinkedIn e importarlo** a `rastreador-conexiones.md` (el actual tiene 140 días de antigüedad). Esto desbloquea detección de conexiones nuevas, seguimiento de aceptaciones y medición real de progreso — varias secciones del sistema llevan 30+ corridas estancadas por esta falta de datos.
4. **Si hay tiempo:** verificar manualmente en careers.globant.com el lead de Globant señalado en Parte 1 (PM Senior-Level, Buenos Aires, remoto — ~350 días de antigüedad, Virginia Silvero y Bernardo Manzella como contactos directos ahí) y evaluar agregar EBANX y dLocal a `empresas-objetivo.md` (ambos reaparecieron en búsquedas de hoy con elegibilidad Argentina/Uruguay explícita, y no están en la lista de targets).

Tiempo estimado: 25-30 minutos
