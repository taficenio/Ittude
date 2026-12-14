# Parte 3: Pipeline y Coaching - Lunes, 14 de Diciembre de 2026

## Gate de Calidad

- **`plan-carrera.md`:** completo, con datos reales (no placeholders). No bloquea.
- **`historial-entrevistas.md`:** vacío -- 0 entrevistas registradas, solo placeholders de template (`[Fecha]`, `[Empresa]`, etc.). No bloquea el resto del briefing, pero la sección de Coaching de Debilidades de Entrevista se saltea más abajo.
- **`app-tracker.md`:** no existe en el repo. El Resumen del Pipeline se reconstruye desde `empresas-objetivo.md`, `rastreador-conexiones.md`, `historial-entrevistas.md` y los briefings de hoy (`2026-12-14-part1-roles.md`, `2026-12-14-part2-networking.md`), que ya hicieron este mismo ejercicio hoy con las mismas fuentes.

**Conclusión del gate: no bloqueado.** El sistema tiene suficiente contexto real para generar este briefing completo.

---

## Resumen del Pipeline

| Etapa | Cantidad | Detalles |
|---|---|---|
| Postulado (esperando) | 0 | -- |
| Referido solicitado | 0 | 6 pedidos redactados en `rastreador-conexiones.md`, ninguno enviado todavía |
| Entrevista programada | 0 | -- |
| Entrevistado (esperando resultado) | 0 | -- |
| Etapa de oferta | 0 | -- |
| Rechazado esta semana | 0 | -- |

**Total de postulaciones activas:** 0
**Entrevistas esta semana:** 0

Contexto que no cabe en la tabla: el sistema ya tiene **3 CVs con score de cobertura ≥70 listos para enviar** (dos para Deel, uno para VTEX, generados y verificados en corridas anteriores) y **6 pedidos de referido completamente redactados** para contactos reales de 1er grado (Elena Yndurain - Microsoft, Virginia Silvero - Globant, Melina Ruggeri - Salesforce, Maria Jose Trejo Conde - Mercado Libre, Bernardo Manzella - Globant, Pedro Alejandro Santamarina - Mercado Libre). Ninguno de los dos salió del sistema. Hoy es el día 127 desde el inicio, primer día de la Semana 19.

---

## Verificación de Salud del Pipeline

**TU CUELLO DE BOTELLA: Volumen.** Cero postulaciones enviadas esta semana (y en las 18 semanas anteriores). Esto no es un problema de investigación o de material faltante -- el contenido ya existe y está verificado (3 CVs, 6 referidos redactados). Es puramente un problema de ejecución: nada se envió todavía.

Enviar al menos 2 hoy. No hace falta expandir la lista de targets ni ajustar criterios en `plan-carrera.md` -- ya hay roles con score ≥70 esperando ser enviados. La acción correcta no es generar más, es ejecutar lo que ya existe.

---

## Coaching de Persona

**Modo detectado: Candidato Remoto** (`plan-carrera.md`: "Remoto excluyente -- filtro duro", actualizado 2026-08-12).

- **Revisión del escaneo de roles de Parte 1:** el filtro duro de modalidad se aplicó correctamente hoy -- Kavak ("AI Product Manager", Buenos Aires, híbrido 3 días/semana) fue descartado de entrada por modalidad, no evaluado ni puntuado a pesar del fit de industria. Ningún otro rol revisado hoy llegó a puntuarse por falta de verificación de elegibilidad remota explícita para Argentina/LatAm/USA/Canadá -- comportamiento esperado del filtro, no una falla.
- **Confirmación de que Parte 2 priorizó empresas remote-friendly:** Parte 2 de hoy no generó outreach nuevo (bloqueado por falta de datos frescos de LinkedIn), pero dejó documentado el criterio para la próxima corrida una vez importado un CSV fresco: priorizar **Modo Remoto** con ≥50% de las solicitudes a empresas remote-friendly confirmadas (GitLab, Deel, Automattic, Zapier, Buffer, y las marcadas remote-friendly en `empresas-objetivo.md`). El criterio está correctamente seteado; falta el dato de entrada (CSV de LinkedIn) para ejecutarlo.

No aplican los demás modos de persona: no hay gap de carrera significativo (gap real confirmado ~1 mes, no requiere narrativa defensiva), no hay empleo actual que proteger (modo Director+/Empleado no aplica), y no hay historial de founder.

---

## Coaching de Debilidades de Entrevista

**Salteado.** `historial-entrevistas.md` no tiene entrevistas registradas (0 de 0, solo placeholders de template: `[Fecha]`, `[Empresa]`, `[Rol]`). Esta sección requiere al menos 3 entrevistas reales vía `/debrief-entrevista` para generar patrones de debilidad confiables. Se activa automáticamente una vez que haya suficiente historial real -- fabricar un puntaje o patrón sin datos violaría la regla central de "nunca inventar" del sistema.

---

## Stack de Prioridades de Hoy

1. **Enviar los 6 pedidos de referido ya redactados en `rastreador-conexiones.md`.** Empezar por Elena Yndurain (Microsoft, Director AI Product Management) y Pedro Alejandro Santamarina (Mercado Libre, Sr. Product Development Manager) -- el match más directo con la trayectoria real. Es la acción de mayor apalancamiento disponible: no requiere generar nada nuevo, solo ejecutar.
2. **Enviar los 3 CVs ya adaptados y verificados** (2x Deel, 1x VTEX). Al enviar cada uno, correr `/rastrear-postulaciones agregar` para que el pipeline empiece a reflejar actividad real en vez de "0 postulaciones, día 127".
3. **Crear `app-tracker.md`** (vía `/rastrear-postulaciones agregar` en la primera postulación) para que los próximos briefings de Parte 3 puedan calcular el Resumen del Pipeline directamente, sin reconstruirlo desde fuentes alternativas cada vez.
4. **Si hay tiempo:** exportar un `Connections.csv` fresco de LinkedIn e importarlo -- es el único paso que desbloquea solicitudes de conexión nuevas reales en la próxima Parte 2, y cierra el gap de 123 días sin actualizar `rastreador-conexiones.md`.

Tiempo estimado: 30-40 minutos total.
