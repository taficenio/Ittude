# Parte 2: Networking - Martes, 15 de Diciembre de 2026

## Gate de Calidad

`rastreador-conexiones.md`, `empresas-objetivo.md` y `plan-carrera.md` tienen datos reales (no placeholders) -- briefing completo, sin bloqueo.

**Pero con una advertencia importante:** `rastreador-conexiones.md` no se actualiza desde **2026-08-13 (124 días)**. Es el mismo dato que ya viene marcando Parte 1 de hoy. Todo lo de abajo que depende de "cambios recientes" (conexiones aceptadas, pedidos sin respuesta) está limitado por esto: el archivo no registra fechas de solicitud/aceptación por persona, solo la fecha en que ya estaban conectados según el CSV de LinkedIn original.

## Detección de Modo

- **Modo Director+/Empleado:** No aplica. `plan-carrera.md` no indica nivel Director+ ni empleo actual -- el gap de empleo es de ~1 mes (Amplifire terminó hace poco), usuario en búsqueda activa.
- **Modo Remoto:** **Activo.** Remoto excluyente es filtro duro en `plan-carrera.md`. Se prioriza abajo empresas remote-friendly confirmadas (GitLab, Deel, Atlassian, HubSpot, Notion, Remote.com, Salesforce) y se agrega sugerencia de comunidad virtual.
- **Modo Returner:** No se activa como tal -- el propio `plan-carrera.md` aclara que el gap de ~1 mes "prácticamente no necesita justificación" y no es el escenario de gap de carrera extendido que este modo contempla. No se fuerza la plantilla de reactivación de red por gap; en cambio, el gap real de la semana es otro (ver sección siguiente).

---

## ⚠️ Nota honesta sobre "Nuevas Solicitudes de Conexión"

El runbook pide 25 solicitudes de conexión a **gente nueva** (no conectada aún) en empresas con cobertura <4 en `rastreador-conexiones.md`. Ese es, de lejos, el gap más grande: 99 de 108 empresas objetivo tienen 0 conexiones de 1er grado.

Para hacerlo bien hace falta encontrar personas reales específicas (nombre, rol, perfil de LinkedIn verificable) en esas empresas. Esta sesión no tiene acceso a LinkedIn ni a navegación de perfiles (mismo bloqueo de red que documentó Parte 1 hoy: `WebFetch` falla contra hosts externos, `network.allowed_hosts: []`). Probé `WebSearch` como alternativa (`site:linkedin.com/in "Product Manager" Deel LATAM`) y los resultados son snippets ambiguos -- nombres sin rol/empresa confirmados de forma confiable, o perfiles que no se puede verificar que sigan activos en la empresa.

**No voy a inventar 25 personas con nombres y roles falsos para llenar la tabla.** Eso violaría la regla más importante del sistema (nunca fabricar) y, peor, haría que el usuario mande solicitudes de conexión reales a gente inventada o mal identificada. Esto es lo mismo que Parte 1 viene marcando con los roles: la investigación está agotada por el método disponible.

**Lo que sí puedo dar, con datos 100% reales de `rastreador-conexiones.md`:** reactivar las conexiones existentes de mayor prioridad que el propio tracker ya identificó como el paso de mayor apalancamiento (ver su sección final "Conexiones de mayor prioridad para activar primero"). No son solicitudes nuevas -- son personas ya conectadas, dormidas, con fecha de conexión real y rol verificado.

**Para que la próxima corrida pueda generar las 25 solicitudes nuevas reales:** el usuario necesita exportar o pegar una lista de prospectos (nombre + rol + empresa + link de LinkedIn) desde la búsqueda de personas de LinkedIn, o correr `/solicitud-conexion` manualmente con esos datos a mano.

---

## Reactivación de Conexiones Existentes (6 prioritarias, datos reales de `rastreador-conexiones.md`)

| # | Nombre | Empresa | Rol | Mensaje |
|---|------|---------|------|---------|
| 1 | Elena Yndurain | Microsoft | Director AI Product Management | Hola Elena! Hace tiempo que estamos conectados y tu rol en AI Product Management en Microsoft me resulta muy relevante -- vengo de liderar un chatbot de soporte con RAG/LLM en mi último rol y estoy evaluando mi próximo paso en PM con foco en IA. ¿Tendrías 15 min para charlar? |
| 2 | Virginia Silvero | Globant | Regional Recruiter Lead, South of LatAm | Hola Virginia! Estamos conectados hace bastante y vi que sos Recruiter Lead regional en Globant. Estoy buscando mi próximo rol como PM/PO (incluyendo foco en IA) con apertura a LatAm remoto. ¿Me podrías orientar sobre vacantes de producto abiertas ahí? |
| 3 | Melina Ruggeri | Salesforce | LATAM Recruiting Senior Manager | Hola Melina! Conectados desde 2017 -- vi que lideras Recruiting LATAM en Salesforce. Estoy en búsqueda activa de un rol de PM/PO remoto y Salesforce está en mi lista de empresas objetivo. ¿Tendrías 15 min para orientarme sobre el proceso? |
| 4 | Maria Jose Trejo Conde | Mercado Libre | Regional Talent Acquisition IT Senior Analyst | Hola María José! Seguimos conectados desde hace años y vi tu rol en Talent Acquisition IT regional en Mercado Libre. Estoy buscando mi próximo rol de Product Manager remoto en LatAm. ¿Tendrías 15 min para orientarme sobre el equipo de producto? |
| 5 | Bernardo Manzella | Globant | Head of People & Capacity Strategy (AI Studios) | Hola Bernardo! Hace tiempo conectados -- tu rol en People & Capacity Strategy de AI Studios en Globant conecta justo con mi especialización reciente en productos de IA (RAG/LLM). Estoy buscando mi próximo rol de PM. ¿Charlamos 15 min? |
| 6 | Pedro Alejandro Santamarina | Mercado Libre | Sr. Product Development Manager | Hola Pedro! Estamos conectados desde 2013 y tu rol como Sr. Product Development Manager en Mercado Libre es justo el tipo de equipo que busco. Estoy en búsqueda activa de un rol de PM/PO senior. ¿Tendrías 15 min para una charla? |

**Nota de tratamiento (vos/tú):** usé "vos" para los 3 contactos de Globant/Mercado Libre por apellido y rol regional consistente con Argentina (Virginia Silvero, Bernardo Manzella, Pedro Santamarina). Para Melina Ruggeri y Maria Jose Trejo Conde, el país real no está confirmado en el tracker -- **[VERIFICAR país antes de enviar]**, usé "vos"/"tú" como mejor estimación por apellido, no por dato confirmado. Para Elena Yndurain (Microsoft), país no confirmado -- usé "tú" como default. Revisar el perfil de cada uno en LinkedIn antes de enviar para confirmar tratamiento correcto.

**Todos los mensajes son honestos sobre la relación real:** no afirman haber trabajado juntos (no hay evidencia de eso en `biblioteca-experiencias.md`) -- solo referencian la conexión de LinkedIn existente, el rol real de la persona, y el motivo real de contacto (búsqueda activa de PM/PO, especialización en IA del último proyecto en Amplifire).

### Networking Virtual de Esta Semana (Modo Remoto)

Dado el filtro remoto excluyente, sumar esto al outreach de la semana:
- **Unirte a la comunidad de Lenny (Lenny's Newsletter / Slack de producto)** y comentar en 2-3 threads relevantes sobre IA aplicada a producto o transición de PM generalista a especialización en IA.
- **Product School Slack/community** -- buscar canales regionales de LatAm si existen, y presentarte mencionando la búsqueda activa + especialización reciente en IA (RAG/LLM).

---

## Seguimientos (Conexiones Aceptadas en las Últimas 48 Horas)

**Sin datos.** `rastreador-conexiones.md` no tiene un campo de estado "solicitada" → "conectada" con fechas -- solo lista conexiones que ya estaban establecidas al momento del CSV original de LinkedIn (importado una sola vez, última actualización 2026-08-13). No hay forma de saber, con los datos actuales, si alguien aceptó una solicitud en las últimas 48 horas, porque **no se envió ninguna solicitud nueva registrada en el sistema para empezar** (ver nota de arriba: 0 solicitudes nuevas hasta ahora, 128 días de sistema).

**Para que esta sección funcione a partir de mañana:** cada vez que se envíe una solicitud de conexión nueva (ya sea manualmente o con datos de prospectos reales), registrarla en `rastreador-conexiones.md` con fecha de envío, para que el briefing pueda detectar aceptaciones.

---

## Pedidos de Referido y Recordatorios

### Nuevos Pedidos de Referido
**Sin datos nuevos que generar hoy.** `plantillas/template-rastreador-referidos.md` sigue siendo la plantilla vacía (sin ninguna sección de rol/empresa completada) y no existe un tracker de postulaciones (`app-tracker.md` no existe, confirmado también por Parte 1 de hoy) -- por lo tanto no hay "roles postulados en las últimas 48 horas" que puedan disparar un pedido de referido automático.

**Acción recomendada, con datos reales:** de los 6 contactos de reactivación de arriba, los de mayor valor para pedido de referido directo (no solo café) son:
- **Pedro Alejandro Santamarina** (Mercado Libre, Sr. Product Development Manager) -- el contacto de Product más senior en la red real del usuario. Ideal para `/pedir-referido` apenas acepte la reconexión.
- **Bernardo Manzella** (Globant, Head of People & Capacity Strategy, AI Studios) -- doble relevancia (People + foco en IA).

Correr `/pedir-referido` para estos dos una vez que respondan al mensaje de reactivación -- pedir el referido en el primer mensaje de reconexión sería prematuro (contacto dormido, no activo).

### Recordatorios (5+ días, sin respuesta)
**Sin datos.** No hay ningún pedido de referido registrado como enviado en `template-rastreador-referidos.md` ni en `rastreador-conexiones.md` -- 0 pedidos de referido documentados en 128 días de sistema. No hay nada que recordar todavía.

---

## Resumen Ejecutivo

- Gate de calidad: **pasó**, con advertencia de staleness (tracker de conexiones sin tocar hace 124 días).
- Bloqueo estructural idéntico al de Parte 1: sin acceso a búsqueda de personas en LinkedIn, no se pueden generar las 25 solicitudes nuevas sin fabricar identidades -- no se inventaron.
- Valor real entregado hoy: **6 mensajes de reactivación** a conexiones dormidas de alta prioridad (Microsoft, Globant x2, Mercado Libre x2, Salesforce), con mensajes honestos y verificables contra `rastreador-conexiones.md`.
- Mismo cuello de botella que Parte 1: lo que falta no es más research, es que el usuario (o datos de prospectos reales) saque algo de esto del sistema hacia LinkedIn real.
