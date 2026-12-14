# Cronograma de liberación — EcomPacific

**Planificación inicial:** 10 de octubre al 11 de noviembre de 2026.  
**Cierre interno del proyecto previsto:** 13 de diciembre de 2026.  
**Demo de avance (75 %):** miércoles 9 de diciembre.  
**Entrega final:** miércoles 16 de diciembre de 2026.  
**Sustentación ante el docente:** fecha por confirmar. No equivale al cierre interno ni a la entrega.

## Plan por sprint

| Sprint | Fechas (Colombia) | Objetivo y alcance |
|---|---|---|
| **Sprint 1** | 18–29 de noviembre | Catálogo público y avance del detalle. El inicio se reprogramó del 12–15 al 18–22 de noviembre; el cierre efectivo fue el 29 de noviembre. |
| **Sprint 2** | 30 de noviembre–3 de diciembre (planificado) | Detalle de producto, acceso administrativo y avance en creación de productos. Las integraciones del frontend registradas el 4 de diciembre quedan como evidencia posterior al corte. |
| **Sprint 3** | 4–6 de diciembre (planificado) | Priorizar la integración y comprobación del catálogo administrativo, visibilidad, existencias y carrito, de acuerdo con la capacidad del equipo. |
| **Sprint 4** | 7–13 de diciembre (planificado) | Priorizar el flujo de pedidos, la integración y las pruebas del MVP; preparar las evidencias de entrega. Incluye búsqueda y filtros (HU-13, P2), después del flujo de pedidos (HU-10 a HU-12, P0). |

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

## Seguimiento de tareas por sprint

Estado consultado el **4 de diciembre de 2026**. Los cierres de las issues reflejan su estado al consultar el tablero, no la fecha en que se ejecutó cada actividad.

| Sprint | Trabajo verificado | Pendientes o seguimiento |
| --- | --- | --- |
| **1** · 18–29 nov. | Catálogo público, HU-01 [#18](https://github.com/brayanrodallega/EcomPacific/issues/18), ya cerrado: datos de prueba, consulta, pantalla y coordinación de pruebas ([#68](https://github.com/brayanrodallega/EcomPacific/issues/68), [#69](https://github.com/brayanrodallega/EcomPacific/issues/69), [#70](https://github.com/brayanrodallega/EcomPacific/issues/70), [#71](https://github.com/brayanrodallega/EcomPacific/issues/71)). El backend de detalle entró con [PR #79](https://github.com/brayanrodallega/EcomPacific/pull/79). | La conexión del detalle en frontend llegó después, con [PR #98](https://github.com/brayanrodallega/EcomPacific/pull/98). |
| **2** · 30 nov.–3 dic. (corte) | Detalle y acceso administrativo: subtareas de integración y prueba cerradas ([#74](https://github.com/brayanrodallega/EcomPacific/issues/74), [#75](https://github.com/brayanrodallega/EcomPacific/issues/75), [#76](https://github.com/brayanrodallega/EcomPacific/issues/76), [#82](https://github.com/brayanrodallega/EcomPacific/issues/82), [#83](https://github.com/brayanrodallega/EcomPacific/issues/83), [#84](https://github.com/brayanrodallega/EcomPacific/issues/84)). Creación: API, formulario y prueba integrados ([#86](https://github.com/brayanrodallega/EcomPacific/issues/86), [#87](https://github.com/brayanrodallega/EcomPacific/issues/87), [#88](https://github.com/brayanrodallega/EcomPacific/issues/88)). Los PR [PR #98](https://github.com/brayanrodallega/EcomPacific/pull/98), [PR #99](https://github.com/brayanrodallega/EcomPacific/pull/99), [PR #100](https://github.com/brayanrodallega/EcomPacific/pull/100) entraron el 4 dic., después del corte. | Las historias [#20](https://github.com/brayanrodallega/EcomPacific/issues/20), [#21](https://github.com/brayanrodallega/EcomPacific/issues/21), [#22](https://github.com/brayanrodallega/EcomPacific/issues/22) siguen abiertas. Pasaron al Sprint 3 los datos de detalle, la cuenta de prueba y la verificación del esquema ([#73](https://github.com/brayanrodallega/EcomPacific/issues/73), [#81](https://github.com/brayanrodallega/EcomPacific/issues/81), [#85](https://github.com/brayanrodallega/EcomPacific/issues/85)). |
| **3** · 4–6 dic. (registro histórico al 4 de diciembre) | Edición, HU-05 [#23](https://github.com/brayanrodallega/EcomPacific/issues/23): [PR #105](https://github.com/brayanrodallega/EcomPacific/pull/105) se fusionó en `sprint-3` el 4 dic. a las 10:41 a. m. de Colombia. Backend, formulario y coordinación ([#90](https://github.com/brayanrodallega/EcomPacific/issues/90), [#91](https://github.com/brayanrodallega/EcomPacific/issues/91), [#92](https://github.com/brayanrodallega/EcomPacific/issues/92)) figuran cerrados. El PR documenta las pruebas de edición, persistencia, cancelación y visibilidad. | La HU-05 sigue abierta, con datos de prueba [#89](https://github.com/brayanrodallega/EcomPacific/issues/89) pendientes. El comportamiento del historial de pedidos no se verificó. |

### Sprint 3: tareas que estaban en Ready al 4 de diciembre

| Historia | Backend | Frontend | Base de datos | Coordinación y evidencia |
| --- | --- | --- | --- | --- |
| **HU-06 · Visibilidad** [#24](https://github.com/brayanrodallega/EcomPacific/issues/24) | Cambiar estado [#101](https://github.com/brayanrodallega/EcomPacific/issues/101) | Acción en el panel [#102](https://github.com/brayanrodallega/EcomPacific/issues/102) | Datos activo/inactivo [#106](https://github.com/brayanrodallega/EcomPacific/issues/106) | Prueba y registro [#107](https://github.com/brayanrodallega/EcomPacific/issues/107) |
| **HU-07 · Existencias** [#25](https://github.com/brayanrodallega/EcomPacific/issues/25) | Ajuste validado [#103](https://github.com/brayanrodallega/EcomPacific/issues/103) | Edición de stock en panel [#104](https://github.com/brayanrodallega/EcomPacific/issues/104) | Datos y consistencia [#108](https://github.com/brayanrodallega/EcomPacific/issues/108) | Prueba y registro [#109](https://github.com/brayanrodallega/EcomPacific/issues/109) |
| **HU-08 · Agregar al carrito** [#26](https://github.com/brayanrodallega/EcomPacific/issues/26) | Contrato público y disponibilidad [#110](https://github.com/brayanrodallega/EcomPacific/issues/110) | Agregar y conservar selección [#111](https://github.com/brayanrodallega/EcomPacific/issues/111) | Datos con stock limitado [#112](https://github.com/brayanrodallega/EcomPacific/issues/112) | Prueba y registro [#113](https://github.com/brayanrodallega/EcomPacific/issues/113) |

El carrito de HU-08 no reserva stock; editar el carrito y registrar pedidos corresponden a otras historias. La fuente del estado en vivo es el [tablero de EcoPacific](https://github.com/users/brayanrodallega/projects/5/views/2).

## Hitos de liberación

- **v0.1:** catálogo y detalle verificables, con evidencia de los criterios de aceptación.
- **6 de diciembre — corte de Sprint 3:** incremento integrado para revisión interna, sujeto a validación.
- **13 de diciembre — objetivo de entrega interna v1.0:** versión con funcionalidades terminadas y evidencia de pruebas. La sustentación ante el docente se coordina por separado.

Las versiones son acumulativas. Las historias que no cumplen la Definición de Terminado regresan al Product Backlog para revisar su prioridad y selección.

## Actualización al 7 de diciembre

- **Sprint 3:** el incremento se integró en `develop` con el [PR #132](https://github.com/brayanrodallega/EcomPacific/pull/132). Incluye visibilidad, existencias y carrito. La [tarea #73](https://github.com/brayanrodallega/EcomPacific/issues/73) quedó en Done; la cuenta administrativa [#81](https://github.com/brayanrodallega/EcomPacific/issues/81) y el [PR #131](https://github.com/brayanrodallega/EcomPacific/pull/131) siguen abiertos en Sprint 4.
- **Sprint 4:** consulta la [[Sprint 4 — Planificación]] para los flujos de pedidos, búsqueda y filtros, y el tablero para el estado de las subtareas. El 13 de diciembre es el corte interno para integrar, probar y corregir antes de la entrega.

## Seguimiento al cierre del Sprint 4 · 13 de diciembre de 2026

El 13 de diciembre de 2026 (Colombia), [#172](https://github.com/brayanrodallega/EcomPacific/pull/172) promovió Sprint 4 a develop (revisión 30943b619ded6851a11a3660e222cd2bb763d670). Railway confirmó ambos servicios activos y la comprobación pública pasó. El Sprint 4 quedó cerrado técnica y documentalmente, con el Daily asíncrono y la retrospectiva reconstruida desde las evidencias. No se registran reuniones celebradas ni aceptación formal del Product Owner. Las 11 historias y 4 épicas quedaron cerradas; la validación pública en Railway se hizo sin escribir datos.

- El incremento reúne HU-10 a HU-13 ([#28](https://github.com/brayanrodallega/EcomPacific/issues/28), [#29](https://github.com/brayanrodallega/EcomPacific/issues/29), [#30](https://github.com/brayanrodallega/EcomPacific/issues/30), [#31](https://github.com/brayanrodallega/EcomPacific/issues/31)), evidencias del flujo integrado y los scripts QA de [#168](https://github.com/brayanrodallega/EcomPacific/pull/168). Los PR anteriores de datos [#153](https://github.com/brayanrodallega/EcomPacific/pull/153), [#154](https://github.com/brayanrodallega/EcomPacific/pull/154), [#155](https://github.com/brayanrodallega/EcomPacific/pull/155), [#156](https://github.com/brayanrodallega/EcomPacific/pull/156), [#157](https://github.com/brayanrodallega/EcomPacific/pull/157), [#161](https://github.com/brayanrodallega/EcomPacific/pull/161) fueron cerrados como reemplazados, con historial conservado.
- Estado de entrega y verificación: [[Despliegue en Railway]]. Cierre documental: [[Daily Scrum — Sprint 4]] y [[Sprint Review y Retrospectiva — Sprint 4]].
