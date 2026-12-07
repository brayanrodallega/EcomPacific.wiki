# Sprint Review y Retrospectiva — Sprint 3

**Fecha de la retrospectiva:** 6 de diciembre de 2026. **Estado:** retrospectiva realizada; cierre técnico del 7 de diciembre.

## Sprint Review: evidencia disponible y por completar

- Edición integrada: [PR #105](https://github.com/brayanrodallega/EcomPacific/pull/105). Resultado en navegador y base temporal: edición activa e inactiva, persistencia y cancelación. La HU-05 [#23](https://github.com/brayanrodallega/EcomPacific/issues/23) sigue abierta, con datos de prueba [#89](https://github.com/brayanrodallega/EcomPacific/issues/89) pendientes.
- Backend integrado en `sprint-3` el 4 de diciembre: visibilidad [PR #121](https://github.com/brayanrodallega/EcomPacific/pull/121) ([#101](https://github.com/brayanrodallega/EcomPacific/issues/101)), ajuste de existencias [PR #122](https://github.com/brayanrodallega/EcomPacific/pull/122) ([#103](https://github.com/brayanrodallega/EcomPacific/issues/103)) y stock en catálogo y detalle [PR #123](https://github.com/brayanrodallega/EcomPacific/pull/123) ([#110](https://github.com/brayanrodallega/EcomPacific/issues/110)). Las tres subtareas están en «Done».
- La validación de existencias rechaza vacíos y booleanos y permite cero explícito. Para el contrato de stock, el backend compiló y pasaron 25 pruebas del repositorio y una comprobación local adicional. El PR #123 no implementa ni reserva inventario para el carrito.
- Las HU-06 a HU-09 ([#24](https://github.com/brayanrodallega/EcomPacific/issues/24), [#25](https://github.com/brayanrodallega/EcomPacific/issues/25), [#26](https://github.com/brayanrodallega/EcomPacific/issues/26), [#27](https://github.com/brayanrodallega/EcomPacific/issues/27)) siguen abiertas. Al cierre, registrar qué flujos se demostraron y aceptaron, sus evidencias y los pendientes. La prueba concurrente con pedidos sigue pendiente hasta la integración de ese flujo.
- Fecha, participantes y aceptación del equipo: por registrar.

## Retrospectiva

### Qué hicimos bien

- Validamos en Railway los flujos de visibilidad, existencias y carrito, y dejamos las pruebas registradas en comentarios de GitHub.
- El backend y el frontend reportaron terminado su alcance del sprint. Las tareas de frontend [#102](https://github.com/brayanrodallega/EcomPacific/issues/102), [#104](https://github.com/brayanrodallega/EcomPacific/issues/104), [#111](https://github.com/brayanrodallega/EcomPacific/issues/111) y [#119](https://github.com/brayanrodallega/EcomPacific/issues/119) quedaron cerradas tras la validación.

### Qué no funcionó

- Parte de la integración de frontend se concentró al cierre. El formulario de edición necesitó una segunda pasada para mantener un solo guardado y ajustarse a Figma.
- Los pendientes de base de datos no quedaron confirmados al cierre de la reunión.

### Puntos de mejora

- Revisar bloqueos y PR abiertos a mitad del sprint, no solo durante el cierre.
- Cotejar el flujo con Figma y sus criterios de aceptación antes de abrir un PR. Mantener las evidencias de validación en comentarios de cada tarea.

### Conclusión

Backend y frontend terminaron el alcance reportado y validaron en Railway las tareas #102, #104, #111 y #119. El [PR #130](https://github.com/brayanrodallega/EcomPacific/pull/130) se aprobó e integró a `sprint-3`; la ejecución local y evidencia de #73 siguen pendientes. El [PR #131](https://github.com/brayanrodallega/EcomPacific/pull/131) queda abierto: el login consulta `usuarios`, no `Cliente`; el script también debe evitar sobrescribir cuentas por ID. El [PR #132](https://github.com/brayanrodallega/EcomPacific/pull/132) integró `sprint-3` a `develop`. `sprint-4` parte del mismo commit `94116c4`. Railway publicó frontend y backend desde `develop`. Los pendientes pasaron a [[Sprint 4 — Planificación]]; no consta aceptación del docente.

**Evidencia:** [Tablero de Miro de la retrospectiva](https://miro.com/app/board/uXjVEFk8ubw=/?moveToWidget=3458764692630950252). El tablero conserva sus permisos.

**Páginas relacionadas:** [[Sprint 3 — Planificación]] · [[Daily Scrum — Sprint 3]] · [[Cronograma de liberación]]
