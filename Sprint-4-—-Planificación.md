# Sprint 4 — Planificación

**Ventana del tablero:** 7 al 13 de diciembre de 2026. **Estado:** 15 subtareas en Ready, vinculadas como sub-issues de HU-10 a HU-13. La hora y los acuerdos del Sprint Planning siguen por registrar. Demostración del 75 % prevista para el miércoles 9. El 13 es el cierre interno y la meta de los cuatro hitos; el 15 es la entrega indicada por el equipo. La sustentación no está confirmada.

## Objetivo

Completar pedidos contraentrega para recogida, desde el carrito hasta la consulta y gestión en el panel, sin perder consistencia de inventario. Completar búsqueda y filtros y cerrar las verificaciones pendientes.

| Historia | Resultado esperado | Tareas |
| --- | --- | --- |
| [HU-10 #28](https://github.com/brayanrodallega/EcomPacific/issues/28) | Pedido, inventario transaccional y reintento sin duplicados | [#133](https://github.com/brayanrodallega/EcomPacific/issues/133) a [#136](https://github.com/brayanrodallega/EcomPacific/issues/136) |
| [HU-11 #29](https://github.com/brayanrodallega/EcomPacific/issues/29) | Consulta de pedidos solo para administradores | [#137](https://github.com/brayanrodallega/EcomPacific/issues/137) a [#140](https://github.com/brayanrodallega/EcomPacific/issues/140) |
| [HU-12 #30](https://github.com/brayanrodallega/EcomPacific/issues/30) | Estados válidos, auditoría y restitución única | [#141](https://github.com/brayanrodallega/EcomPacific/issues/141) a [#144](https://github.com/brayanrodallega/EcomPacific/issues/144) |
| [HU-13 #31](https://github.com/brayanrodallega/EcomPacific/issues/31) | Buscar y combinar filtros sin mostrar productos inactivos | [#145](https://github.com/brayanrodallega/EcomPacific/issues/145) a [#147](https://github.com/brayanrodallega/EcomPacific/issues/147) |

**Responsables:** Cristian (base de datos), Edwar (backend), Mario (frontend) y Brayan (coordinación y pruebas). Brayan es el único responsable de las épicas e historias padre; cada subtarea tiene su responsable individual. Los criterios de aceptación, estados y estimaciones se consultan en el tablero. Registrar la validación en comentarios.

**Prioridad:** primero el flujo de pedidos (HU-10 a HU-12, P0); después búsqueda y filtros (HU-13, P2), sin sacarlos del sprint. [Alcance de los cuatro hitos](https://github.com/brayanrodallega/EcomPacific/milestones).

## Pendientes trasladados

- Base de datos: #81, #85, #89, #106, #108, #112 y #120. El [PR #131](https://github.com/brayanrodallega/EcomPacific/pull/131) de la cuenta de prueba (#81) sigue abierto y apunta a `sprint-4`. La #73 quedó en Done del Sprint 3.
- Pruebas integradas cerradas el 7 de diciembre en Railway (`develop`): [visibilidad #107](https://github.com/brayanrodallega/EcomPacific/issues/107#issuecomment-7495959779), [existencias #109](https://github.com/brayanrodallega/EcomPacific/issues/109#issuecomment-7495975643), [agregar al carrito #113](https://github.com/brayanrodallega/EcomPacific/issues/113#issuecomment-7495977297) y [revisar carrito #117](https://github.com/brayanrodallega/EcomPacific/issues/117#issuecomment-7495978758). La concurrencia al registrar pedidos sigue en HU-10.
- Revisar #41 y #45 por separado antes de decidir si requieren trabajo adicional. #53 y #54 ya quedaron cerradas como duplicados de #32 y #33.

Priorizar el flujo de pedidos; probar la última unidad, reintentos y cancelación con datos ficticios. Registrar el Daily, la Review y la retrospectiva cuando ocurran. Rama de trabajo: `sprint-4`, creada desde `develop` en `94116c4`.

[[Daily Scrum — Sprint 4]] · [[Sprint Review y Retrospectiva — Sprint 4]] · [Tablero](https://github.com/users/brayanrodallega/projects/5/views/2)
