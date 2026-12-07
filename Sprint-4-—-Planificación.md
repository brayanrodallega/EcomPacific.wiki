# Sprint 4 — Planificación

**Ventana del tablero:** 7 al 13 de diciembre de 2026. **Estado:** tareas preparadas; hora y acuerdos del Sprint Planning por registrar. Demostración del 75 % prevista para el miércoles 9, no entrega final.

## Objetivo

Completar pedidos contraentrega para recogida, desde el carrito hasta la consulta y gestión en el panel, sin perder consistencia de inventario. Completar búsqueda y filtros y cerrar las verificaciones pendientes.

| Historia | Resultado esperado | Tareas |
| --- | --- | --- |
| [HU-10 #28](https://github.com/brayanrodallega/EcomPacific/issues/28) | Pedido, inventario transaccional y reintento sin duplicados | [#133](https://github.com/brayanrodallega/EcomPacific/issues/133) a [#136](https://github.com/brayanrodallega/EcomPacific/issues/136) |
| [HU-11 #29](https://github.com/brayanrodallega/EcomPacific/issues/29) | Consulta de pedidos solo para administradores | [#137](https://github.com/brayanrodallega/EcomPacific/issues/137) a [#140](https://github.com/brayanrodallega/EcomPacific/issues/140) |
| [HU-12 #30](https://github.com/brayanrodallega/EcomPacific/issues/30) | Estados válidos, auditoría y restitución única | [#141](https://github.com/brayanrodallega/EcomPacific/issues/141) a [#144](https://github.com/brayanrodallega/EcomPacific/issues/144) |
| [HU-13 #31](https://github.com/brayanrodallega/EcomPacific/issues/31) | Buscar y combinar filtros sin mostrar productos inactivos | [#145](https://github.com/brayanrodallega/EcomPacific/issues/145) a [#147](https://github.com/brayanrodallega/EcomPacific/issues/147) |

**Responsables:** Cristian (base de datos), Edwar (backend), Mario (frontend) y Brayan (coordinación y pruebas). Los criterios de aceptación están en las tareas. Dejar las validaciones en comentarios.

## Pendientes trasladados

- Base de datos: #73, #81, #85, #89, #106, #108, #112 y #120.
- Pruebas integradas cerradas el 7 de diciembre en Railway (`develop`): [visibilidad #107](https://github.com/brayanrodallega/EcomPacific/issues/107#issuecomment-7495959779), [existencias #109](https://github.com/brayanrodallega/EcomPacific/issues/109#issuecomment-7495975643), [agregar al carrito #113](https://github.com/brayanrodallega/EcomPacific/issues/113#issuecomment-7495977297) y [revisar carrito #117](https://github.com/brayanrodallega/EcomPacific/issues/117#issuecomment-7495978758). La concurrencia al registrar pedidos sigue en HU-10.
- Revisar las tarjetas antiguas #41, #45, #53 y #54 contra el código ya integrado antes de decidir si hay trabajo adicional. No abrir duplicados.

Priorizar el flujo de pedidos; probar la última unidad, reintentos y cancelación con datos ficticios. Registrar el Daily, la Review y la retrospectiva cuando ocurran. Rama de trabajo: `sprint-4`, creada desde `develop` en `94116c4`.

[[Daily Scrum — Sprint 4]] · [[Sprint Review y Retrospectiva — Sprint 4]] · [Tablero](https://github.com/users/brayanrodallega/projects/5/views/2)
