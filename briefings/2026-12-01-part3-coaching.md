# Parte 3: Pipeline y Coaching - Martes, 1 de Diciembre de 2026

## Resumen del Pipeline

**Fuente:** No existe `app-tracker.md` en el repo. Pipeline reconstruido desde `empresas-objetivo.md` (generado 2026-08-10, sin campos de Estado poblados por postulación), `rastreador-conexiones.md` (última actualización real: 2026-08-13 — 110 días sin tocar) y `historial-entrevistas.md` (solo placeholders de template, 0 entrevistas). Confirmado cruzado con `briefings/2026-12-01-part1-roles.md` de hoy: **Semana 17 (día 114 desde el inicio del sistema), 0 postulaciones enviadas en total.**

| Etapa | Cantidad | Detalles |
|---|---|---|
| Postulado (esperando) | 0 | Sin registro de ninguna postulación enviada desde el inicio del sistema |
| Referido solicitado | 0 | No existe tracker de referidos con fechas reales de envío; los 6 contactos de alta prioridad identificados en Parte 2 siguen sin pedido enviado |
| Entrevista programada | 0 | — |
| Entrevistado (esperando resultado) | 0 | — |
| Etapa de oferta | 0 | — |
| Rechazado esta semana | 0 | — |

**Total de postulaciones activas:** 0
**Entrevistas esta semana:** 0

**Nota para mejorar el tracking:** correr `/rastrear-postulaciones agregar` apenas se envíe la primera postulación — hoy no hay ningún archivo que capture el pipeline real con fechas, por lo que este resumen depende enteramente de inferencia desde archivos de contexto, no de datos de tracking dedicados.

---

## Verificación de Salud del Pipeline

**TU CUELLO DE BOTELLA: Volumen.** Sin postulaciones aún esta semana (ni en las 16 semanas anteriores — 0 de 0 en 114 días desde el inicio del sistema). Enviar al menos 2 hoy. El único lead con datos concretos y verificados es Deel ("Country Product Manager - LATAM", USD 65,000–105,000, elegibilidad remota explícita para Argentina) — identificado en Parte 1 de hoy, repetido sin cambios en corridas anteriores, y **todavía sin confirmación manual de que el posting esté activo en `deel.com/careers`** (el sistema no puede verificarlo: `WebFetch` sigue bloqueado por política de red del entorno, `ENOTFOUND` en dominios externos). Si no hay roles con score 70+ confirmados hoy, expandir la lista de targets (dLocal surgió como sugerencia no evaluada en Parte 1 — no está en `empresas-objetivo.md`) o ajustar criteria en `plan-carrera.md`.

Este cuello de botella es distinto del que reportaba Parte 2 ("Referidos: 0 enviados, 99 de 108 empresas sin conexión de 1er grado") — ambos son reales y se refuerzan entre sí: sin postulaciones no hay trigger para pedidos de referido automáticos, y sin referidos las pocas postulaciones que se envíen entrarán en frío.

---

## Coaching de Persona

**Persona detectada desde `plan-carrera.md`:** Candidato Remoto. Función = Product Management (PM/PO, abierto a IC Senior / Lead-Head / especialización IA). Modalidad = **Remoto excluyente** (filtro duro). No aplica Director+/Empleado (usuario no está empleado actualmente — contrato en Amplifire terminó hace ~1 mes). No aplica Career Returner (gap real de ~1 mes es transición normal, no amerita reactivación de red dormida — así lo confirma el propio plan de carrera). No aplica Founder a Empleado.

### Candidato Remoto
- **Parte 1 (escaneo de roles) aplicó correctamente el filtro duro de modalidad:** descartó Kavak por los dos roles encontrados ("Product Manager (Workday)" y "AI Product Manager") al ser híbridos (3 días presencial) — consistente con la regla de `plan-carrera.md` de marcar como descarte, no solo puntuar más bajo, cualquier rol con presencia física regular aunque sea parcial.
- **Parte 2 (networking) confirmó la activación de MODO REMOTO** y propuso una distribución de solicitudes de conexión priorizando 8 empresas remote-friendly (Deel, GitLab, Nubank, VTEX, Kavak, Atlassian, Shopify, Stripe) — alineado con el mandato de MODO REMOTO de ≥50% del lote a empresas remote-friendly.
- Sin advertencias adicionales de híbrido/presencial que coachear hoy — el filtro se está aplicando de forma consistente en ambas partes anteriores del briefing.

---

## Coaching de Debilidades de Entrevista

**Sección salteada.** `historial-entrevistas.md` registra 0 entrevistas (solo placeholders de template) — menos de 3 entrevistas registradas, el umbral mínimo para generar coaching de patrones de debilidad. No hay datos reales todavía para evaluar fortalezas/debilidades por tipo de pregunta.

---

## Stack de Prioridades de Hoy

1. **Confirmar manualmente si "Country Product Manager - LATAM" de Deel sigue activo en `deel.com/careers`** — es el único lead verificado con datos completos (compensación, elegibilidad remota explícita para Argentina) acumulado en 114 días de corridas, y el sistema no puede verificarlo solo por la restricción de red. 5 minutos.
2. **Enviar los pedidos de referido ya redactados para los 6 contactos de alta prioridad** (Elena Yndurain - Microsoft, Virginia Silvero y Bernardo Manzella - Globant, Melina Ruggeri - Salesforce, Maria Jose Trejo Conde y Pedro Alejandro Santamarina - Mercado Libre) y las 5 reactivaciones ya redactadas (Amazon, Apple, Google, Salesforce, Atlassian) — es la acción de mayor apalancamiento disponible hoy que no depende de ningún dato nuevo. 10 minutos.
3. **Enviar al menos 2 postulaciones hoy** para romper el cuello de botella de volumen (0 en 114 días) — empezar por Deel si se confirma el posting en el paso 1; si no hay más roles con score 70+ verificados, correr `/evaluar-oferta` sobre cualquier oferta nueva que surja, incluyendo dLocal (fuera de la lista de targets actual, pero con un rol remoto Argentina identificado en Parte 1). 10-15 minutos.
4. **Si hay tiempo:** exportar conexiones nuevas de LinkedIn y correr las 8 búsquedas booleanas propuestas en Parte 2 para desbloquear el próximo lote real de 25 solicitudes de conexión (`rastreador-conexiones.md` lleva 110 días sin actualizarse). También considerar poblar `/rastrear-postulaciones agregar` apenas se envíe la primera postulación, para que los próximos briefings dejen de depender de inferencia.

Tiempo estimado: 25-30 minutos
