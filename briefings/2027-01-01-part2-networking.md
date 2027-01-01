# Parte 2: Networking - Viernes, 1 de Enero de 2027

## Detección de Modo (desde `plan-carrera.md`)

- **Función objetivo:** Product Manager / Product Owner (amplio, no limitado a AI PM).
- **Modalidad:** Remoto excluyente → **MODO REMOTO activo.**
- **MODO DIRECTOR+/EMPLEADO:** no aplica — el usuario no está en nivel Director+ y el gap de empleo actual (~1 mes desde Amplifire) indica búsqueda activa, no empleo actual.
- **MODO RETURNER:** no aplica — el gap real es de ~1 mes (corregido el 2026-08-11), no un career gap de 1+ año. No se activa reactivación de red dormida por este criterio.

## Gate de Calidad

| Archivo | Estado |
|---|---|
| `empresas-objetivo.md` | OK — datos reales, 108 empresas, research completo. |
| `plan-carrera.md` | OK — datos reales, completo. |
| `rastreador-conexiones.md` | OK (no vacío) pero **desactualizado: última actualización real 2026-08-13 — 141 días sin tocar.** No tiene campos de fecha/estado de envío ("solicitud enviada" / "conectado") para ninguna persona — solo lista conexiones de 1er grado ya existentes con "Próxima acción". Esto bloquea dos secciones de este briefing (ver abajo). |

Briefing **continúa** (no se detiene) porque ningún archivo requerido está vacío o es solo placeholder — pero dos de las tres secciones automáticas no pudieron producir contenido real, explicado abajo en vez de generar datos inventados.

---

## ⚠️ Bloqueador: Solicitudes de Conexión Nuevas (0 generadas, no 25)

El skill `/solicitud-conexion` especifica explícitamente: *"LinkedIn search results or people list for gap companies. Since Claude cannot search LinkedIn directly, prompt the user with this exact template for each gap company."* Esta corrida es 100% desatendida, sin conector de LinkedIn ni navegador, y no hay ningún listado de personas provisto por el usuario en el repo.

Generar 25 solicitudes con nombres, títulos y "proof of research" (posts, logros específicos) sin datos reales de LinkedIn sería **fabricar personas o atribuirles actividad inventada** — exactamente lo que la regla central de este OS prohíbe ("NUNCA fabricar experiencia... habilidades, proyectos ni métricas", extendido aquí a inventar terceros). Por eso esta sección no produce una tabla de 25 mensajes falsos. En su lugar: el plan de asignación y las búsquedas listas para correr.

### Gaps de cobertura identificados (<4 conexiones en `rastreador-conexiones.md`)

99 de 108 empresas objetivo tienen **0 conexiones** (incluyendo 10 de las 13 Tier 1: Nubank, Anthropic, Deel, Stripe, GitLab, HubSpot, Notion, Duolingo, Kavak, VTEX). Además: Amazon (3), Apple (2), Google (2), Salesforce (2), Atlassian (1). Globant (16), Mercado Libre (16) y Microsoft (5) **no son gaps**.

### Asignación propuesta para el próximo batch de 25 (round-robin, ≥50% en empresas remote-friendly confirmadas por MODO REMOTO)

| Empresa | Cupo | Por qué | Remote-friendly confirmado |
|---|---|---|---|
| GitLab | 6 | Tier 1, 0 conexiones, 100% remota desde fundación | Sí |
| Deel | 5 | Tier 1, 0 conexiones, full-remote nativo | Sí |
| Shopify | 4 | Tier 2, 0 conexiones, remote-first declarado | Sí |
| Remote.com | 4 | Tier 3, 0 conexiones, misma lógica que Deel (EOR remoto) | Sí |
| Anthropic | 3 | Tier 1, 0 conexiones, máxima afinidad con especialización en IA | Parcial (remoto limitado) |
| Atlassian | 3 | Tier 1, solo 1 conexión, cultura remote-first confirmada en company-intel | Sí |

16/25 (64%) en empresas remote-friendly confirmadas — cumple el piso de 50% del MODO REMOTO.

### Búsquedas para correr y pegar acá (plantilla exacta del skill, una por empresa)

Para cada empresa de la tabla:
```
LinkedIn search: "[Empresa]" AND ("Product Manager" OR "PM" OR "Engineering Manager" OR "Design Lead")

Necesito [N] personas de [Empresa]. Mezcla de:
- 1-2 PMs en tu mismo nivel (Senior PM, PM)
- 1 PM un nivel arriba (Director, Group PM)
- 1 función adyacente (Eng Manager, Design Lead, Data Lead)
- 1 wildcard (reclutador, PM de otro equipo, alguien que postea activamente)

Para cada persona: nombre, título, y si tiene posts recientes o background compartido (escuela, empresa pasada, ciudad).
```

Con esos resultados pegados, el próximo `/solicitud-conexion` puede generar los 25 mensajes reales con proof-of-research genuino.

### Networking virtual de esta semana (MODO REMOTO)

- Unirte al **Slack de Product School** y comentar en 2-3 threads relevantes sobre PM/AI.
- Unirte a la **comunidad de Lenny** y comentar en 2-3 threads relevantes.

---

## Seguimientos (Conexiones Aceptadas en las Últimas 48 Horas)

**Ninguno para reportar.** `rastreador-conexiones.md` no tiene campos de fecha de envío ni de cambio de estado ("solicitada" → "conectada") para ninguna entrada — solo lista las conexiones de 1er grado que ya existían al momento de la importación del CSV (2026-08-13). No hay forma de detectar una transición reciente sin ese dato. Si se empiezan a enviar solicitudes del batch de arriba, registrar fecha de envío en el tracker para que esta sección funcione en corridas futuras.

---

## Nudges de Referidos

**Ninguno para reportar — sin datos de pedidos de referido enviados.**

- `template-rastreador-referidos.md` (plantilla de referidos en `plantillas/`) está completamente vacía — solo placeholders, ningún rol activo cargado.
- `rastreador-conexiones.md` no tiene ningún registro de "pedido de referido enviado" con fecha, para ninguna persona.
- Según `briefings/2027-01-01-part1-roles.md`: 0 postulaciones confirmadas enviadas en las últimas 48 horas → no corresponde generar nuevos pedidos de referido por esa vía tampoco.

**Recomendación manual pendiente (ya señalada por el sistema en corridas anteriores, reiterada acá por urgencia):** activar vía `/pedir-referido` a los 6 contactos de mayor prioridad ya identificados en `rastreador-conexiones.md`, todos conexiones de 1er grado existentes sin pedido enviado aún:

1. Elena Yndurain (Microsoft) — Director AI Product Management
2. Virginia Silvero (Globant) — Regional Recruiter Lead, South of LatAm
3. Melina Ruggeri (Salesforce) — LATAM Recruiting Senior Manager
4. Maria Jose Trejo Conde (Mercado Libre) — Regional Talent Acquisition IT Senior Analyst
5. Bernardo Manzella (Globant) — Head of People & Capacity Strategy (AI Studios)
6. Pedro Alejandro Santamarina (Mercado Libre) — Sr. Product Development Manager

---

## Acción Requerida del Usuario (para desbloquear la próxima corrida)

1. Correr las 6 búsquedas de LinkedIn de la tabla de arriba y pegar los resultados (o ejecutar `/solicitud-conexion` manualmente con esos datos) — sin esto, el batch de 25 solicitudes seguirá bloqueado.
2. Completar `rastreador-conexiones.md` con fecha de envío cada vez que se manda una solicitud, para que "Seguimientos" y "Nudges de Referidos" puedan funcionar automáticamente.
3. Considerar correr `/pedir-referido` para los 6 contactos de alta prioridad listados arriba — es la acción de mayor apalancamiento pendiente hace varios días.
