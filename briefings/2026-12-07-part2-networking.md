# Parte 2: Networking - Lunes, 7 de Diciembre de 2026

## Gate de Calidad

`rastreador-conexiones.md`, `empresas-objetivo.md` y `plan-carrera.md` tienen los tres datos reales (no placeholders) -- briefing continúa con normalidad.

**Detección de función:** Product Manager / Product Owner (IC senior, Lead/Head, o especialización en IA), por `plan-carrera.md`.

**Modos activos:**
- **MODO REMOTO: activo.** `plan-carrera.md` marca "Remoto excluyente" como filtro duro. Se aplica prioridad a empresas remote-friendly y se sugiere comunidad virtual (ver abajo).
- Modo Director+/Empleado: no aplica (el usuario no está en nivel Director+ exclusivo ni actualmente empleado -- el contrato en Amplifire terminó hace ~1 mes).
- Modo Returner: no aplica (gap real de ~1 mes, no es un career gap).

---

## Solicitudes de Conexión -- BLOQUEADO para esta corrida (0 generadas, no 25)

**Esta corrida no generó mensajes de conexión nuevos, y es una decisión deliberada, no un error.**

El skill `/solicitud-conexion` requiere, para cada persona, una referencia de investigación específica y verificable ("algo que la persona personalmente dijo o hizo" -- un posteo, un proyecto, una conexión mutua confirmada) antes de redactar el mensaje. Esta es la misma regla que protege contra fabricar experiencia propia (`CLAUDE.md`, "NUNCA fabricar experiencia"), aplicada ahora a terceros: inventar un posteo de LinkedIn que una persona real nunca escribió, o afirmar una conexión mutua no verificada, sería fabricar datos sobre una persona real -- un riesgo mayor que fabricar el propio CV, porque el usuario terminaría enviando una afirmación falsa a un desconocido.

Esta corrida es automática y desatendida: no hay acceso en vivo a LinkedIn, y se probó `WebSearch` contra 5 de las empresas con mayor gap (Nubank, GitLab, Deel, Atlassian, Stripe, HubSpot) para ver si alcanzaba como sustituto. **No alcanzó:** los resultados son fragmentos de búsqueda ambiguos -- mezclan ex-empleados, perfiles de terceros (partners, competidores), publicaciones sin fecha, y ningún resultado confirmó empleo actual + un dato personal específico citable. Generar 25 mensajes "personalizados" sobre esta base sería producir plantillas genéricas disfrazadas de investigación real, lo cual el propio skill prohíbe explícitamente (regla de recuperación de batch: si falla la verificación, no entregar un batch parcial fabricado -- entregar los prompts de investigación en su lugar).

### Leads sin verificar encontrados por WebSearch (para investigación manual, NO para enviar sin revisar)

| Empresa | Nombre (snippet) | Rol (snippet) | Fuente | Estado |
|---|---|---|---|---|
| Nubank | Renato Maruyama | Staff Product Manager, São Paulo | [LinkedIn](https://br.linkedin.com/in/renato-maruyama) | [VERIFICAR -- empleo actual y punto de conexión] |
| Nubank | Luisa Osorio | Senior Lead Product Manager (lanzamiento Nu Colombia) | [LinkedIn](https://co.linkedin.com/in/luisaosorio/en) | [VERIFICAR -- empleo actual y punto de conexión] |
| GitLab | Orit Golowinski | Senior Product Manager (vía listado de terceros) | [LinkedIn](https://il.linkedin.com/in/orit-golowinski) | [VERIFICAR -- fuente es un listado de terceros, no el perfil directo] |
| HubSpot | Louise Twomey | Senior Product Manager | [LinkedIn](https://ie.linkedin.com/in/louiseanneryan) | [VERIFICAR -- snippet no confirma HubSpot como empleador actual] |

Ningún otro resultado de Deel, Atlassian o Stripe pasó ni el filtro mínimo de "empleo actual confirmado" -- la mayoría eran ex-empleados, partners externos, o postings de vacantes, no personas.

### Plan de asignación recomendado para el próximo batch de 25 (pendiente de datos reales)

Gaps identificados (menos de 4 conexiones en `rastreador-conexiones.md`): 11 de las 13 empresas Tier 1 (todas menos Mercado Libre y Globant, que ya tienen 16 conexiones cada una), más Amazon (3), Apple (2), Google (2), Salesforce (2) -- estas cuatro con conexiones parciales pero bajo el umbral --, y 99 empresas más sin ninguna conexión. (Naranja X tiene 1 conexión pero está descartada del pipeline activo por modalidad presencial/híbrida -- se excluye de la asignación.)

Con ponderación MODO REMOTO (≥50% del batch a empresas remote-friendly confirmadas en `empresas-objetivo.md`):

| Empresa | Cupo sugerido | Por qué |
|---|---|---|
| GitLab | 5 | Tier 1, 100% remota desde su fundación -- máxima señal remote-first |
| Deel | 4 | Tier 1, infraestructura de contratación remota global, cero fricción de autorización |
| Atlassian | 4 | Tier 1, cultura remote-first declarada, ya hay 1 conexión tibia (Carlos Amilcar Sanchez Rosa) para pedir intro |
| Nubank | 4 | Tier 1, fintech LatAm, 2 leads sin verificar ya encontrados (ver tabla arriba) |
| Stripe | 3 | Tier 1, conecta con experiencia en pagos (Vortex) |
| HubSpot | 2 | Tier 1, 1 lead sin verificar encontrado |
| Anthropic | 2 | Tier 1, máxima afinidad con especialización en IA |
| VTEX | 1 | Tier 1, pública LatAm |
| **Total** | **25** | **13/25 (52%) en empresas remote-friendly confirmadas** |

**Para activar este batch:** correr `/solicitud-conexion` y pegar resultados reales de búsqueda de LinkedIn para estas 8 empresas. Plantilla por empresa (ya la usa `/solicitud-conexion`):

```
LinkedIn search: "[Empresa]" AND ("Product Manager" OR "PM" OR "Senior PM" OR "Group PM") AND ("Argentina" OR "LatAm" OR "remote")
```

### Networking virtual de la semana (MODO REMOTO)

Unirte al Slack de Product School y a la comunidad de Lenny -- comentar en 2-3 threads relevantes sobre PM/producto esta semana. No requiere encontrar personas específicas, es la vía de menor fricción mientras se arma el batch de conexiones reales.

---

## Seguimientos (Recién Conectados en las Últimas 48 Horas)

**Ninguno.** La conexión más reciente en `rastreador-conexiones.md` es del 19 Nov 2025 (Sharik Garzón Terán, Mercado Libre) y 17 Feb 2026 (OGHENETEJIRI Atebefia, Amazon) -- ambas muy fuera de la ventana de 48 horas. `rastreador-conexiones.md` no se actualizó desde 2026-08-13 (116 días), así que incluso si hubiera una aceptación reciente, no estaría reflejada todavía -- ver nota abajo.

---

## Pedidos de Referido y Recordatorios

### Nuevos Pedidos de Referido
**Ninguno generado.** La regla de activación es "rol postulado en las últimas 48 horas sin referido". Según `briefings/2026-12-07-part1-roles.md`, el conteo de postulaciones enviadas sigue en 0 -- no hay ningún rol aplicado en las últimas 48 horas (ni en ningún momento) que dispare este trigger.

### Recordatorios (5+ días, sin respuesta)
**Ninguno generado.** `rastreador-conexiones.md` no tiene ningún campo de "Referido solicitado: [fecha]" poblado, y no existe un `referral-tracker-template.md` en el repo para cruzar. No hay pedidos de referido registrados como enviados, por lo tanto no hay nada que recordar todavía.

### Recomendación (fuera del formato automático, no es un nudge de 5+ días)
`rastreador-conexiones.md` ya señala 6 conexiones tibias de alta prioridad sin ningún pedido de referido corrido todavía: **Elena Yndurain** (Microsoft, Director AI Product Management), **Virginia Silvero** (Globant, Regional Recruiter Lead), **Melina Ruggeri** (Salesforce, LATAM Recruiting Sr Manager), **Maria Jose Trejo Conde** (Mercado Libre, Regional Talent Acquisition), **Bernardo Manzella** (Globant, Head of People & Capacity Strategy, AI Studios) y **Pedro Alejandro Santamarina** (Mercado Libre, Sr. Product Development Manager). Son conexiones reales ya aceptadas -- no un gap de cobertura nuevo. Correr `/pedir-referido [nombre] + [link de rol]` para cualquiera de estos 6 es la acción de mayor apalancamiento disponible hoy, pero requiere un rol específico como input y no se generó automáticamente porque no hay ningún rol verificado hoy (ver `part1-roles.md`) ni un link de rol provisto.

---

## Nota Estructural (igual a la de `part1-roles.md`)

`rastreador-conexiones.md` lleva 116 días sin actualizarse (última actualización real: 2026-08-13), muy por detrás de las corridas diarias del sistema. Mientras ese archivo no se actualice con fechas de solicitud/aceptación reales, las secciones de "Seguimientos" y "Recordatorios" de este briefing seguirán devolviendo "ninguno" aunque haya actividad real en LinkedIn que el sistema no puede ver. Actualizar el tracker después de cada acción manual (envío de solicitud, aceptación, pedido de referido) es el paso que desbloquea el resto de este skill.
