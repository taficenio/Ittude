# Parte 2: Networking - Martes, 1 de Diciembre de 2026

**Gate de calidad:** `empresas-objetivo.md` y `plan-carrera.md` tienen datos reales (no placeholders) — OK para continuar. `rastreador-conexiones.md` tiene datos reales pero **su última actualización registrada sigue siendo 2026-08-13 — 110 días sin tocar**, consistente con lo que reporta Parte 1 de hoy (semana 17, día 114 del sistema, 0 postulaciones enviadas). Esto sigue limitando lo que esta corrida puede confirmar con certeza.

**Modo detectado (`plan-carrera.md`):** Función = Product Management (PM/PO, abierto a IC Senior / Lead-Head / especialización IA). Modalidad = **Remoto excluyente** (filtro duro) → se activa **MODO REMOTO**. No aplica Modo Director+/Empleado (el usuario no está empleado actualmente — ver Debilidad 2 del plan de carrera — y el nivel objetivo no es Director+). No aplica Modo Returner (el gap real es de ~1 mes de transición normal, no un career gap que amerite reactivación de red dormida — así lo aclara el propio plan de carrera).

---

## Solicitudes de Conexión (0 en total)

| # | Nombre | Empresa | Rol | Mensaje |
|---|------|---------|------|---------|
| — | — | — | — | — |

**⚠️ Sin acceso a LinkedIn en esta sesión desatendida, generar 25 filas con nombres reales sigue siendo imposible sin inventar personas.** Se reintentó hoy con `WebSearch` (único acceso de red disponible, igual que en Parte 1, donde `WebFetch` volvió a fallar con `ENOTFOUND` en dominios externos) usando `site:linkedin.com/in "Product Manager" Deel Argentina OR LatAm` y la misma consulta para GitLab. Los resultados devueltos no confirman de forma confiable que las personas listadas trabajen hoy en esas empresas ni en qué rol — en varios casos el snippet solo indica que la persona tiene *conexiones mutuas* en la empresa (ej. "Luis puede presentarte a 10+ contactos en Deel"), no que sea empleado de la empresa objetivo. Redactar un "punto de conexión" personalizado sobre una identidad no verificada sería fabricar datos sobre un tercero real, lo cual el propio skill `/solicitud-conexion` prohíbe explícitamente y es consistente con la regla central del OS de nunca fabricar contenido. Sin cambio de situación respecto a los briefings de los días anteriores.

### Empresas con gap de cobertura (menos de 4 conexiones en `rastreador-conexiones.md`)

Sin cambios: 99 de 108 empresas objetivo con cero conexiones. Amazon (3), Apple (2), Google (2), Salesforce (2) y Atlassian (1) por debajo del umbral de 4. Solo Globant (16), Mercado Libre (16) y Microsoft (5) están cubiertas. Naranja X (1 conexión) queda excluida de outreach nuevo — descartada del pipeline activo por modalidad híbrida/presencial (ver `plan-carrera.md`).

### Para activar el próximo lote de 25 (MODO REMOTO: ≥50% a empresas remote-friendly)

Mismo bloqueo de datos que las corridas anteriores. Para desbloquearlo, correr en LinkedIn y pegar los resultados (nombre + título + headline reciente):

```
"[Empresa]" AND ("Product Manager" OR "PM" OR "Senior PM" OR "Group PM") AND ("Argentina" OR "LATAM" OR "Remote")
```

Priorizar estas 8 empresas remote-friendly confirmadas con gap (propuesta de distribución del lote de 25, sin cambios respecto a corridas previas): Deel (4 — sigue siendo el lead de rol más fuerte acumulado en Parte 1, "Country Product Manager — LATAM", que Parte 1 de hoy reconfirma sin cambios detectables y **sigue sin verificación manual directa en `deel.com/careers`**), GitLab (3), Nubank (3), VTEX (3), Kavak (3), Atlassian (3), Shopify (3), Stripe (3).

Mix sugerido por empresa una vez que haya datos reales: 1-2 PMs al nivel del usuario, 1 PM un nivel arriba (posible hiring manager), 1 persona de función adyacente o reclutador/a regional.

**Nota (fuera de alcance):** Parte 1 de hoy identificó un rol de "Product Manager - Payins" remoto en Argentina en **dLocal** (fintech de pagos LatAm), que no figura en `empresas-objetivo.md`. No se incluye en la distribución de arriba porque no es una empresa objetivo confirmada — queda como sugerencia para una futura actualización de la lista de targets, a decisión del usuario.

### Reactivación en empresas con contactos reales existentes (Amazon, Apple, Google, Salesforce, Atlassian)

Estas 5 empresas tienen gap de cobertura pero sí tienen contactos reales ya documentados: Alejandro Medici y OGHENETEJIRI Atebefia (Amazon), Pablo Perez y jason cohen (Apple), Gabriel Sleiman (Google), Melina Ruggeri (Salesforce), Carlos Amilcar Sanchez Rosa (Atlassian). Los mensajes de reactivación de 15 minutos para ellos ya fueron redactados en briefings anteriores — no se regeneran acá para no duplicar contenido. **Si todavía no se enviaron, siguen siendo la acción de mayor apalancamiento disponible hoy sin depender de ningún dato nuevo.**

### Networking virtual de esta semana (MODO REMOTO)

Unirte a **Product School Slack** y a la comunidad de **Lenny's Newsletter**, y comentar en 2-3 threads relevantes sobre PM/producto esta semana. Acción de red remota de menor fricción disponible sin depender de datos de LinkedIn.

---

## Seguimientos (Conexiones Aceptadas en las Últimas 48 Horas)

**Ninguna.** La conexión más reciente registrada en `rastreador-conexiones.md` sigue siendo Sharik Garzón Terán (Mercado Libre, 19 Nov 2025) y OGHENETEJIRI Atebefia (Amazon, 17 Feb 2026) — ninguna cae dentro de las últimas 48 horas desde hoy (1 Dic 2026).

**Nota de confiabilidad (sin cambios):** el archivo no se actualizó con datos nuevos desde 2026-08-13. Si se enviaron solicitudes nuevas en los últimos meses y alguna fue aceptada, no está reflejado acá. Conviene revisar "Mis Conexiones" en LinkedIn ordenado por fecha y actualizar `rastreador-conexiones.md` antes de la próxima corrida.

---

## Pedidos de Referido y Recordatorios

### Nuevos Pedidos de Referido
**Ninguno generado hoy.** El trigger es "rol postulado en las últimas 48 horas sin referido" — Parte 1 de hoy confirma 0 postulaciones enviadas en todo el sistema (114 días, 0 envíos, semana 17), así que no hay evento de postulación reciente que dispare un pedido nuevo.

### Recordatorios (5+ días, sin respuesta)
**Ninguno generado hoy.** No existe un tracker de referidos poblado con fechas reales de pedidos enviados (no se encontró `referral-tracker-template.md` ni equivalente en el repo), así que no hay un pedido de referido real en curso del cual hacer seguimiento.

### Contexto que sí existe (sin acción automática — señalado en corridas consecutivas anteriores)
Los mismos 6 contactos de alta prioridad siguen sin activarse: **Elena Yndurain** (Microsoft, Director AI Product Management), **Virginia Silvero** y **Bernardo Manzella** (Globant), **Melina Ruggeri** (Salesforce), **Maria Jose Trejo Conde** y **Pedro Alejandro Santamarina** (Mercado Libre). No corresponde generar los mensajes acá porque ninguno cumple el trigger de esta Parte 2 — para generarlos, correr `/pedir-referido [nombre] + [rol]` directamente.

---

## Resumen ejecutivo para el usuario

Situación sin cambios respecto a las corridas anteriores: el cuello de botella sigue siendo falta de datos frescos, no falta de proceso. `rastreador-conexiones.md` lleva 110 días sin una actualización real y no hay perfiles de LinkedIn verificables disponibles para las 8 empresas remote-friendly con gap. Dos acciones manuales puntuales desbloquearían el próximo lote real de 25 solicitudes: (1) exportar conexiones nuevas de LinkedIn, (2) correr las 8 búsquedas de arriba y pegar los resultados. Mientras tanto, los 6 pedidos de referido ya identificados y las 5 reactivaciones de contactos existentes (Amazon/Apple/Google/Salesforce/Atlassian) son la acción de mayor apalancamiento disponible hoy, sin esperar nada más — ninguna de las dos requiere datos adicionales.
