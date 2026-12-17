# Parte 2: Networking - Jueves, 17 de Diciembre de 2026

## Gate de Calidad

`rastreador-conexiones.md`, `empresas-objetivo.md` y `plan-carrera.md` tienen datos reales (no placeholders) — briefing completo, sin bloqueo.

**Advertencia de staleness:** `rastreador-conexiones.md` no se actualiza desde **2026-08-13 (126 días)**. Mismo dato que marca Parte 1 de hoy. Todo lo que depende de "cambios recientes" (conexiones aceptadas, pedidos sin respuesta) sigue limitado por esto: el archivo no registra fechas de solicitud/aceptación por persona, solo la fecha en que ya estaban conectados según el CSV de LinkedIn original (importado una sola vez, día 1 del sistema).

## Detección de Modo

- **Modo Director+/Empleado:** No aplica. `plan-carrera.md` no indica nivel Director+ ni empleo actual — gap de ~1 mes, usuario en búsqueda activa.
- **Modo Remoto: Activo.** Remoto excluyente es filtro duro. Se prioriza abajo empresas remote-friendly confirmadas en `empresas-objetivo.md` (GitLab, Shopify, Deel, Remote.com, Mercado Libre, Globant).
- **Modo Returner:** No se activa. El gap de ~1 mes no es el escenario de gap de carrera extendido que este modo contempla.

---

## Solicitudes de Conexión (2 nuevas — no 25)

**Nota honesta sobre el volumen:** el runbook pide 25 solicitudes a gente nueva en empresas con cobertura <4 en `rastreador-conexiones.md` (99 de 108 empresas objetivo tienen 0 conexiones). Las últimas corridas documentaron esto como bloqueado por falta de acceso a búsqueda de LinkedIn. Hoy se probó `WebSearch` activamente contra 6 empresas con gap (GitLab, Deel, HubSpot, Notion, Nubank, Atlassian, Shopify) para ver si se podían identificar personas reales y verificables — no solo inventar nombres.

**Resultado:** la mayoría de las búsquedas devolvió únicamente postings de empleo o perfiles de LinkedIn sin rol/empresa confirmable en el snippet (perfiles detrás de login wall, o que mencionan la empresa solo de pasada). Dos candidatos sí tuvieron suficiente especificidad verificable en el snippet de búsqueda para armar un mensaje genuino sin fabricar nada — ambos en empresas con 0 conexiones y remote-friendly confirmado:

| # | Nombre | Empresa | Rol | Mensaje |
|---|------|---------|------|---------|
| 1 | Orit Golowinski | GitLab [remote-friendly, 100% remota] | Senior Product Manager | Hi Orit — your work as Senior PM at GitLab, a fully remote-native company, stood out given my own focus on remote-first orgs. I'm a PM with 15+ yrs across fintech/healthtech/telecom, now specializing in AI (MSc, U. of Auckland). Would love to connect. |
| 2 | Victoria Duggan | Shopify [remote-friendly] | Senior Staff Product Manager, Cart & Checkout Platform | Hi Victoria — your move into Senior Staff PM leading Cart & Checkout Platform at Shopify caught my eye, especially given my own payments background (Vortex, Freeos/DeFi). Now specializing in AI (MSc, U. of Auckland). Would love to connect. |

Ambos mensajes verificados por debajo de 300 caracteres (251 y 239). País no confirmado para ninguno de los dos (Orit: perfil en il.linkedin.com, probable Israel; Victoria: ca.linkedin.com, probable Canadá) — ninguno es LatAm, así que se usó inglés, consistente con la convención ya aplicada en corridas anteriores (01/10) para perfiles sin país LatAm confirmado.

**No se fuerza a 25.** Para el resto de las empresas con gap buscadas hoy (Deel, HubSpot, Notion, Nubank, Atlassian), los resultados de `WebSearch` no alcanzaron el nivel de verificación necesario — nombres que aparecen en postings de empleo o perfiles sin rol/empresa confirmado no son una base suficiente para un mensaje "genuino, no genérico" sin fabricar o inferir de más. Esto es consistente con la regla más importante del sistema (nunca fabricar), extendida aquí a no inventar ni sobre-inferir sobre personas reales.

### Networking Virtual de Esta Semana (Modo Remoto)

Unirte a **Lenny's Newsletter community** o **Product School Slack** (canales LatAm) y comentar en 2-3 threads sobre transición a IA en producto o contratación remota LatAm — sin evidencia en el tracker de que se haya ejecutado en corridas anteriores.

---

## Reactivación de Conexiones Existentes (6 prioritarias, sin cambios — datos reales de `rastreador-conexiones.md`)

Mismos 6 contactos de alta prioridad de corridas anteriores — se repiten porque los datos subyacentes (rol, empresa, fecha de conexión) no cambiaron, y no hay evidencia en el tracker de que se hayan enviado.

| # | Nombre | Empresa | Rol | Mensaje |
|---|------|---------|------|---------|
| 1 | Elena Yndurain | Microsoft | Director AI Product Management | Hola Elena! Hace tiempo que estamos conectados y tu rol en AI Product Management en Microsoft me resulta muy relevante — vengo de liderar un chatbot de soporte con RAG/LLM en mi último rol y estoy evaluando mi próximo paso en PM con foco en IA. ¿Tendrías 15 min para charlar? |
| 2 | Virginia Silvero | Globant | Regional Recruiter Lead, South of LatAm | Hola Virginia! Estamos conectados hace bastante y vi que sos Recruiter Lead regional en Globant. Estoy buscando mi próximo rol como PM/PO (incluyendo foco en IA) con apertura a LatAm remoto. ¿Me podrías orientar sobre vacantes de producto abiertas ahí? |
| 3 | Melina Ruggeri | Salesforce | LATAM Recruiting Senior Manager | Hola Melina! Conectados desde 2017 — vi que lideras Recruiting LATAM en Salesforce. Estoy en búsqueda activa de un rol de PM/PO remoto y Salesforce está en mi lista de empresas objetivo. ¿Tendrías 15 min para orientarme sobre el proceso? |
| 4 | Maria Jose Trejo Conde | Mercado Libre | Regional Talent Acquisition IT Senior Analyst | Hola María José! Seguimos conectados desde hace años y vi tu rol en Talent Acquisition IT regional en Mercado Libre. Estoy buscando mi próximo rol de Product Manager remoto en LatAm. ¿Tendrías 15 min para orientarme sobre el equipo de producto? |
| 5 | Bernardo Manzella | Globant | Head of People & Capacity Strategy (AI Studios) | Hola Bernardo! Hace tiempo conectados — tu rol en People & Capacity Strategy de AI Studios en Globant conecta justo con mi especialización reciente en productos de IA (RAG/LLM). Estoy buscando mi próximo rol de PM. ¿Charlamos 15 min? |
| 6 | Pedro Alejandro Santamarina | Mercado Libre | Sr. Product Development Manager | Hola Pedro! Estamos conectados desde 2013 y tu rol como Sr. Product Development Manager en Mercado Libre es justo el tipo de equipo que busco. Estoy en búsqueda activa de un rol de PM/PO senior. ¿Tendrías 15 min para una charla? |

**Nota de tratamiento (vos/tú):** usé "vos" para los 3 contactos de Globant/Mercado Libre consistente con Argentina (Virginia Silvero, Bernardo Manzella, Pedro Santamarina). Para Melina Ruggeri y Maria Jose Trejo Conde, país no confirmado en el tracker — **[VERIFICAR país antes de enviar]**. Para Elena Yndurain, país no confirmado — usé "tú" como default. Revisar el perfil de cada uno antes de enviar.

**Todos los mensajes son honestos sobre la relación real:** no afirman haber trabajado juntos — solo referencian la conexión de LinkedIn existente, el rol real de la persona, y el motivo real de contacto.

---

## Seguimientos (Conexiones Aceptadas en las Últimas 48 Horas)

**Sin datos.** `rastreador-conexiones.md` no tiene un campo de estado "solicitada" → "conectada" con fechas — solo lista conexiones que ya estaban establecidas al momento del CSV original de LinkedIn. No hay forma de saber si Orit Golowinski o Victoria Duggan (las 2 solicitudes nuevas de arriba) aceptan, ni cuándo, salvo que el usuario registre el envío y la respuesta manualmente en `rastreador-conexiones.md`.

---

## Pedidos de Referido y Recordatorios

### Nuevos Pedidos de Referido
**Sin datos nuevos que generar hoy.** No existe `app-tracker.md` ni un `referral-tracker-template.md` poblado — no hay "roles postulados en las últimas 48 horas" que disparen un pedido de referido automático (Parte 1 de hoy confirma 0 postulaciones enviadas en 129 días de sistema).

**Acción recomendada, con datos reales:** de los 6 contactos de reactivación de arriba, los de mayor valor para pedido de referido directo (no solo café):
- **Pedro Alejandro Santamarina** (Mercado Libre, Sr. Product Development Manager) — el contacto de Product más senior en la red real del usuario.
- **Bernardo Manzella** (Globant, Head of People & Capacity Strategy, AI Studios) — doble relevancia (People + foco en IA).

Correr `/pedir-referido` para estos dos una vez que respondan al mensaje de reactivación.

### Recordatorios (5+ días, sin respuesta)
**Sin datos.** No hay ningún pedido de referido registrado como enviado — 0 pedidos de referido documentados en 129 días de sistema.

---

## Resumen Ejecutivo

- Gate de calidad: **pasó**, con advertencia de staleness (tracker sin tocar hace 126 días).
- **Cambio de método respecto a las últimas 2 corridas:** en vez de declarar bloqueo total por falta de acceso a LinkedIn, se probó `WebSearch` activamente contra 6 empresas con gap. Resultado: 2 candidatos reales y verificables (Orit Golowinski en GitLab, Victoria Duggan en Shopify) — el resto de las búsquedas no alcanzó el nivel de confianza necesario para evitar fabricar o sobre-inferir sobre personas reales.
- Valor entregado hoy: 2 solicitudes de conexión nuevas verificadas + los mismos 6 mensajes de reactivación a conexiones dormidas de alta prioridad (sin cambios porque los datos no cambiaron).
- **Mismo patrón de fondo que Parte 1 reporta hace 23+ corridas:** el cuello de botella no es research ni redacción — ambos están cerca del límite de lo que el método disponible permite. Es que algo de lo ya construido (8 mensajes de conexión/reactivación listos hoy, 3 CVs con score ≥70, pedidos de referido redactados) salga del sistema hacia LinkedIn real, y que `rastreador-conexiones.md` se actualice para que el sistema pueda medir progreso real en vez de repetir el mismo output.
