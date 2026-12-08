# Daily Scrum — Sprint 3

**Período:** 4 al 6 de diciembre de 2026. **Estado:** daily realizada; pendientes de base de datos en revisión.

## Avances previos a la Daily del 6

Estos son los avances consultados el 4 de diciembre, antes de la daily del día 6.

| Trabajo previo verificado | Siguiente paso propuesto | Bloqueos o pendientes |
| --- | --- | --- |
| Edición integrada ([PR #105](https://github.com/brayanrodallega/EcomPacific/pull/105)). Backend de visibilidad ([PR #121](https://github.com/brayanrodallega/EcomPacific/pull/121)), existencias ([PR #122](https://github.com/brayanrodallega/EcomPacific/pull/122)) y stock para el carrito ([PR #123](https://github.com/brayanrodallega/EcomPacific/pull/123)) integrado en `sprint-3`. | Integrar y probar el frontend de visibilidad [#102](https://github.com/brayanrodallega/EcomPacific/issues/102), existencias [#104](https://github.com/brayanrodallega/EcomPacific/issues/104) y carrito [#111](https://github.com/brayanrodallega/EcomPacific/issues/111); después, editar y revisar el carrito [#119](https://github.com/brayanrodallega/EcomPacific/issues/119). | Datos de edición [#89](https://github.com/brayanrodallega/EcomPacific/issues/89) y pendientes trasladados [#73](https://github.com/brayanrodallega/EcomPacific/issues/73), [#81](https://github.com/brayanrodallega/EcomPacific/issues/81), [#85](https://github.com/brayanrodallega/EcomPacific/issues/85). Confirmar con el equipo qué falta y quién lo toma. |

## Registro por integrante

Seguimiento retrospectivo basado en el historial del proyecto. Los avances y pendientes resumen la evidencia disponible; no son transcripciones ni confirman asistencia.

| Integrante o área | Avance | Próximo paso | Impedimento o pendiente | Evidencia |
| --- | --- | --- | --- | --- |
| Brayan · coordinación y pruebas | Se verificaron visibilidad, existencias y carrito. Tras el corte, el 7 de diciembre, se integró el sprint a `develop` y se documentaron las pruebas integradas. | Preparar la rama y el arranque del Sprint 4. | No consta otro impedimento de coordinación. | [PR #132](https://github.com/brayanrodallega/EcomPacific/pull/132) y [[Pruebas integradas del catálogo y la administración]] |
| Backend | Se integraron cambios de visibilidad, existencias y consulta de stock y precios para el carrito. | Pasar al flujo de pedidos en el Sprint 4. | Registro de pedidos y concurrencia fuera del alcance cerrado del Sprint 3. | [PR #121](https://github.com/brayanrodallega/EcomPacific/pull/121), [#122](https://github.com/brayanrodallega/EcomPacific/pull/122) y [#123](https://github.com/brayanrodallega/EcomPacific/pull/123) |
| Frontend | Se terminaron y verificaron en Railway visibilidad, existencias, agregar al carrito y editar y revisar el carrito. | Continuar con las pantallas de pedidos. | No se reportó un impedimento de frontend en la Daily del 6. | [#102](https://github.com/brayanrodallega/EcomPacific/issues/102), [#104](https://github.com/brayanrodallega/EcomPacific/issues/104), [#111](https://github.com/brayanrodallega/EcomPacific/issues/111) y [#119](https://github.com/brayanrodallega/EcomPacific/issues/119) |
| Cristian · base de datos | En la Daily del 6 quedaron pendientes en revisión. El 7 se integró el PR #130 y la tarea #73 pasó a Done. | Ajustar la cuenta administrativa en Sprint 4. | El PR #131 quedó abierto; no se fusionó. | [PR #130](https://github.com/brayanrodallega/EcomPacific/pull/130), [#73](https://github.com/brayanrodallega/EcomPacific/issues/73) y [PR #131](https://github.com/brayanrodallega/EcomPacific/pull/131) |

## Daily del 6 de diciembre de 2026

- **Backend:** el equipo reportó terminado el alcance del Sprint 3 en esta área. Quedaron integrados los cambios de visibilidad, existencias y consulta de stock y precios para el carrito.
- **Frontend:** el equipo reportó terminado el alcance del Sprint 3. Se probaron en Railway la visibilidad de productos ([#102](https://github.com/brayanrodallega/EcomPacific/issues/102)), las existencias ([#104](https://github.com/brayanrodallega/EcomPacific/issues/104)), la adición al carrito ([#111](https://github.com/brayanrodallega/EcomPacific/issues/111)) y la edición y revisión del carrito ([#119](https://github.com/brayanrodallega/EcomPacific/issues/119)).
- **Base de datos:** Cristian quedó en revisar si logra terminar sus pendientes. En la daily no se confirmó su cierre.
- **Próximo paso:** revisar si se publicó algún cambio de base de datos antes de integrar `sprint-3` a `develop` y crear la rama `sprint-4`.

**Páginas relacionadas:** [[Sprint 3 — Planificación]] · [[Sprint Review y Retrospectiva — Sprint 3]] · [[Cronograma de liberación]]
