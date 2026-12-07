# Parte 3: Pipeline y Coaching - Lunes, 7 de Diciembre de 2026

## Gate de Calidad

- **plan-carrera.md:** tiene datos reales (nivel, modalidad, mercado, debilidades, oferta ideal) -- briefing continúa con normalidad.
- **historial-entrevistas.md:** vacío (0 entrevistas registradas, solo placeholders de template) -- se saltea la sección de Coaching de Debilidades de Entrevista.
- **app-tracker.md:** no existe en el repo. Pipeline armado desde fuentes alternativas: `empresas-objetivo.md`, `rastreador-conexiones.md`, `historial-entrevistas.md` y los briefings de hoy (`part1-roles.md`, `part2-networking.md`).

**Detección de función (desde plan-carrera.md):** Product Manager / Product Owner -- tres caminos abiertos (IC Senior, Lead/Head of Product, especialización en IA), sin orden de preferencia estricto.

---

## Resumen del Pipeline

| Etapa | Cantidad | Detalles |
|---|---|---|
| Postulado (esperando) | 0 | Sin postulaciones enviadas en 120 días de sistema (Semana 18, día 1) |
| Referido solicitado | 0 | 6 conexiones tibias de alta prioridad identificadas, ningún pedido formal enviado todavía |
| Entrevista programada | 0 | -- |
| Entrevistado (esperando resultado) | 0 | -- |
| Etapa de oferta | 0 | -- |
| Rechazado esta semana | 0 | -- |

**Total de postulaciones activas:** 0
**Entrevistas esta semana:** 0

**Nota sobre la fuente de estos datos:** no existe `app-tracker.md`, y `empresas-objetivo.md` no tiene campos de Estado poblados por empresa. Estos números vienen de `historial-entrevistas.md` (0 entrevistas) y de la Parte 1 de hoy (0 postulaciones enviadas, confirmado). Para un tracking preciso de aquí en adelante, ejecutar `/rastrear-postulaciones agregar` apenas se envíe la primera postulación real.

---

## Verificación de Salud del Pipeline

**TU CUELLO DE BOTELLA: Volumen.** Pero no por falta de material -- por falta de envío.

Sin postulaciones aún esta semana (ni en ninguna de las 18 semanas del sistema). El patrón específico de hoy, día 120: el sistema ya tiene **3 CVs verificados (score de cobertura ≥70) y 17 mensajes de networking/referido redactados** de corridas anteriores, esperando acción humana. Esto no es un problema de generación -- las Partes 1 y 2 de hoy confirman que el motor de research y redacción sigue funcionando sin fabricar datos. Es un problema de ejecución: nada de lo ya producido se envió todavía.

Acción concreta para hoy: no generar más material nuevo. Enviar lo que ya existe. Si en los próximos días el volumen de postulados sigue en 0 pese a tener CVs listos, el cuello de botella real deja de ser el sistema y pasa a ser el ritmo de envío -- vale la pena revisar con el usuario si 20-30 minutos diarios alcanzan, o si hace falta bloquear un tiempo específico para "solo enviar".

---

## Coaching de Persona

### Candidato Remoto

`plan-carrera.md` marca "Remoto excluyente" como filtro duro (actualizado 2026-08-12): ningún rol híbrido o presencial se considera, sin importar el resto del fit.

- **Parte 1 (roles) confirmó el filtro funcionando correctamente:** el único lead nuevo de Buenos Aires con rol de producto relevante ("AI Product Manager" en Kavak) fue descartado explícitamente por ser híbrido (3 días de oficina) -- no solo marcado con advertencia, descartado del todo, como indica la regla.
- **Parte 2 (networking) priorizó empresas remote-friendly:** el plan de asignación del próximo batch de 25 solicitudes de conexión pondera ≥50% a empresas remote-first confirmadas (GitLab, Deel, Atlassian, Nubank, Stripe, HubSpot, Anthropic, VTEX -- 52% del batch sugerido).

No hay otras banderas de persona aplicables: no es Director+/empleado (el contrato en Amplifire terminó hace ~1 mes, no está empleado actualmente), ni career returner (el gap real es de ~1 mes, no un gap de carrera), ni founder-a-empleado.

---

## Coaching de Debilidades de Entrevista

Se saltea esta sección: `historial-entrevistas.md` tiene 0 entrevistas registradas (menos del mínimo de 3 para generar coaching de patrones). No hay entrevistas programadas esta semana tampoco.

---

## Stack de Prioridades de Hoy

1. **Enviar los 3 CVs ya verificados.** Son los únicos con score de cobertura ≥70 ya confirmado contra `biblioteca-experiencias.md` -- no requieren más trabajo del sistema, solo el envío humano que viene posponiéndose desde corridas anteriores.
2. **Enviar los 17 mensajes de networking/referido ya redactados.** Misma lógica: material verificado y listo, cero valor en seguir acumulándolo sin enviar.
3. **Correr `/pedir-referido`** para al menos 1-2 de los 6 contactos tibios de alta prioridad que `rastreador-conexiones.md` y la Parte 2 de hoy ya identificaron: Elena Yndurain (Microsoft, Director AI Product Management -- match directo con la especialización en IA), Virginia Silvero (Globant, Regional Recruiter Lead), Melina Ruggeri (Salesforce, LATAM Recruiting Sr Manager), Maria Jose Trejo Conde (Mercado Libre, Regional Talent Acquisition), Bernardo Manzella (Globant, Head of People & Capacity Strategy/AI Studios) o Pedro Alejandro Santamarina (Mercado Libre, Sr. Product Development Manager). Requiere un rol específico como input para cada pedido.
4. **Si hay tiempo:** actualizar `rastreador-conexiones.md` apenas se envíe cualquiera de lo anterior (lleva 116 días sin tocarse, lo cual le impide al sistema ver seguimientos y aceptaciones reales), y ejecutar `/rastrear-postulaciones agregar` para la primera postulación real enviada, para que el pipeline deje de depender de fuentes alternativas.

Tiempo estimado: 20-30 minutos total.
