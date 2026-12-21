# Parte 3: Pipeline y Coaching - Lunes, 21 de Diciembre de 2026

## Gate de Calidad

- **plan-carrera.md:** datos reales, no placeholders. Pasa el gate — se usa para detección de persona y coaching.
- **historial-entrevistas.md:** vacío (0 entrevistas registradas, solo placeholders de template: `[Fecha]`, `[Empresa]`, etc.). No bloquea el resto del briefing — se saltea la sección de Coaching de Debilidades de Entrevista más abajo, como indica el flujo.
- **app-tracker.md:** no existe. Pipeline armado desde fuentes alternativas: `empresas-objetivo.md` (sin campos de Estado poblados por postulación), `rastreador-conexiones.md` (última actualización real 2026-08-13 — 130 días), `historial-entrevistas.md` (0 registros) y los briefings de hoy (`2026-12-21-part1-roles.md`, `2026-12-21-part2-networking.md`), que confirman 0 postulaciones enviadas en 134 días de sistema.

Función objetivo detectada en `plan-carrera.md`: Product Manager / Product Owner (IC senior, Lead/Head, o especialización en IA — tres caminos abiertos, sin orden de preferencia estricto). Benchmarks y drills de esta corrida se adaptan a PM/PO.

---

## Resumen del Pipeline

| Etapa | Cantidad | Detalles |
|---|---|---|
| Postulado (esperando) | 0 | N/A — ninguna postulación registrada en 134 días de sistema |
| Referido solicitado | 0 | 6 mensajes de reactivación ya redactados (ver Parte 2 de hoy) pero ninguno enviado — `rastreador-conexiones.md` no registra un solo pedido de referido enviado |
| Entrevista programada | 0 | Sin entrevistas programadas |
| Entrevistado (esperando resultado) | 0 | |
| Etapa de oferta | 0 | |
| Rechazado esta semana | 0 | |

**Total de postulaciones activas:** 0
**Entrevistas esta semana:** 0

**Nota de contexto (no es ruido, es el dato central de hoy):** el sistema ya tiene 3 CVs con score de cobertura ≥70 listos (2 para Deel, 1 para VTEX) y 6 mensajes de reactivación de referido redactados y verificados contra `biblioteca-experiencias.md`. Ninguno de los dos salió del sistema hacia una postulación real o un mensaje real de LinkedIn. El pipeline está en cero no por falta de insumos, sino porque nada construido se convirtió todavía en una acción externa.

---

## Verificación de Salud del Pipeline

**TU CUELLO DE BOTELLA: Volumen — con una causa raíz específica, no falta de esfuerzo.**

0 postulaciones esta semana (y 0 en las 20 semanas del sistema). La plantilla estándar diría simplemente "enviar al menos 2 hoy", pero el dato real de hoy (ver Parte 1) es más preciso: esta sesión automática corrió `get_environment` y confirmó que el entorno de esta cuenta tiene `network.type: "limited"` con `allowed_hosts: []` — ningún sitio de carreras, ATS (Greenhouse, Lever) o dominio corporativo es alcanzable desde una corrida desatendida. `create_environment`/`update_environment` requieren una aprobación interactiva que, por diseño, no puede darse en una corrida automática. Esta es la 28ª corrida consecutiva documentando exactamente el mismo bloqueo.

Esto significa que el gap no es de research ni de preparación — ya hay 3 CVs con score ≥70 y 6 mensajes de referido listos — sino de que una sesión interactiva (vos, no el sistema automático) apruebe el acceso de red necesario, o directamente tome lo ya construido y lo mande a mano a LinkedIn/portales de carrera. Ninguna corrida automática futura va a cambiar este número mientras ese paso no se dé.

---

## Coaching de Persona

### Candidato Remoto — Activo
`plan-carrera.md` marca "Remoto excluyente" como filtro duro (actualizado 2026-08-12). Revisando el escaneo de roles de Parte 1 de hoy: los únicos leads nuevos con modalidad confirmada eran híbridos/presenciales (Kavak Buenos Aires, Globant Buenos Aires, VTEX restringido a Brasil) y se descartaron correctamente, consistente con el filtro. Parte 2 de hoy priorizó networking hacia empresas remote-friendly confirmadas (Deel, GitLab, Mercado Libre, Globant, Microsoft, Salesforce). Sin inconsistencias a corregir hoy.

No aplican los modos Career Returner (gap real de ~1 mes, no requiere narrativa de gap extendido), Director+/Empleado (usuario en búsqueda activa, no empleado) ni Founder a Empleado (sin founder/CEO en la experiencia cargada).

---

## Coaching de Debilidades de Entrevista

**Salteado.** `historial-entrevistas.md` tiene 0 entrevistas registradas (solo placeholders de template) — menos de 3 entrevistas, no hay patrones de debilidad que calcular todavía. Esta sección se activa automáticamente después de `/debrief-entrevista` en entrevistas reales.

---

## Stack de Prioridades de Hoy

1. **Sacar lo ya construido del sistema, a mano.** Abrí una sesión interactiva y: (a) copiá los 6 mensajes de reactivación de referido de `briefings/2026-12-21-part2-networking.md` y envialos desde LinkedIn directamente (verificá primero el tratamiento vos/tú y el país de cada contacto, marcado [VERIFICAR] en esa sección); (b) postulá con los 2 CVs de Deel y 1 de VTEX (score ≥70) en los portales reales de cada empresa. Ninguna corrida automática puede hacer esto por vos — es la acción de mayor apalancamiento de los últimos 134 días.
2. **Exportar un CSV fresco de LinkedIn** (`Connections.csv`) e importarlo para actualizar `rastreador-conexiones.md` (130 días sin tocar). Esto es lo único que desbloquea que el sistema pueda medir conexiones nuevas, aceptaciones y seguimientos reales en vez de repetir los mismos 6 contactos cada día.
3. **Decidir sobre el acceso de red del entorno.** Si querés que las próximas corridas automáticas puedan verificar vacantes reales en Greenhouse/Lever/dominios de carrera (en vez de solo `WebSearch` sin poder confirmar vigencia), aprobá un cambio de entorno con esos hosts en una sesión interactiva.
4. **Si hay tiempo:** ejecutar `/rastrear-postulaciones agregar` para las 3 postulaciones del paso 1 apenas las envíes, así el pipeline de mañana ya no arranca en cero.

Tiempo estimado: 20-25 minutos (mayormente acción manual fuera del sistema: enviar lo ya redactado, no generar contenido nuevo).
