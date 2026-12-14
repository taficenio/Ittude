# Parte 2: Networking - Lunes, 14 de Diciembre de 2026

## Gate de Calidad

- `rastreador-conexiones.md`: tiene datos reales (41 conexiones documentadas en 9 empresas), no placeholders. **Pero su última actualización real es 2026-08-13 -- 123 días sin tocar.** No es un gate bloqueante, pero sí el límite real de esta corrida: ningún "aceptado en las últimas 48 horas" puede existir si el archivo no se tocó en 4 meses.
- `empresas-objetivo.md`: tiene datos reales (108 empresas con research), no placeholders de contenido (solo el campo "Prioridad" por completar, que no bloquea). Continúa sin advertencia estructural.
- `plan-carrera.md`: completo, con datos reales. Continúa sin advertencia.

**Conclusión del gate: no bloqueado.** El límite de esta corrida no es falta de contexto, es falta de una fuente de datos fresca de LinkedIn (ver abajo).

## Modo Detectado

**Candidato Remoto** (`plan-carrera.md`: "Remoto excluyente -- filtro duro", actualizado 2026-08-12). No aplica Director+/Empleado (sin empleo actual) ni Returner (gap real confirmado en ~1 mes, no un gap de carrera significativo).

---

## Solicitudes de Conexión (0 en total)

**Bloqueado, por la misma razón documentada en `briefings/2026-12-14-part1-roles.md` de hoy: generar 25 solicitudes de conexión personalizadas requiere 25 personas reales, específicas, que el usuario todavía no sigue en LinkedIn -- y ninguna herramienta de esta sesión tiene acceso de lectura a LinkedIn más allá de lo ya volcado en `rastreador-conexiones.md`.**

Inventar nombres, roles o perfiles para completar el lote de 25 violaría la Regla Clave #1 del sistema ("NUNCA fabricar experiencia... no inventar habilidades, proyectos ni métricas") extendida a personas: una solicitud de conexión a un perfil inventado no es solo inútil, es activamente dañina si en algún momento se intenta enviar. Por eso esta sección queda en cero en vez de rellenarse con contenido genérico.

**Gaps de cobertura reales, documentados y vigentes** (empresas con menos de 4 conexiones de 1er grado en `rastreador-conexiones.md`):
- **0 conexiones (99 de 108 empresas):** incluye los 10 Tier 1 sin cobertura -- Nubank, Anthropic, Deel, Stripe, GitLab, HubSpot, Notion, Duolingo, Kavak, VTEX.
- **1-3 conexiones:** Amazon/AWS (3), Apple (2), Google (2), Salesforce (2), Atlassian (1).

**El único camino real para llenar estos gaps con solicitudes reales:** exportar un `Connections.csv` fresco de LinkedIn e importarlo (comportamiento automático #4 de `CLAUDE.md`: auto-pobla `rastreador-conexiones.md` cruzado contra `empresas-objetivo.md`). Una vez importado, el próximo Parte 2 puede generar el lote real de 25 round-robin, priorizando **Modo Remoto** (≥50% a empresas remote-friendly confirmadas: GitLab, Deel, Automattic, Zapier, Buffer y las marcadas remote-friendly en `empresas-objetivo.md`).

**Networking virtual de esta semana (no requiere CSV, no fabrica personas):**
Unirte a la comunidad de Lenny (Lenny's Newsletter Slack/Substack, foco Product Management) y comentar en 2-3 threads relevantes sobre AI PM o producto en LatAm. Es la única acción de networking de esta sección que se puede ejecutar hoy mismo sin depender de datos que el sistema no tiene.

---

## Seguimientos (Recién Conectados)

Ninguno. `rastreador-conexiones.md` no registra ninguna transición "solicitada → conectada" -- de hecho no registra ninguna *solicitud* enviada todavía (su última actualización real sigue siendo 2026-08-13, 123 días). No hay nada que seguir porque no hay nada que se haya conectado recientemente.

---

## Pedidos de Referido y Recordatorios

### Nuevos Pedidos de Referido

Ninguno nuevo hoy. El disparador para esta sub-sección es "rol postulado en las últimas 48 horas sin referido" -- y el pipeline sigue en 0 postulaciones enviadas (confirmado en `briefings/2026-12-14-part1-roles.md`), así que no hay ningún rol nuevo que necesite un pedido de referido recién armado.

### Recordatorios (5+ días, sin respuesta)

Ninguno aplica. Un recordatorio requiere que exista un pedido *ya enviado* esperando respuesta hace 5+ días. Los 6 pedidos de referido prioritarios de `rastreador-conexiones.md` están **redactados pero nunca enviados** -- no hay "sin respuesta" que recordar porque todavía no salió el primer mensaje. (Mismo hallazgo que Parte 1 de hoy.)

Los 6 contactos y sus borradores completos, listos para enviar, están en `rastreador-conexiones.md` y en `briefings/2026-12-11-briefing.md`:
1. **Elena Yndurain** (Microsoft) -- Director AI Product Management
2. **Virginia Silvero** (Globant) -- Regional Recruiter Lead, South of LatAm
3. **Melina Ruggeri** (Salesforce) -- LATAM Recruiting Senior Manager
4. **Maria Jose Trejo Conde** (Mercado Libre) -- Regional Talent Acquisition IT Senior Analyst
5. **Bernardo Manzella** (Globant) -- Head of People & Capacity Strategy (AI Studios)
6. **Pedro Alejandro Santamarina** (Mercado Libre) -- Sr. Product Development Manager

No se re-redactan hoy para no duplicar contenido ya existente y verificado.

---

## La acción real de hoy (networking)

Esta Parte 2 no tiene outreach nuevo para generar porque el cuello de botella no es de contenido, es de ejecución -- exactamente lo que Parte 1 de hoy ya diagnosticó para el pipeline general. Las dos acciones de mayor apalancamiento disponibles ahora mismo:

1. **Enviar los 6 pedidos de referido ya redactados arriba.** Empezar por Elena Yndurain y Pedro Alejandro Santamarina -- match más directo con la trayectoria real.
2. **Exportar y re-importar un `Connections.csv` fresco de LinkedIn.** Es el único paso que desbloquea solicitudes de conexión nuevas reales en el próximo Parte 2.

Tiempo estimado: 10-15 minutos (enviar 6 mensajes ya escritos) + 5 minutos (exportar CSV).
