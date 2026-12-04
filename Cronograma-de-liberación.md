# Cronograma de liberación — EcomPacific

**Planificación inicial:** 10 de octubre al 11 de noviembre de 2026.  
**Cierre interno del proyecto previsto:** 13 de diciembre de 2026.  
**Sustentación ante el docente:** 16 de diciembre de 2026 como fecha tentativa, pendiente de confirmación. No equivale al cierre interno.

## Plan por sprint

| Sprint | Fechas (Colombia) | Objetivo y alcance |
|---|---|---|
| **Sprint 1** | 18–29 de noviembre | Catálogo público y avance del detalle. El inicio se reprogramó del 12–15 al 18–22 de noviembre; el cierre efectivo fue el 29 de noviembre. |
| **Sprint 2** | 30 de noviembre–3 de diciembre (planificado) | Detalle de producto, acceso administrativo y avance en creación de productos. Las integraciones del frontend registradas el 4 de diciembre quedan como evidencia posterior al corte. |
| **Sprint 3** | 4–6 de diciembre (planificado) | Priorizar la integración y comprobación del catálogo administrativo, visibilidad, existencias y carrito, de acuerdo con la capacidad del equipo. |
| **Sprint 4** | 7–13 de diciembre (planificado) | Priorizar el flujo de pedidos, la integración y las pruebas del MVP; preparar las evidencias de entrega. Búsqueda y filtros solo si queda capacidad. |

Las historias pendientes no se marcan como terminadas por fecha ni por integrar un PR. Se revisan contra sus criterios de aceptación y la [[Definición de Terminado]].

## Calendario de actividades y evidencias

El avance con el docente se prepara los miércoles. Las fechas de cierre de la tabla indican el corte del plan, no confirman que se haya realizado una Sprint Review, una retrospectiva ni un Daily. Las fechas reales, los participantes y las evidencias de esas actividades se registran cuando estén disponibles.

### Sprint 2: evidencia de integración

- **Backend durante el período:** [PR #94](https://github.com/brayanrodallega/EcomPacific/pull/94), creación de productos (HU-04), se integró el 1 de diciembre a las 7:41 p. m. (Colombia) a la rama de autenticación administrativa; ese merge no demuestra por sí solo que el cambio esté integrado en `sprint-2`.
- **Frontend posterior al corte:** el 4 de diciembre (hora de Colombia) se integraron en `sprint-2` el [detalle de producto, PR #98](https://github.com/brayanrodallega/EcomPacific/pull/98) a las 00:06, el [acceso administrativo, PR #99](https://github.com/brayanrodallega/EcomPacific/pull/99) a las 00:12 y el [formulario de nuevo producto, PR #100](https://github.com/brayanrodallega/EcomPacific/pull/100) a las 00:26.
- **Validación posterior al corte:** las [[Pruebas integradas del catálogo y la administración]] registran la comprobación local de HU-01 a HU-04 del 4 de diciembre. Los resultados no sustituyen la revisión del equipo ni implican el cierre automático de las historias.

- **Cierre operativo del Sprint 2:** registrado el 4 de diciembre. Se mantiene el corte planificado del 3. Sprint Review y retrospectiva: sin acta registrada.
- **Sprint 3 (4–6 de diciembre):** se trasladan los pendientes #73, #81 y #85. Se continúa la edición de productos (#23) y se planifican visibilidad (#24) y existencias (#25).

## Cierre de los sprints 1 y 2

Resumen elaborado el 4 de diciembre a partir del historial de GitHub y las pruebas registradas. No es un acta de reunión; las mejoras quedan como propuestas para el equipo.

### Sprint 1 · Cierre: 29 de noviembre

- **Resultado:** se avanzó en el catálogo público y quedó integrada la consulta de detalle en el backend ([PR #79](https://github.com/brayanrodallega/EcomPacific/pull/79)). La conexión de la pantalla de detalle a la API se integró después, en el PR #98.
- **Mejora propuesta:** al iniciar el sprint, dividir cada historia en subtareas y dejarlas con responsable y criterio de aceptación en el tablero.

### Sprint 2 · Corte: 3 de diciembre; cierre registrado: 4 de diciembre

- **Resultado:** los PR #98, #99 y #100 integraron el detalle, el acceso administrativo y la creación de productos el 4 de diciembre, después del corte. Las [[Pruebas integradas del catálogo y la administración]] registran lo comprobado localmente. Los pendientes se trasladaron al Sprint 3 sin cerrar historias por el solo hecho de fusionarlas.
- **Mejora propuesta:** confirmar la rama destino y quién revisará cada PR antes de abrirlo.

## Hitos de liberación

- **v0.1:** catálogo y detalle verificables, con evidencia de los criterios de aceptación.
- **6 de diciembre — corte de Sprint 3:** incremento integrado para revisión interna, sujeto a validación.
- **13 de diciembre — objetivo de entrega interna v1.0:** versión con funcionalidades terminadas y evidencia de pruebas. La sustentación ante el docente se coordina por separado.

Las versiones son acumulativas. Las historias que no cumplen la Definición de Terminado regresan al Product Backlog para revisar su prioridad y selección.
