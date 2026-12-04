# Sprint 1 — Planificación

**Proyecto:** EcomPacific  
**Período vigente registrado:** 18–29 de noviembre de 2026. El arranque se reprogramó para el 18–22 y el cierre efectivo fue el 29.

**Estado:** sprint cerrado. El alcance que sigue corresponde a la propuesta inicial; esta página no confirma la selección final ni la ejecución de la Sprint Planning. Consulta el [[Cronograma de liberación]] para la secuencia vigente.

## Objetivo del sprint

Permitir que los visitantes consulten el catálogo y el detalle de un producto, y que el administrador pueda iniciar y cerrar sesión para acceder al panel.

## Historias candidatas

| Historia | Prioridad | Resultado esperado | Estimación |
|---|---|---|---|
| [HU-01 — Consultar catálogo de productos](https://github.com/brayanrodallega/EcomPacific/issues/18) | P1 | El visitante puede consultar productos activos, con sus precios y disponibilidad. | 2 |
| [HU-02 — Consultar detalle de producto](https://github.com/brayanrodallega/EcomPacific/issues/20) | P1 | El visitante puede abrir un producto desde el catálogo y consultar su descripción, categoría, precio y disponibilidad. | 3 |
| [HU-03 — Iniciar y cerrar sesión de administrador](https://github.com/brayanrodallega/EcomPacific/issues/21) | P1 | El administrador puede entrar y salir del panel. Una persona sin sesión no puede acceder a él. | 5 |

La selección definitiva se registrará en GitHub Projects mediante la iteración **Sprint 1**, después de que los Developers revisen las estimaciones y su disponibilidad.

## Plan de trabajo por integrante

| Integrante | Responsabilidad | Trabajo previsto |
|---|---|---|
| Mario Bustamante | Frontend | Preparar e integrar las pantallas de catálogo, detalle y acceso administrativo de las historias seleccionadas. |
| Jhon Suárez | Backend | Implementar los servicios de consulta de productos y autenticación según el alcance acordado. |
| Cristian Arias | Base de datos | Entregar el diagrama entidad–relación, el modelo relacional y el script SQL inicial. Verificar que el esquema respalde las historias seleccionadas. |
| Brayan Rodallega | Scrum Master | Facilitar la planificación y el seguimiento, registrar acuerdos e impedimentos y enlazar las evidencias en la Wiki. |

## Demostración esperada

1. Abrir el catálogo y verificar que muestra los productos activos.
2. Seleccionar un producto y consultar su detalle.
3. Intentar abrir el panel sin sesión y verificar que se solicita iniciar sesión.
4. Iniciar sesión con una cuenta de prueba, entrar al panel, cerrar sesión y verificar que el acceso vuelve a quedar restringido.

## Criterio de cierre

Una historia se marcará como terminada cuando cumpla sus criterios de aceptación, esté integrada, haya sido revisada y tenga evidencia de las pruebas acordadas. Completar un diseño, un contrato de API o un modelo de datos cierra la tarea de planificación correspondiente.

## Acuerdos por registrar en la Sprint Planning

- Disponibilidad del equipo y estimación de las historias.
- Historias seleccionadas y tareas necesarias para completar cada una.
- Enlaces a las evidencias disponibles: mockups, contratos de API y diseño de base de datos.

**Páginas relacionadas:** [[Daily Scrum — Sprint 1]] · [[Sprint Review y Retrospectiva — Sprint 1]] · [[Cronograma de liberación]]
