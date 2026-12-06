# 02 · Acta de Sprint Review — versión 0.3.0

- Sprint: cierre de la Fase 4 (condensa S1–S8 del plan de seis meses)
- Fecha de la sesión: 2 de diciembre de 2026
- Modalidad: conversación escrita por mensajería entre los dos integrantes
- Participantes: Product Owner Edward David Ordóñez; Scrum Master Luisa Fernanda Fernández
- Incremento demostrado: versión 0.3.0 del repositorio (rama main)
- Repositorio: https://github.com/edward-dev2/plataforma-gestion-emergencias
- Video de demostración: https://youtu.be/qVKXPeC6fBA

## Objetivo del cierre

Validar el prototipo 0.3.0: registro de emergencias con ubicación, autenticación por roles y visualización en el mapa, según los criterios de aceptación de las historias del alcance de la Fase 4.

## Historias y resultados demostrados

| HU / Issue | Estado al cierre | Criterios de aceptación verificados | Demostración | Evidencia |
|---|---|---|---|---|
| HU-02 (#9) | Hecha | Formulario con tipo, descripción (mínimo 10 caracteres) y ubicación; estado Recibido; número de seguimiento | Registro de un reporte de prueba y visualización en el listado del operador | Repositorio #9; video de demostración |
| HU-01 (#8) | Parcial | Inicio de sesión con JWT | Login de cuenta de demostración | Repositorio #8 |
| HU-03 (#10) | Parcial | Selección del punto en el mapa | Ubicación manual del reporte | Repositorio #10 |
| HU-05 (#12) | Parcial | Marcadores de emergencias en el mapa | Carga del mapa con el reporte | Repositorio #12 |
| HU-07 (#14) | Parcial | Listado con filtro por estado | Panel del operador | Repositorio #14 |
| HU-08 (#15) | Parcial | Cambios de estado Pendiente, En atención y Resuelta | Actualización de estado desde el panel | Repositorio #15 |

## Resultado de la revisión

- Objetivo del cierre: cumplido de forma parcial para el alcance de la Fase 4.
- Incremento usable: registro de reportes con ubicación en el mapa, autenticación por rol y actualización básica de estados.
- Comentarios del equipo: el flujo completo (reporte, mapa y listado del operador) quedó funcional; faltan criterios de las historias parciales y las pendientes.

## Decisiones y pendientes al cierre

- Orden de continuación: HU-01 (registro de usuarios y consentimiento); HU-03 (GPS y validación de zona urbana); luego filtros, prioridad y estados faltantes de HU-05, HU-07 y HU-08.
- Historias que pasan a los sprints siguientes: HU-04, HU-06, HU-09, HU-10, HU-11, HU-12 y HU-13.
- Pendiente de validación: cronometraje del tiempo de reporte (meta ≤ 3 minutos) en prueba observacional con usuarios.

## Evidencias adjuntas

- Issues del backlog: #8 a #20 del repositorio.
- Milestones S1–S12 con el avance por sprint.
- Tablero Scrum (Backlog, En progreso, Hecho) con las trece historias.
- Video de demostración: https://youtu.be/qVKXPeC6fBA
