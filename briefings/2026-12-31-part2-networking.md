# Parte 2: Networking - Jueves, 31 de Diciembre de 2026

## Gate de Calidad

`rastreador-conexiones.md`, `empresas-objetivo.md` y `plan-carrera.md` tienen datos reales (no placeholders) — briefing completo, sin bloqueo.

**Advertencia de staleness:** `rastreador-conexiones.md` no se actualiza desde **2026-08-13 (140 días)**. Mismo dato que marca Parte 1 de hoy (143 días de sistema, 0 postulaciones enviadas confirmadas). Todo lo que depende de "cambios recientes" (conexiones aceptadas, pedidos sin respuesta) sigue limitado por esto: el archivo no registra fechas de solicitud/aceptación por persona, solo la fecha en que ya estaban conectados según el CSV original de LinkedIn (importado una sola vez, día 1 del sistema, 2026-08-13).

## Detección de Modo

- **Modo Director+/Empleado:** No aplica. `plan-carrera.md` no indica nivel Director+ ni empleo actual — gap real ~1 mes, usuario en búsqueda activa.
- **Modo Remoto: Activo.** `plan-carrera.md` marca "Remoto excluyente" como filtro duro (actualizado 2026-08-12). Se prioriza abajo empresas remote-friendly confirmadas en `empresas-objetivo.md`: GitLab (100% remota desde su fundación), Deel (full-remote), Mercado Libre, Globant, Microsoft, Salesforce.
- **Modo Returner:** No se activa. El gap real es de ~1 mes — no es el escenario de gap de carrera extendido que este modo contempla.

---

## Solicitudes de Conexión Nuevas (0 — no 25)

**Intento honesto, no bloqueo por defecto.** Se corrió `WebSearch` hoy contra 2 empresas de gap de cobertura no probadas en corridas recientes — **Shopify** (Tier 2, SaaS remote-friendly declarado, 0 conexiones) y **GitHub** (Tier 2, SaaS remote-friendly/Microsoft, 0 conexiones) — buscando personas reales e identificables en Argentina/LatAm para armar mensajes de conexión genuinos.

**Resultado: ningún candidato alcanzó el nivel de verificación necesario para redactar un mensaje sin fabricar o sobre-inferir sobre una persona real.**
- **Shopify:** `site:linkedin.com/in` con "Shopify Argentina OR LatAm Product Manager OR recruiter OR talent acquisition" devolvió 19 perfiles. Los únicos vínculos con Shopify encontrados son de una agencia partner (VNStudios, Shopify Premier Partner) y un PM de agencia que trabaja proyectos de ecommerce sobre Shopify como cliente — **ningún empleado directo de Shopify** identificado en Argentina/LatAm. Sin match.
- **GitHub:** la misma búsqueda equivalente devolvió 20 perfiles argentinos y chilenos — reclutadores de tech/startups, PMs en otras empresas, y menciones de GitHub solo como skill o referencia de proyecto (no como empleador). **Ningún perfil identificado como trabajando actualmente en GitHub** en Argentina/LatAm. Sin match confiable.

**No se generan solicitudes nuevas hoy.** Fabricar nombres o inferir de más sobre personas reales a partir de snippets ambiguos violaría la regla central del sistema ("nunca fabricar"). Esto es consistente con el patrón documentado en 30+ corridas anteriores (ver `2026-12-30-part2-networking.md`: Duolingo/Figma; `2026-12-28-part2-networking.md`: Notion/VTEX; `2026-12-23-part2-networking.md`: HubSpot/Kavak; `2026-12-22-part2-networking.md`: Stripe/Atlassian; `2026-12-21-part2-networking.md`: Nubank/Anthropic/Deel/GitLab): la vía real para desbloquear esta sección es que el usuario exporte un CSV fresco de LinkedIn (`Connections.csv`) — con acceso real a su red, no a búsqueda web pública — y lo importe a `rastreador-conexiones.md`.

Con la corrida de hoy, ya se probaron sin éxito 14 empresas distintas de gap de cobertura (Nubank, Anthropic, Deel×2, GitLab×2, Stripe, Atlassian, HubSpot, Kavak, Notion, VTEX, Duolingo, Figma, Shopify, GitHub) — las 13 empresas de Tier 1 quedan todas probadas al menos una vez, más 3 de Tier 2, sin ningún match verificable vía búsqueda web pública.

### Networking Virtual de Esta Semana (Modo Remoto)

Unirte a **Lenny's Newsletter community** o **Product School Slack** (canales LatAm) y comentar en 2-3 threads sobre transición a IA en producto o contratación remota LatAm — sin evidencia en el tracker de que se haya ejecutado en corridas anteriores. Repetida de días previos porque sigue siendo la acción de mayor apalancamiento disponible sin bloqueo de red ni necesidad de verificación de personas.

---

## Reactivación de Conexiones Existentes (6 prioritarias, datos reales de `rastreador-conexiones.md`)

Mismos 6 contactos de alta prioridad de corridas anteriores — se repiten porque los datos subyacentes (rol, empresa, fecha de conexión) no cambiaron, y `rastreador-conexiones.md` no registra evidencia de que se hayan enviado.

| # | Nombre | Empresa | Rol | Mensaje |
|---|------|---------|------|---------|
| 1 | Elena Yndurain | Microsoft | Director AI Product Management | Hola Elena! Hace tiempo que estamos conectados y tu rol en AI Product Management en Microsoft me resulta muy relevante — vengo de liderar un chatbot de soporte con RAG/LLM en mi último rol y estoy evaluando mi próximo paso en PM con foco en IA. ¿Tendrías 15 min para charlar? |
| 2 | Virginia Silvero | Globant | Regional Recruiter Lead, South of LatAm | Hola Virginia! Estamos conectados hace bastante y vi que sos Recruiter Lead regional en Globant. Estoy buscando mi próximo rol como PM/PO (incluyendo foco en IA) con apertura a LatAm remoto. ¿Me podrías orientar sobre vacantes de producto abiertas ahí? |
| 3 | Melina Ruggeri | Salesforce | LATAM Recruiting Senior Manager | Hola Melina! Conectados desde 2017 — vi que lideras Recruiting LATAM en Salesforce. Estoy en búsqueda activa de un rol de PM/PO remoto. ¿Tendrías 15 min para orientarme sobre el proceso? |
| 4 | Maria Jose Trejo Conde | Mercado Libre | Regional Talent Acquisition IT Senior Analyst | Hola María José! Seguimos conectados desde hace años y vi tu rol en Talent Acquisition IT regional en Mercado Libre. Estoy buscando mi próximo rol de Product Manager remoto en LatAm. ¿Tendrías 15 min para orientarme sobre el equipo de producto? |
| 5 | Bernardo Manzella | Globant | Head of People & Capacity Strategy (AI Studios) | Hola Bernardo! Hace tiempo conectados — tu rol en People & Capacity Strategy de AI Studios en Globant conecta justo con mi especialización reciente en productos de IA (RAG/LLM). Estoy buscando mi próximo rol de PM. ¿Charlamos 15 min? |
| 6 | Pedro Alejandro Santamarina | Mercado Libre | Sr. Product Development Manager | Hola Pedro! Estamos conectados desde 2013 y tu rol como Sr. Product Development Manager en Mercado Libre es justo el tipo de equipo que busco. Estoy en búsqueda activa de un rol de PM/PO senior. ¿Tendrías 15 min para una charla? |

**Nota de tratamiento (vos/tú):** "vos" para los 3 contactos de Globant/Mercado Libre consistente con Argentina (Virginia Silvero, Bernardo Manzella, Pedro Santamarina). Para Melina Ruggeri y Maria Jose Trejo Conde, país no confirmado en el tracker — **[VERIFICAR país antes de enviar]**. Para Elena Yndurain, país no confirmado — se usó "tú" como default. Revisar el perfil de cada uno antes de enviar.

**Todos los mensajes son honestos sobre la relación real:** no afirman haber trabajado juntos — solo referencian la conexión de LinkedIn existente, el rol real de la persona, y el motivo real de contacto.

---

## Seguimientos (Conexiones Aceptadas en las Últimas 48 Horas)

**Sin datos.** `rastreador-conexiones.md` no tiene un campo de estado "solicitada" → "conectada" con fechas — solo lista conexiones que ya estaban establecidas al momento del CSV original de LinkedIn (2026-08-13). No hay forma de detectar una aceptación de las últimas 48 horas sin un CSV más reciente.

---

## Pedidos de Referido y Recordatorios

### Nuevos Pedidos de Referido
**Sin datos nuevos que generar hoy.** `template-rastreador-referidos.md` sigue en estado template (sin instancias completadas), y Parte 1 de hoy confirma 0 postulaciones enviadas en 143 días de sistema — no hay "rol postulado en las últimas 48 horas" que dispare el flujo automático de pedido de referido.

**Acción recomendada, con datos reales (sin cambios respecto a corridas anteriores):** de los 6 contactos de reactivación de arriba, los de mayor valor para pedido de referido directo (no solo café):
- **Pedro Alejandro Santamarina** (Mercado Libre, Sr. Product Development Manager) — el contacto de Product más senior en la red real del usuario.
- **Bernardo Manzella** (Globant, Head of People & Capacity Strategy, AI Studios) — doble relevancia (People + foco en IA).

Correr `/pedir-referido` para estos dos una vez que respondan al mensaje de reactivación de arriba.

### Recordatorios (5+ días, sin respuesta)
**Sin datos.** No hay ningún pedido de referido registrado como enviado en `rastreador-conexiones.md` — 0 pedidos de referido documentados en 143 días de sistema, por lo que no hay "sin respuesta" que recordar.

---

## Resumen Ejecutivo

- Gate de calidad: **pasó**, con advertencia de staleness (tracker sin tocar hace 140 días).
- Se probó activamente `WebSearch` hoy contra 2 empresas de gap de cobertura no probadas en corridas recientes (Shopify, GitHub). 0 matches confiables — mismo patrón que las 12 empresas ya probadas en corridas previas. Con la de hoy, las 13 empresas de Tier 1 y 3 de Tier 2 quedan probadas sin resultado.
- Valor entregado hoy: los mismos 6 mensajes de reactivación a conexiones reales de alta prioridad (sin cambios porque los datos no cambiaron) + sugerencia de networking virtual semanal (Modo Remoto).
- **Patrón de fondo, ahora en su 31ª+ corrida consecutiva documentada (ver Parte 1 de hoy):** el cuello de botella no es research ni redacción — el sistema ya tiene 6 mensajes de reactivación listos, 3 CVs con score ≥70 (Parte 1, agosto) y pedidos de referido redactados. Lo que falta es que algo de eso salga del sistema hacia LinkedIn real, y que `rastreador-conexiones.md` se actualice (CSV fresco de LinkedIn) para que el sistema pueda medir progreso real en vez de repetir el mismo output día tras día. 143 días de sistema, 0 postulaciones enviadas.
- **Nota para el usuario:** con las 13 empresas de Tier 1 y varias de Tier 2 ya probadas sin match vía búsqueda pública, seguir probando empresa por empresa tiene rendimientos decrecientes claros — el CSV fresco de LinkedIn sigue siendo la vía de mayor apalancamiento para desbloquear esta sección, y vale más que seguir corriendo esta prueba día a día.
