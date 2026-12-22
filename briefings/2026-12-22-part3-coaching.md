# Parte 3: Pipeline y Coaching - Martes, 22 de Diciembre de 2026

## Resumen del Pipeline

**Fuente:** No existe `app-tracker.md`. Armado desde `empresas-objetivo.md` (generado 2026-08-10, sin campos de Estado poblados por postulación), `rastreador-conexiones.md` (sin actualizar desde 2026-08-13 — 131 días) e `historial-entrevistas.md` (0 entrevistas registradas, solo placeholders). Parte 1 y Parte 2 de hoy confirman 0 postulaciones enviadas en 135 días de sistema.

| Etapa | Cantidad | Detalles |
|---|---|---|
| Postulado (esperando) | 0 | — |
| Referido solicitado | 0 | 6 mensajes de reactivación redactados (Parte 2) pero sin evidencia de envío real; 0 pedidos de referido formales documentados |
| Entrevista programada | 0 | — |
| Entrevistado (esperando resultado) | 0 | — |
| Etapa de oferta | 0 | — |
| Rechazado esta semana | 0 | — |

**Total de postulaciones activas:** 0
**Entrevistas esta semana:** 0

---

## Verificación de Salud del Pipeline

**TU CUELLO DE BOTELLA: Volumen.** Sin postulaciones aún esta semana — de hecho, sin postulaciones en las 135 días que el sistema lleva corriendo. Parte 1 de hoy documenta por 29ª corrida consecutiva el mismo bloqueo estructural: el entorno de red (`env_01Nhdo2EgVvLZqjunnHQhba5`) sigue en `network.type: "limited"` con `allowed_hosts: []`, lo que impide `WebFetch` contra portales de carreras (confirmado hoy contra `jobs.a16z.com`). Esto no es falta de roles calificados — ya existen **3 CVs con score ≥70** listos (2 para Deel, 1 para VTEX) y **6 mensajes de referido/reactivación redactados** (Parte 2) que nunca salieron del sistema hacia una bandeja real.

Esto no es un cuello de botella que una corrida automática pueda resolver: aprobar un cambio de entorno (`update_environment`/`create_environment`) requiere un diálogo de aprobación con el usuario presente, igual que enviar mensajes reales por LinkedIn o postular en un portal externo. **Enviar al menos 2 postulaciones hoy** sigue siendo la recomendación de la regla de "cero volumen", pero en este caso específico el paso que realmente lo desbloquea es una acción manual fuera del sistema (ver Stack de Prioridades abajo), no otra ronda de research.

---

## Coaching de Persona

**Candidato Remoto:** `plan-carrera.md` marca "Remoto excluyente" como filtro duro (actualizado 2026-08-12) — cualquier rol con presencia física regular, aunque sea 1-2 días/semana, se descarta directamente. Parte 1 de hoy aplicó este filtro de forma consistente: el lead de Salesforce ("Product Manager, Corporate Strategy") quedó sin puntuar porque no se pudo confirmar modalidad remota, y VTEX se descartó por ubicación (roles encontrados estaban en Brasil, no elegibles para Argentina). Parte 2 de hoy sí priorizó empresas remote-friendly confirmadas (GitLab, Deel, Mercado Libre, Globant, Microsoft, Salesforce) para la reactivación de conexiones. Ninguna acción adicional requerida — el filtro se está aplicando correctamente.

No aplican los modos Career Returner (el gap real es de ~1 mes, no un gap extendido), Director+/Empleado (usuario en búsqueda activa, no empleado actualmente), ni Founder a Empleado (sin evidencia de rol de founder/CEO en `biblioteca-experiencias.md`).

---

## Coaching de Debilidades de Entrevista

Saltear esta sección — `historial-entrevistas.md` registra 0 entrevistas (menos de 3 requeridas para análisis de patrones).

---

## Stack de Prioridades de Hoy

1. **Enviar manualmente los 3 CVs ya verificados** (2 para Deel — Country Product Manager LATAM, 1 para VTEX) a través del portal real de cada empresa. El sistema no puede hacer esto por la restricción de red del entorno — es la acción de mayor apalancamiento disponible hoy y la única que rompe la racha de 135 días / 0 postulaciones.
2. **Enviar los 6 mensajes de reactivación de conexiones** redactados en la Parte 2 de hoy (Elena Yndurain, Virginia Silvero, Melina Ruggeri, Maria Jose Trejo Conde, Bernardo Manzella, Pedro Alejandro Santamarina) vía LinkedIn real. Revisar el tratamiento de "vos/tú" marcado como [VERIFICAR país] para Melina Ruggeri y Maria Jose Trejo Conde antes de enviar.
3. **Exportar un `Connections.csv` fresco de LinkedIn** e importarlo para actualizar `rastreador-conexiones.md` (131 días sin tocar) — esto es lo único que permite medir progreso real de networking en las próximas corridas en vez de repetir el mismo output.
4. **Si hay tiempo:** decidir si aprobar un cambio de entorno (agregar hosts de carreras: Greenhouse, Lever, a16z, y los dominios propios de las 13 empresas Tier 1) en una sesión interactiva, para que las próximas corridas automáticas puedan verificar vigencia de roles sin este bloqueo.

Tiempo estimado: 20-30 minutos total (envío manual de CVs y mensajes + export de CSV).
