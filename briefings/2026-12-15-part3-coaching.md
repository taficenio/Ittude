# Parte 3: Pipeline y Coaching - Martes, 15 de Diciembre de 2026

## Gate de Calidad

1. **`plan-carrera.md`** — tiene datos reales (no placeholders): nivel (PM/PO senior, con apertura a Lead/Head o especialización en IA), mercado (Argentina/LatAm/USA/Canadá), modalidad (remoto excluyente, filtro duro), oferta ideal y análisis de debilidades completos. **Pasa — briefing completo, no bloquea.**
2. **`historial-entrevistas.md`** — solo placeholders de template (0 entrevistas registradas). **Se saltea la sección de Coaching de Debilidades de Entrevista** (no bloquea el resto del briefing).
3. **`app-tracker.md`** — no existe en el repo. Pipeline armado desde fuentes alternativas: `empresas-objetivo.md` (generado 2026-08-10, sin campos de Estado poblados por postulación), `rastreador-conexiones.md` (última actualización real: 2026-08-13 — 124 días sin tocar) e `historial-entrevistas.md` (0 registros). Mismas fuentes y misma advertencia de staleness que ya documentaron Parte 1 y Parte 2 hoy.

**Función objetivo detectada** (`plan-carrera.md`): Product Manager / Product Owner — abierto entre IC senior, liderazgo (Lead/Head of Product) y especialización en IA. Benchmarks de pipeline y drills de esta sección se calibran sobre esa función amplia de PM/PO.

---

## Resumen del Pipeline

| Etapa | Cantidad | Detalles |
|---|---|---|
| Postulado (esperando) | 0 | — |
| Referido solicitado | 0 | 6 mensajes de reactivación redactados en `rastreador-conexiones.md` (Parte 2 de hoy), sin confirmación de envío registrada |
| Entrevista programada | 0 | — |
| Entrevistado (esperando resultado) | 0 | — |
| Etapa de oferta | 0 | — |
| Rechazado esta semana | 0 | — |

**Total de postulaciones activas:** 0
**Entrevistas esta semana:** 0

**Nota de contexto que el conteo de arriba no captura:** el sistema ya tiene **3 CVs con score de cobertura ≥70 listos para enviar** (2x Deel, 1x VTEX, generados en corridas anteriores — ver `briefings/2026-10-05-part1-roles.md` y briefings posteriores) y **6 contactos de reactivación reales y redactados** (Parte 2 de hoy: Elena Yndurain, Virginia Silvero, Melina Ruggeri, Maria Jose Trejo Conde, Bernardo Manzella, Pedro Alejandro Santamarina). Ninguno de los dos registra una acción externa confirmada todavía.

---

## Verificación de Salud del Pipeline

**TU CUELLO DE BOTELLA: Volumen.** Cero postulaciones enviadas esta semana (y en las 19 semanas del sistema completo — 128 días desde el inicio).

A diferencia del texto estándar de este cuello de botella, el problema **no es falta de roles con score ≥70** — ya existen 3 CVs verificados listos (2x Deel, 1x VTEX). El cuello de botella real es que ese trabajo ya construido no sale del sistema hacia una postulación real. Acción de hoy: enviar al menos 2 de esas 3 postulaciones ya adaptadas, y registrar cada envío con `/rastrear-postulaciones agregar` para que el pipeline deje de reportar cero. Expandir la lista de targets o ajustar criterios en `plan-carrera.md` **no aplica todavía** — eso sería relevante recién si se agotan los 3 roles ≥70 ya identificados sin conseguir avanzar ninguno.

---

## Coaching de Persona

**Modo detectado: Candidato Remoto** (`plan-carrera.md`: "Remoto excluyente — filtro duro", actualizado 2026-08-12).

- El escaneo de roles de Parte 1 de hoy confirma que el filtro se aplicó correctamente: **Kavak** ("AI Product Manager", explícitamente híbrido con 3 días de oficina) y **Salesforce** ("Product Manager | Corporate Strategy", marcado "In-Office") quedaron descartados de entrada por modalidad, no por falta de fit — esto es exactamente el comportamiento esperado del filtro duro.
- Parte 2 de hoy confirma que el networking prioriza empresas remote-friendly (GitLab, Deel, Atlassian, HubSpot, Notion, Remote.com) y sumó la sugerencia de comunidades virtuales (Lenny's, Product School) como complemento dado el filtro remoto excluyente.
- No aplican los demás modos de persona: no hay gap de carrera significativo (el gap real es de ~1 mes, ya resuelto en `plan-carrera.md` y `qa-master.md`), no hay empleo actual que proteger (modo Director+/Empleado no aplica), y no hay historial de founder.

---

## Coaching de Debilidades de Entrevista

**Salteado.** `historial-entrevistas.md` tiene 0 entrevistas registradas (solo placeholders de template) — menos de 3 entrevistas, no hay patrones de debilidad sobre los cuales dar coaching. Esta sección se activa automáticamente una vez que haya al menos 3 entrevistas reales registradas vía `/debrief-entrevista`.

---

## Stack de Prioridades de Hoy

1. **Enviar los 2 pedidos de referido de mayor apalancamiento ya redactados.** Elena Yndurain (Microsoft, Director AI Product Management) y Pedro Alejandro Santamarina (Mercado Libre, Sr. Product Development Manager) — ambos ya tienen mensaje listo en `rastreador-conexiones.md` / Parte 2 de hoy. Cero investigación pendiente, solo ejecutar.
2. **Enviar al menos 2 de los 3 CVs ya verificados (score ≥70).** 2x Deel, 1x VTEX. Al enviar cada uno, correr `/rastrear-postulaciones agregar` para que el pipeline empiece a reflejar actividad real.
3. **Enviar los 4 mensajes de reactivación restantes** (Virginia Silvero, Melina Ruggeri, Maria Jose Trejo Conde, Bernardo Manzella) — confirmar tratamiento vos/tú contra el perfil de LinkedIn de cada uno antes de enviar (marcado [VERIFICAR] en Parte 2 de hoy para Melina Ruggeri y Maria Jose Trejo Conde).
4. **Si hay tiempo:** exportar un CSV fresco de `Connections.csv` desde LinkedIn para reactivar `rastreador-conexiones.md` (124 días sin actualizar) y destrabar la generación de las 25 solicitudes de conexión nuevas que Parte 2 reporta bloqueadas.

Tiempo estimado: 25-30 minutos total.
