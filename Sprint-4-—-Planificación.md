# Sprint 4 — Planificación

**Ventana del tablero:** 7 al 13 de diciembre de 2026. **Estado:** 15 subtareas en Ready, vinculadas como sub-issues de HU-10 a HU-13. Sprint Planning realizado el 7 de diciembre. Demostración del 75 % prevista para el miércoles 9. El 13 es el cierre interno y la meta de los cuatro hitos; la entrega final es el miércoles 16 de diciembre. La sustentación no está confirmada.

## Acuerdos del Sprint Planning · 7 de diciembre de 2026

- Se presentó el tablero al equipo, se repasaron las cuatro historias (HU-10 a HU-13) y se comunicaron las asignaciones individuales. Las tareas que están en **Ready** quedan dentro del Sprint 4. Los responsables, prioridades, tamaños y estimaciones se consultan en cada tarjeta.
- El equipo trabajará desde `sprint-4`, creada desde `develop` después de integrar Sprint 3. `develop` se mantiene como base de la demo.
- Para el avance del **75 % del miércoles 9 de diciembre**, se mostrará el incremento funcional del Sprint 3. Se añadirán avances del Sprint 4 solo si están listos y verificados.
- Si alguien termina lo asignado y tiene disponibilidad, podrá apoyar a otro integrante para cumplir el cierre interno del 13. Las dudas se canalizan con Brayan.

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

Priorizar el flujo de pedidos; probar la última unidad, reintentos y cancelación con datos ficticios. Rama de trabajo: `sprint-4`, creada desde `develop` en `94116c4`.

[[Daily Scrum — Sprint 4]] · [[Sprint Review y Retrospectiva — Sprint 4]] · [Tablero](https://github.com/users/brayanrodallega/projects/5/views/2)

## Seguimiento al cierre del período

**Cierre técnico y documental:** el incremento quedó integrado y publicado en Railway con el PR #172. Las pruebas locales y la comprobación pública de Railway se documentan por separado. El Sprint 4 quedó cerrado técnica y documentalmente, con el Daily asíncrono y la retrospectiva reconstruida desde las evidencias. No se registran reuniones celebradas ni aceptación formal del Product Owner.

- PR backend: [#158](https://github.com/brayanrodallega/EcomPacific/pull/158), [#159](https://github.com/brayanrodallega/EcomPacific/pull/159), [#160](https://github.com/brayanrodallega/EcomPacific/pull/160), [#163](https://github.com/brayanrodallega/EcomPacific/pull/163). PR frontend: [#167](https://github.com/brayanrodallega/EcomPacific/pull/167), [#166](https://github.com/brayanrodallega/EcomPacific/pull/166), [#165](https://github.com/brayanrodallega/EcomPacific/pull/165), [#164](https://github.com/brayanrodallega/EcomPacific/pull/164). Datos QA: [#168](https://github.com/brayanrodallega/EcomPacific/pull/168).
- La anotación anterior de tareas Ready o PR abiertos conserva el contexto del Planning. El seguimiento al cierre está en [[Pruebas integradas del catálogo y la administración]] y el tablero.
- Los registros documentales están completos en [[Daily Scrum — Sprint 4]] y [[Sprint Review y Retrospectiva — Sprint 4]]. El [tablero de retrospectiva en Miro](https://miro.com/app/board/uXjVEFk8ubw=/?moveToWidget=3458764693335302599) conserva los insumos de mejora.
