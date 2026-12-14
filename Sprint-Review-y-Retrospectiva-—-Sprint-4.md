# Sprint Review y Retrospectiva — Sprint 4

**Corte documental:** 13 de diciembre de 2026, hora de Colombia. **Estado documental: cerrado.** La revisión y la retrospectiva quedaron documentadas a partir de evidencias verificables. No consigna reunión celebrada, asistencia, votos, aceptación ni acuerdos.

## Incremento integrado y evidencia

- **HU-10, pedido contraentrega ([#28](https://github.com/brayanrodallega/EcomPacific/issues/28)):** pedido de invitado, persistencia y descuento; la última unidad solo se vende una vez y el reintento no la vuelve a descontar ([#136](https://github.com/brayanrodallega/EcomPacific/issues/136)).
- **HU-11, consulta administrativa ([#29](https://github.com/brayanrodallega/EcomPacific/issues/29)):** listado ordenado, detalle histórico y acceso limitado al administrador ([#140](https://github.com/brayanrodallega/EcomPacific/issues/140)).
- **HU-12, estados y cancelación ([#30](https://github.com/brayanrodallega/EcomPacific/issues/30)):** transiciones permitidas, historial y restitución única ([#143](https://github.com/brayanrodallega/EcomPacific/issues/143)).
- **HU-13, catálogo ([#31](https://github.com/brayanrodallega/EcomPacific/issues/31)):** búsqueda combinada con categoría, estado sin resultados y restablecimiento ([#147](https://github.com/brayanrodallega/EcomPacific/issues/147)).
- **Base de datos:** [#168](https://github.com/brayanrodallega/EcomPacific/pull/168) integra 11 scripts QA y enlaza 10 tareas. Las pruebas se hicieron con API NestJS, navegador y MySQL desechable en el commit 9b90ce6; no acreditan el despliegue del Sprint 4 en Railway.

- **Cierre de HU-03 y HU-07:** [#171](https://github.com/brayanrodallega/EcomPacific/pull/171) aporta el procedimiento manual de alta inicial y el control de concurrencia del ajuste; 118 pruebas backend y 12 rondas de concurrencia documentadas en [#170](https://github.com/brayanrodallega/EcomPacific/issues/170), [#169](https://github.com/brayanrodallega/EcomPacific/issues/169) y [[Pruebas integradas del catálogo y la administración]].

## Liberación y cierre técnico

El 13 de diciembre de 2026 (Colombia), [#172](https://github.com/brayanrodallega/EcomPacific/pull/172) promovió Sprint 4 a develop (revisión 30943b619ded6851a11a3660e222cd2bb763d670). Railway confirmó ambos servicios activos y la comprobación pública pasó. El Sprint 4 quedó cerrado técnica y documentalmente, con el Daily asíncrono y la retrospectiva reconstruida desde las evidencias. No se registran reuniones celebradas ni aceptación formal del Product Owner. Las 11 historias y 4 épicas quedaron cerradas; el tablero no tenía tarjetas en Ready, In progress ni In Review al verificar. La prueba en Railway fue pública y sin escrituras; el ciclo completo de pedidos se comprobó en el entorno local aislado. Ver [[Despliegue en Railway]].

## Sprint Review — registro documental

El incremento preparado para mostrar comprende: buscar y filtrar, confirmar un pedido contraentrega para recogida, consultarlo desde la administración y cancelarlo comprobando que el stock se devuelve una sola vez. Los flujos de registro y cancelación completos se verificaron únicamente en un ambiente aislado. En Railway se comprobó despliegue y navegación pública, sin enviar pedidos ni escribir datos.

**Presentación, participantes y aceptación del Product Owner:** no registrados. La verificación técnica y el cierre de las issues no sustituyen esa aceptación. No se han documentado ajustes al backlog derivados de la reunión.

## Retrospectiva — análisis documental

Abrir el [tablero de Miro](https://miro.com/app/board/uXjVEFk8ubw=/?moveToWidget=3458764693335302599). Las tarjetas se conservan como insumos y propuestas de mejora, no como intervenciones, votos u opiniones atribuidas al equipo.

### Qué salió bien

- Las historias de pedidos y catálogo quedaron integradas con trazabilidad por PR, issue y evidencia; se comprobó el recorrido de compra y administración con una base desechable.
- Las carreras por la última unidad, los reintentos y la cancelación se probaron de forma explícita. El ajuste administrativo obsoleto ya no borra el descuento de un pedido.
- Se separaron las migraciones de aplicación y los datos QA; el ensayo aislado de actualización conservó los datos de prueba. Después, ambos servicios arrancaron en Railway.

### Qué se puede mejorar

- Integrar antes las ramas que cambian contratos compartidos, para detectar conflictos y divergencias entre API, frontend y datos antes del cierre.
- Mantener un conjunto pequeño de pruebas ejecutables para concurrencia y fallos; no confiar solo en la demostración del camino feliz.
- Adjuntar evidencia por historia al cerrar y registrar por separado qué se probó localmente y qué se verificó en el despliegue.

### Acciones propuestas de mejora

| Propuesta | Responsables sugeridos | Criterio de éxito |
| --- | --- | --- |
| Integrar temprano los cambios de API y frontend con una revisión del contrato y una corrida de navegador. | Jhon (backend) y Mario (frontend). | Antes del cierre del próximo cambio de pedidos, un PR de integración o de verificación enlaza el contrato y una prueba de navegador contra una API aislada. |
| Mantener un checklist reproducible de migraciones y concurrencia con datos ficticios. | Cristian (base de datos) y Jhon (backend). | El PR de liberación enlaza un ensayo de migración y los resultados de última unidad, reintento, cancelación repetida y ajuste obsoleto. |
| Exigir una evidencia por historia y registrar por separado el resultado de la revisión. | Brayan (coordinación), con el equipo. | Cada historia marcada Done enlaza su PR y al menos una evidencia que identifica entorno y resultado; cualquier aceptación del Product Owner se anota solo si queda confirmada. |

Las mejoras son propuestas, no acuerdos ni compromisos confirmados. No condicionan el cierre técnico ni documental.

**Páginas relacionadas:** [[Sprint 4 — Planificación]] · [[Daily Scrum — Sprint 4]] · [[Cronograma de liberación]] · [[Pruebas integradas del catálogo y la administración]]
