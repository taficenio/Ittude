# Parte 2: Networking - Viernes, 11 de Diciembre de 2026

**Gate de calidad:** `empresas-objetivo.md`, `plan-carrera.md` y `rastreador-conexiones.md` tienen datos reales (no placeholders) — briefing completo.

**Modo detectado:** MODO REMOTO (plan-carrera.md: "Remoto excluyente — filtro duro"). No aplica Modo Director+/Empleado (función objetivo es Senior IC / Lead-Head, no hay empleo actual que proteger). No aplica Modo Returner (el gap real es de ~1 mes, no un career gap >1 año — ver `plan-carrera.md`, Debilidad 2).

---

## ⚠️ Bloqueo real: no se generaron las 25 solicitudes de conexión como texto final

El skill `/solicitud-conexion` (`.claude/skills/solicitud-conexion/SKILL.md`) es explícito: *"Since Claude cannot search LinkedIn directly, prompt the user with this exact template for each gap company."* Este sistema no tiene acceso a LinkedIn (ni API ni Sales Navigator), y esta corrida es desatendida — no hay nadie para pegar resultados de búsqueda de LinkedIn en el momento.

Fabricar 25 nombres de personas reales en empresas reales, con roles y "connection points" específicos, sin tener esos datos, sería inventar identidades de gente real — exactamente lo que la regla central de este OS prohíbe ("NUNCA fabricar experiencia... NUNCA generar contenido genérico"), aplicada acá a terceros en lugar de al usuario. En lugar de eso, abajo está el plan de asignación (a qué empresas apuntar y cuántas por empresa, ya ponderado por Modo Remoto) y el prompt de research exacto para cada una. Pegá los resultados de LinkedIn y la próxima corrida redacta los 25 mensajes completos.

### Plan de asignación (listo para research) — Lote de 25

Empresas gap = menos de 4 conexiones en `rastreador-conexiones.md`. Ponderado por Modo Remoto: ≥50% del lote a empresas remote-friendly confirmadas (GitLab, Deel, Atlassian, Shopify — marcadas como tales en `empresas-objetivo.md`).

| Empresa | Conexiones actuales | Asignación | Remote-friendly confirmado |
|---|---|---|---|
| GitLab | 0 | 5 | ✅ (100% remota desde su fundación) |
| Deel | 0 | 4 | ✅ (full-remote, infraestructura EOR) |
| Atlassian | 1 | 3 | ✅ (cultura remote-first declarada) |
| Shopify | 0 | 3 | ✅ (remote-first declarado) |
| Nubank | 0 | 4 | — |
| Anthropic | 0 | 3 | — |
| Stripe | 0 | 3 | — |
| **Total** | | **25** | **15/25 = 60%** |

Para cada empresa, corré esta búsqueda en LinkedIn y pegá nombre + rol + headline de algún post reciente (plantilla del skill):

> LinkedIn search: "[Empresa]" AND ("Product Manager" OR "PM" OR "Engineering Manager" OR "Design Lead")
> Necesito [N] personas de [Empresa]: mezcla de 1-2 PMs a tu nivel, 1 PM un nivel arriba, 1 función adyacente (Eng/Design/Data Lead), 1 wildcard (reclutador o alguien que postea activo).

**Prioridad de research:** GitLab, Deel, Nubank y Anthropic primero — son Tier 1 con 0 conexiones y foco directo en tu especialización (GitLab = remote-first maduro, Deel = tu propio patrón de trabajo remoto/contratos internacionales, Anthropic = IA).

### Networking virtual de esta semana (Modo Remoto)

Unirte a **Product School Slack** y a la **comunidad de Lenny (Lenny's Newsletter / Lenny's List)**, y comentar en 2-3 threads relevantes sobre PM/IA esta semana. Esto corre en paralelo al outreach 1:1 de LinkedIn — no lo reemplaza.

---

## Seguimientos (Conexiones Aceptadas en las Últimas 48 Horas)

Ninguna. `rastreador-conexiones.md` no tiene registrada ninguna solicitud de conexión enviada por el sistema (última actualización real: 2026-08-13, importación de CSV de LinkedIn preexistente — no hay un ciclo de outreach activo todavía). No hay nada que mover a "conectada" porque no se mandó nada aún.

---

## Pedidos de Referido y Recordatorios

### Nuevos Pedidos de Referido
Ninguno generado hoy desde esta corrida — `rastreador-conexiones.md` no tiene campo de estado de "pedido de referido enviado/fecha", y no existe `referral-tracker-template.md` en el repo, así que no hay datos para detectar roles postulados en las últimas 48h sin referido (consistente con Parte 1 de hoy: 0 postulaciones enviadas en 124 días).

### Recordatorios (5+ días, sin respuesta)
Ninguno — por el mismo motivo: no hay fecha de envío registrada para ningún pedido de referido, así que no se puede calcular antigüedad. Nota de Parte 1: hay **17 mensajes de referido ya redactados en corridas anteriores que nunca salieron del sistema** — no son candidatos a "recordatorio" porque nunca se enviaron.

### ⚠️ La acción de mayor apalancamiento sigue sin ejecutarse
`rastreador-conexiones.md` ya identificó y rankeó 6 contactos tibios de alta prioridad para `/pedir-referido`, sin necesidad de ninguna búsqueda nueva:

1. **Elena Yndurain** (Microsoft) — Director AI Product Management, el match más directo con tu especialización en IA.
2. **Virginia Silvero** (Globant) — Regional Recruiter Lead, South of LatAm.
3. **Melina Ruggeri** (Salesforce) — LATAM Recruiting Senior Manager.
4. **Maria Jose Trejo Conde** (Mercado Libre) — Regional Talent Acquisition IT Senior Analyst.
5. **Bernardo Manzella** (Globant) — Head of People & Capacity Strategy (AI Studios).
6. **Pedro Alejandro Santamarina** (Mercado Libre) — Sr. Product Development Manager.

Correr `/pedir-referido` para cualquiera de estos 6 convierte mucho más rápido que seguir generando material nuevo (CVs, solicitudes de conexión) que después no sale del sistema.
