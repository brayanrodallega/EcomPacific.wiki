# Daily Scrum — Sprint 2

**Período:** 30 de noviembre al 3 de diciembre de 2026. **Registro de reuniones:** sin participantes, acuerdos o grabaciones registrados en esta página.

## Avances fechados del Sprint 2

Seguimiento reconstruido a partir de GitHub. El sprint está cerrado; esta tabla resume avances y no acredita una reunión.

| Fecha del avance | Trabajo previo verificado | Siguiente paso | Bloqueos o pendientes |
| --- | --- | --- | --- |
| **1 dic.** | Se integró el backend de autenticación ([PR #93](https://github.com/brayanrodallega/EcomPacific/pull/93)) en `sprint-1`. El backend de creación ([PR #94](https://github.com/brayanrodallega/EcomPacific/pull/94)) se fusionó a la rama de autenticación, no a `sprint-2`. | Conectar el acceso administrativo y llevar la API de creación a la rama de integración. | Las rutas de creación, categorías y listado administrativo aún debían quedar disponibles en `sprint-2`. |
| **3 dic. · corte previsto** | Se mantuvo el corte del plan. Las tres integraciones de frontend todavía no habían entrado en `sprint-2`. | Terminar la integración y verificar con el backend. | Pendientes de datos de detalle, cuenta de prueba y verificación del esquema ([#73](https://github.com/brayanrodallega/EcomPacific/issues/73), [#81](https://github.com/brayanrodallega/EcomPacific/issues/81), [#85](https://github.com/brayanrodallega/EcomPacific/issues/85)). |
| **4 dic. · posterior al corte** | Se fusionaron detalle, acceso y creación ([PR #98](https://github.com/brayanrodallega/EcomPacific/pull/98), [PR #99](https://github.com/brayanrodallega/EcomPacific/pull/99), [PR #100](https://github.com/brayanrodallega/EcomPacific/pull/100)); se registraron las [[Pruebas integradas del catálogo y la administración]]. | Dar seguimiento a los pendientes en Sprint 3. | Se trasladaron [#73](https://github.com/brayanrodallega/EcomPacific/issues/73), [#81](https://github.com/brayanrodallega/EcomPacific/issues/81), [#85](https://github.com/brayanrodallega/EcomPacific/issues/85). El sprint se cerró sin acta de Daily registrada. |

## Registro por integrante

Seguimiento retrospectivo basado en el historial del proyecto. Los avances y pendientes resumen la evidencia disponible; no son transcripciones ni confirman asistencia.

| Integrante o área | Avance | Próximo paso | Impedimento o pendiente | Evidencia |
| --- | --- | --- | --- | --- |
| Brayan · coordinación y pruebas | Se mantuvo el corte del 3 de diciembre. La evidencia integrada quedó registrada el 4, después del corte. | Dar seguimiento a lo trasladado al Sprint 3. | Al corte todavía faltaban las integraciones de frontend. | [[Cronograma de liberación]] y [[Pruebas integradas del catálogo y la administración]] |
| Backend | Se integró autenticación. La creación se fusionó a la rama de autenticación, no directamente a `sprint-2`. | Confirmar las rutas de creación y consulta administrativa en la rama de integración. | La rama de destino del PR de creación no era `sprint-2`. | [PR #93](https://github.com/brayanrodallega/EcomPacific/pull/93) y [#94](https://github.com/brayanrodallega/EcomPacific/pull/94) |
| Mario · frontend | Detalle, acceso y creación se fusionaron el 4 de diciembre, después del corte. | Verificar pantallas con el backend y continuar la edición. | Los tres PR entraron después del cierre planificado. | [PR #98](https://github.com/brayanrodallega/EcomPacific/pull/98), [#99](https://github.com/brayanrodallega/EcomPacific/pull/99) y [#100](https://github.com/brayanrodallega/EcomPacific/pull/100) |
| Cristian · base de datos | Al corte seguían abiertas las tareas de datos de detalle, cuenta administrativa y verificación de creación. | Darles seguimiento en el Sprint 3. | No consta validación de cierre para esas tres tareas al corte. | [#73](https://github.com/brayanrodallega/EcomPacific/issues/73), [#81](https://github.com/brayanrodallega/EcomPacific/issues/81) y [#85](https://github.com/brayanrodallega/EcomPacific/issues/85) |

**Páginas relacionadas:** [[Sprint 2 — Planificación]] · [[Sprint Review y Retrospectiva — Sprint 2]] · [[Cronograma de liberación]]
