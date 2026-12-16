# Parte 2: Networking - Miércoles, 16 de Diciembre de 2026

## Gate de Calidad

`rastreador-conexiones.md`, `empresas-objetivo.md` y `plan-carrera.md` tienen datos reales (no placeholders) -- briefing completo, sin bloqueo.

**Pero con la misma advertencia que ayer, un día más vieja:** `rastreador-conexiones.md` no se actualiza desde **2026-08-13 (125 días)**. Mismo dato que marca Parte 1 de hoy. Todo lo que depende de "cambios recientes" (conexiones aceptadas, pedidos sin respuesta) sigue limitado por esto: el archivo no registra fechas de solicitud/aceptación por persona, solo la fecha en que ya estaban conectados según el CSV de LinkedIn original (importado una sola vez).

## Detección de Modo

- **Modo Director+/Empleado:** No aplica. `plan-carrera.md` no indica nivel Director+ ni empleo actual -- gap de empleo de ~1 mes, usuario en búsqueda activa.
- **Modo Remoto:** **Activo.** Remoto excluyente es filtro duro en `plan-carrera.md`. Se prioriza abajo empresas remote-friendly confirmadas en `empresas-objetivo.md` (GitLab, Deel, Shopify, Atlassian, Remote.com) y se agrega sugerencia de comunidad virtual.
- **Modo Returner:** No se activa. `plan-carrera.md` aclara que el gap de ~1 mes "prácticamente no necesita justificación" -- no es el escenario de gap de carrera extendido que este modo contempla.

---

## ⚠️ Nota honesta sobre "Nuevas Solicitudes de Conexión" -- sin cambios respecto a ayer

El runbook pide 25 solicitudes de conexión a **gente nueva** (no conectada aún) en empresas con cobertura <4 en `rastreador-conexiones.md`. Ese sigue siendo, de lejos, el gap más grande: 99 de 108 empresas objetivo tienen 0 conexiones de 1er grado (Nubank, Anthropic, Deel, Stripe, GitLab, HubSpot, Notion, Duolingo, Kavak, VTEX, y 89 más).

Para hacerlo bien hace falta encontrar personas reales específicas (nombre, rol, perfil de LinkedIn verificable) en esas empresas. Esta sesión sigue sin acceso a búsqueda de personas de LinkedIn ni a navegación de perfiles -- mismo bloqueo de red estructural que Parte 1 de hoy documentó por 22ª corrida consecutiva (`allowed_hosts: []`).

**No voy a inventar 25 personas con nombres y roles falsos para llenar la tabla.** Eso violaría la regla más importante del sistema (nunca fabricar) y haría que el usuario mande solicitudes de conexión reales a gente inventada o mal identificada.

**Lo que sí puedo dar, con datos 100% reales de `rastreador-conexiones.md`:** los mismos 6 mensajes de reactivación de alta prioridad de ayer. No hay evidencia en el tracker de que se hayan enviado -- el archivo no se tocó desde el 13 de agosto, así que no hay forma de confirmar envío desde este sistema. Los repito sin cambios porque los datos subyacentes (rol, empresa, fecha de conexión) no cambiaron.

**Para que la próxima corrida pueda generar las 25 solicitudes nuevas reales:** el usuario necesita exportar o pegar una lista de prospectos (nombre + rol + empresa + link de LinkedIn) desde la búsqueda de personas de LinkedIn, o correr `/solicitud-conexion` manualmente con esos datos a mano.

---

## Reactivación de Conexiones Existentes (6 prioritarias, sin cambios desde 2026-12-15)

| # | Nombre | Empresa | Rol | Mensaje |
|---|------|---------|------|---------|
| 1 | Elena Yndurain | Microsoft | Director AI Product Management | Hola Elena! Hace tiempo que estamos conectados y tu rol en AI Product Management en Microsoft me resulta muy relevante -- vengo de liderar un chatbot de soporte con RAG/LLM en mi último rol y estoy evaluando mi próximo paso en PM con foco en IA. ¿Tendrías 15 min para charlar? |
| 2 | Virginia Silvero | Globant | Regional Recruiter Lead, South of LatAm | Hola Virginia! Estamos conectados hace bastante y vi que sos Recruiter Lead regional en Globant. Estoy buscando mi próximo rol como PM/PO (incluyendo foco en IA) con apertura a LatAm remoto. ¿Me podrías orientar sobre vacantes de producto abiertas ahí? |
| 3 | Melina Ruggeri | Salesforce | LATAM Recruiting Senior Manager | Hola Melina! Conectados desde 2017 -- vi que lideras Recruiting LATAM en Salesforce. Estoy en búsqueda activa de un rol de PM/PO remoto y Salesforce está en mi lista de empresas objetivo. ¿Tendrías 15 min para orientarme sobre el proceso? |
| 4 | Maria Jose Trejo Conde | Mercado Libre | Regional Talent Acquisition IT Senior Analyst | Hola María José! Seguimos conectados desde hace años y vi tu rol en Talent Acquisition IT regional en Mercado Libre. Estoy buscando mi próximo rol de Product Manager remoto en LatAm. ¿Tendrías 15 min para orientarme sobre el equipo de producto? |
| 5 | Bernardo Manzella | Globant | Head of People & Capacity Strategy (AI Studios) | Hola Bernardo! Hace tiempo conectados -- tu rol en People & Capacity Strategy de AI Studios en Globant conecta justo con mi especialización reciente en productos de IA (RAG/LLM). Estoy buscando mi próximo rol de PM. ¿Charlamos 15 min? |
| 6 | Pedro Alejandro Santamarina | Mercado Libre | Sr. Product Development Manager | Hola Pedro! Estamos conectados desde 2013 y tu rol como Sr. Product Development Manager en Mercado Libre es justo el tipo de equipo que busco. Estoy en búsqueda activa de un rol de PM/PO senior. ¿Tendrías 15 min para una charla? |

**Nota de tratamiento (vos/tú):** sin cambios -- usé "vos" para los 3 contactos de Globant/Mercado Libre consistente con Argentina (Virginia Silvero, Bernardo Manzella, Pedro Santamarina). Para Melina Ruggeri y Maria Jose Trejo Conde, país no confirmado en el tracker -- **[VERIFICAR país antes de enviar]**. Para Elena Yndurain, país no confirmado -- usé "tú" como default. Revisar el perfil de cada uno antes de enviar.

**Todos los mensajes son honestos sobre la relación real:** no afirman haber trabajado juntos -- solo referencian la conexión de LinkedIn existente, el rol real de la persona, y el motivo real de contacto.

**Escalación respecto a ayer:** esta es la segunda corrida consecutiva que produce estos mismos 6 mensajes sin ningún dato nuevo de envío o respuesta. Si estos mensajes ya fueron enviados manualmente por el usuario, el sistema no tiene forma de saberlo porque `rastreador-conexiones.md` no se actualiza -- no hay registro. Si no fueron enviados, siguen siendo el paso de mayor apalancamiento disponible hoy, dos días seguidos sin moverse.

### Networking Virtual de Esta Semana (Modo Remoto)

Dado el filtro remoto excluyente:
- **Product School Slack/community** -- buscar canales regionales de LatAm si existen, presentarte mencionando la búsqueda activa + especialización reciente en IA (RAG/LLM).
- **Comunidad de Lenny (Lenny's Newsletter / Slack de producto)** -- comentar en 2-3 threads relevantes sobre IA aplicada a producto o transición de PM generalista a especialización en IA.

---

## Seguimientos (Conexiones Aceptadas en las Últimas 48 Horas)

**Sin datos.** `rastreador-conexiones.md` no tiene un campo de estado "solicitada" → "conectada" con fechas -- solo lista conexiones que ya estaban establecidas al momento del CSV original de LinkedIn. No hay forma de saber, con los datos actuales, si alguien aceptó una solicitud en las últimas 48 horas, porque no hay ninguna solicitud nueva registrada en el sistema para empezar (0 solicitudes nuevas registradas, 129 días de sistema según Parte 1 de hoy).

**Para que esta sección funcione a partir de mañana:** cada vez que se envíe una solicitud de conexión nueva, registrarla en `rastreador-conexiones.md` con fecha de envío.

---

## Pedidos de Referido y Recordatorios

### Nuevos Pedidos de Referido
**Sin datos nuevos que generar hoy.** No existe tracker de postulaciones (`app-tracker.md` no existe, confirmado también por Parte 1 de hoy) ni un `referral-tracker-template.md` poblado -- por lo tanto no hay "roles postulados en las últimas 48 horas" que puedan disparar un pedido de referido automático.

**Acción recomendada, con datos reales:** de los 6 contactos de reactivación de arriba, los de mayor valor para pedido de referido directo (no solo café) siguen siendo:
- **Pedro Alejandro Santamarina** (Mercado Libre, Sr. Product Development Manager) -- el contacto de Product más senior en la red real del usuario.
- **Bernardo Manzella** (Globant, Head of People & Capacity Strategy, AI Studios) -- doble relevancia (People + foco en IA).

Correr `/pedir-referido` para estos dos una vez que respondan al mensaje de reactivación.

### Recordatorios (5+ días, sin respuesta)
**Sin datos.** No hay ningún pedido de referido registrado como enviado -- 0 pedidos de referido documentados en 129 días de sistema. No hay nada que recordar todavía.

---

## Resumen Ejecutivo

- Gate de calidad: **pasó**, con advertencia de staleness (tracker de conexiones sin tocar hace 125 días).
- Bloqueo estructural idéntico al de Parte 1 y al de ayer: sin acceso a búsqueda de personas en LinkedIn, no se pueden generar las 25 solicitudes nuevas sin fabricar identidades -- no se inventaron.
- Valor real entregado hoy: los mismos **6 mensajes de reactivación** a conexiones dormidas de alta prioridad, sin cambios porque no hay datos nuevos.
- **Segunda corrida consecutiva sin movimiento verificable.** El cuello de botella no es research ni redacción -- ambos están agotados por el método disponible. Es que algo de lo ya construido (6 mensajes de reactivación, 3 CVs con score ≥70, pedidos de referido redactados) salga del sistema hacia LinkedIn real, y que `rastreador-conexiones.md` se actualice para que el sistema pueda medir progreso real en vez de repetir el mismo output.
