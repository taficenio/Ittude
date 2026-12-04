# Parte 3: Pipeline y Coaching - Viernes, 4 de Diciembre de 2026

**Gate de calidad:** `plan-carrera.md` tiene datos reales (no placeholders) — OK para detección de persona y coaching. `historial-entrevistas.md` está vacío (solo placeholders de template, "Total de entrevistas: 0") — la sección de Coaching de Debilidades de Entrevista se saltea abajo, no bloquea el resto. No existe `app-tracker.md` en el repo — el resumen del pipeline se armó desde `empresas-objetivo.md`, `rastreador-conexiones.md`, `historial-entrevistas.md` y los briefings de hoy (Parte 1 y Parte 2).

**Función objetivo detectada (`plan-carrera.md`):** Product Management (PM/PO — IC Senior, Lead/Head, o especialización en IA, los tres caminos abiertos).

---

## Resumen del Pipeline

| Etapa | Cantidad | Detalles |
|---|---|---|
| Postulado (esperando) | 0 | Sin postulaciones registradas en 117 días desde el inicio del sistema (ver Parte 1 de hoy) |
| Referido solicitado | 0 | 6 contactos de alta prioridad identificados en `rastreador-conexiones.md`, ninguno con pedido enviado todavía |
| Entrevista programada | 0 | — |
| Entrevistado (esperando resultado) | 0 | — |
| Etapa de oferta | 0 | — |
| Rechazado esta semana | 0 | — |

**Total de postulaciones activas:** 0
**Entrevistas esta semana:** 0

**Nota de confiabilidad:** este resumen depende de fuentes alternativas porque no existe un tracker de postulaciones real. `rastreador-conexiones.md` no se actualizó desde 2026-08-13 (113 días). Los números de "0" en esta tabla reflejan lo que el sistema puede confirmar con las fuentes actuales, no necesariamente la actividad real del usuario fuera del OS — si se enviaron postulaciones o pedidos por fuera del sistema, correr `/rastrear-postulaciones agregar` para que queden reflejados en la próxima corrida.

---

## Verificación de Salud del Pipeline

**TU CUELLO DE BOTELLA: Volumen.** Cero postulaciones confirmadas en 117 días (17 semanas) desde el inicio del sistema — no es un problema de esta semana puntual, es el mismo patrón desde el día 1. La particularidad de hoy: esto **no** es un problema de falta de material. Según la Parte 1 de hoy, ya existen **3 CVs con score de cobertura ≥70/100, generados y verificados** (dos para Deel, uno para VTEX), redactados entre 59 y 93 días atrás. No hace falta generar nada nuevo ni seguir escaneando — la acción pendiente es puramente de ejecución: abrir esos 3 borradores y enviarlos. Si después de enviarlos no hay roles nuevos con score ≥70, ahí sí correspondería expandir la lista de targets o ajustar criterios en `plan-carrera.md`, pero ese no es el cuello de botella de hoy.

Cuello de botella secundario, en espera detrás del de volumen: **referidos**. Los 6 contactos de alta prioridad en `rastreador-conexiones.md` (Elena Yndurain en Microsoft, Virginia Silvero y Bernardo Manzella en Globant, Melina Ruggeri en Salesforce, Maria Jose Trejo Conde y Pedro Alejandro Santamarina en Mercado Libre) llevan identificados desde hace semanas sin que se haya enviado ningún pedido. Postular los 3 CVs listos sin antes intentar el camino de referido en esas mismas empresas desaprovecha la ventaja de conversión 5x que señala la filosofía del OS.

---

## Coaching de Persona

### Candidato Remoto

`plan-carrera.md` marca modalidad **remoto excluyente** como filtro duro (actualizado 2026-08-12): ningún rol híbrido o presencial, aunque el resto del fit sea fuerte.

- El escaneo de roles de la Parte 1 de hoy aplicó el filtro correctamente: **Kavak** fue salteado por modalidad (el "AI Product Manager" en Buenos Aires es híbrido, 3 días desde casa) y **Naranja X** sigue excluida del pipeline activo en `rastreador-conexiones.md` por la misma razón. Ningún rol híbrido/presencial se filtró hacia adentro por error.
- La Parte 2 de hoy confirmó que activó MODO REMOTO y priorizó explícitamente empresas remote-friendly con gap de cobertura para el próximo lote de 25 solicitudes: Deel, GitLab, Nubank, VTEX, Kavak, Atlassian, Shopify, Stripe — consistente con la regla de ≥50% del lote hacia empresas remote-friendly.
- Sin acción adicional necesaria en este frente hoy; el filtro está funcionando como se definió.

---

## Coaching de Debilidades de Entrevista

**Salteado.** `historial-entrevistas.md` tiene 0 entrevistas registradas (menos de 3) — no hay datos suficientes para identificar patrones de debilidad ni generar drills. Esta sección se reactivará automáticamente después de `/debrief-entrevista` en entrevistas reales.

---

## Stack de Prioridades de Hoy

1. **Enviar los 3 CVs ya generados y verificados** (2 para Deel — rol "Country Product Manager - LATAM", 1 para VTEX). Cero trabajo adicional requerido — es la acción de mayor apalancamiento pendiente desde hace semanas.
2. **Activar los 6 pedidos de referido identificados** en `rastreador-conexiones.md` (Elena Yndurain, Virginia Silvero, Bernardo Manzella, Melina Ruggeri, Maria Jose Trejo Conde, Pedro Alejandro Santamarina) con `/pedir-referido [nombre] + [rol]`, priorizando Deel y VTEX si hay contacto en esas empresas, o Microsoft/Globant/Salesforce/Mercado Libre en su defecto. Sumar los 5 mensajes de reactivación de 15 minutos ya redactados en briefings previos (Amazon, Apple, Google, Salesforce, Atlassian) si todavía no se enviaron.
3. **Registrar cada envío** con `/rastrear-postulaciones agregar` (postulaciones) y actualizar manualmente `rastreador-conexiones.md` con conexiones nuevas exportadas de LinkedIn — el archivo lleva 113 días sin tocar y es la causa raíz de que este briefing no pueda confirmar pipeline real.
4. **Si hay tiempo:** correr las 8 búsquedas de LinkedIn sugeridas en la Parte 2 de hoy (Deel, GitLab, Nubank, VTEX, Kavak, Atlassian, Shopify, Stripe) y pegar los resultados para desbloquear el próximo lote real de 25 solicitudes de conexión.

Tiempo estimado: 35 minutos total (10 min enviar CVs, 15 min referidos/reactivaciones, 10 min actualizar trackers).
