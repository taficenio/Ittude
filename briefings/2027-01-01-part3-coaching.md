# Parte 3: Pipeline y Coaching - Viernes, 1 de Enero de 2027

## Gate de Calidad

| Archivo | Estado |
|---|---|
| `plan-carrera.md` | OK — datos reales, completo (actualizado 2026-08-12). Detección de persona y coaching proceden. |
| `historial-entrevistas.md` | **VACÍO** — solo placeholders de template, 0 entrevistas registradas desde que arrancó el sistema (2026-08-10). Sección de coaching de debilidades salteada (ver abajo). |
| `app-tracker.md` | No existe. Pipeline armado desde fuentes alternativas: `empresas-objetivo.md`, `rastreador-conexiones.md`, `briefings/2027-01-01-part1-roles.md` y `briefings/2027-01-01-part2-networking.md`. |

---

## Resumen del Pipeline

| Etapa | Cantidad | Detalles |
|---|---|---|
| Postulado (esperando) | 0 | No hay confirmación de ningún envío en 144 días de sistema. |
| Referido solicitado | 0 | `rastreador-conexiones.md` no tiene ningún registro de pedido de referido enviado. |
| Entrevista programada | 0 | — |
| Entrevistado (esperando resultado) | 0 | — |
| Etapa de oferta | 0 | — |
| Rechazado esta semana | 0 | — |

**Total de postulaciones activas:** 0
**Entrevistas esta semana:** 0

**Nota crítica — trabajo listo, no enviado:** el pipeline no está vacío por falta de material. Hay **3 CVs con score de cobertura ≥70 ya generados** (2x Deel — "Country Product Manager - LATAM" — y 1x VTEX, ambos de agosto 2026) y **6 mensajes de reactivación de networking redactados el 2026-12-30**, ninguno con confirmación de envío. El cuello de botella no es investigación ni generación de contenido — es ejecución (apretar "enviar").

---

## Verificación de Salud del Pipeline

**TU CUELLO DE BOTELLA: Volumen (por falta de envío, no por falta de leads).** 0 postulaciones confirmadas esta semana — y en los 144 días desde que arrancó el sistema (2026-08-10). A diferencia del criterio genérico de "expandir la lista de targets", acá el problema no es de información: ya hay 3 CVs con score ≥70 esperando desde agosto y 6 mensajes de reactivación desde el 30/12 sin confirmar envío. **Acción de hoy: enviar esas 3 postulaciones y confirmar/enviar los 6 mensajes — no generar más research ni más CVs hasta que esto salga.**

Contexto adicional de `briefings/2027-01-01-part1-roles.md`: la corrida de hoy (feriado de Año Nuevo) no encontró ningún rol nuevo que cumpla el filtro duro (función PM + elegibilidad remota Argentina/LatAm + vigencia confirmada) entre las 17 empresas revisadas. Esto refuerza que el foco de hoy no es buscar más roles, sino ejecutar sobre lo que ya existe.

---

## Coaching de Persona

### Candidato Remoto (MODO REMOTO activo — confirmado en `plan-carrera.md`, modalidad remota excluyente desde 2026-08-12)

- El escaneo de roles de la Parte 1 respetó el filtro duro: 6 de las 17 empresas revisadas hoy fueron descartadas explícitamente por modalidad híbrida/presencial (Nubank, Kavak) o geografía fuera de Argentina/LatAm/USA/Canadá, sin excepciones.
- La Parte 2 priorizó correctamente empresas remote-friendly confirmadas para el próximo batch de conexiones: 16 de 25 cupos (64%) van a GitLab, Deel, Shopify, Remote.com y Atlassian — supera el piso de 50% del modo remoto.
- No hay acción correctiva pendiente en esta persona — el sistema está aplicando el filtro duro de forma consistente.

*(Career Returner, Director+/Empleado y Founder-a-Empleado no aplican: el gap actual es de ~1 mes — no califica como career gap — y no hay empleo actual ni antecedente de founder en `plan-carrera.md`.)*

---

## Coaching de Debilidades de Entrevista

**Salteado.** `historial-entrevistas.md` no tiene entrevistas registradas (0 desde el inicio del sistema) — no hay datos de debilidades sobre los cuales dar coaching. Esta sección se activa automáticamente después de `/debrief-entrevista` en la primera entrevista real.

---

## Stack de Prioridades de Hoy

1. **Enviar las 3 postulaciones ya listas** (2x Deel "Country Product Manager - LATAM", 1x VTEX, CVs con score ≥70 desde agosto 2026). Es la acción de mayor apalancamiento del sistema hoy — convierte trabajo ya hecho en pipeline real. Después de cada envío, correr `/rastrear-postulaciones agregar` para que el briefing de mañana ya tenga datos reales.
2. **Confirmar o enviar los 6 mensajes de reactivación redactados el 2026-12-30.** Si ya se enviaron, actualizar `rastreador-conexiones.md` con la fecha para que el briefing pueda detectar seguimientos automáticamente.
3. **Correr `/pedir-referido` para al menos 2 de los 6 contactos prioritarios** ya identificados en `rastreador-conexiones.md` (sin research adicional necesario): Elena Yndurain (Microsoft, Director AI Product Management) y Virginia Silvero (Globant, Regional Recruiter Lead).
4. **Si hay tiempo:** correr las 6 búsquedas de LinkedIn pendientes de la tabla de `briefings/2027-01-01-part2-networking.md` para desbloquear el próximo batch de 25 solicitudes de conexión.

Tiempo estimado: 25 minutos (dentro del presupuesto diario de 20-30 minutos del sistema).
