# Pruebas integradas del catálogo y la administración

**Fecha de verificación:** 4 de diciembre de 2026 (hora de Colombia).  
**Versión comprobada:** rama `sprint-2`, [commit `e48038b`](https://github.com/brayanrodallega/EcomPacific/commit/e48038b49759e9d43e44bf37c0a3ada03df2f2c3).  
**Entorno:** frontend React, API NestJS y una base MariaDB local compatible con MySQL, con datos de prueba. No se usaron datos de producción ni se registró una ceremonia del equipo.

## HU-01 - Catálogo público

Tarea de evidencia: [#71](https://github.com/brayanrodallega/EcomPacific/issues/71) · Historia: [#18](https://github.com/brayanrodallega/EcomPacific/issues/18). Implementación relacionada: [PR #72](https://github.com/brayanrodallega/EcomPacific/pull/72), [PR #78](https://github.com/brayanrodallega/EcomPacific/pull/78) y [PR #98](https://github.com/brayanrodallega/EcomPacific/pull/98).

- **Catálogo vacío:** con la base de prueba sin productos, el catálogo mostró el estado vacío.
- **Visibilidad y stock:** con datos de prueba se mostraron exactamente dos tarjetas activas, una como «Disponible» y otra como «Agotado». El producto inactivo no apareció.
- **Fallo y reintento:** se interrumpió intencionalmente una consulta GET. La página mostró el error y «Reintentar» recuperó el catálogo desde la API real.

## HU-02 - Detalle de producto

Tarea de evidencia: [#76](https://github.com/brayanrodallega/EcomPacific/issues/76) · Historia: [#20](https://github.com/brayanrodallega/EcomPacific/issues/20). Implementación y evidencia previa: [PR #79](https://github.com/brayanrodallega/EcomPacific/pull/79) y [PR #98](https://github.com/brayanrodallega/EcomPacific/pull/98).

- **Desde el catálogo:** ambas tarjetas abrieron el ID correcto; el detalle mostró la descripción y el estado de stock correspondiente. «Volver» regresó al listado.
- **Acceso directo:** la URL de un producto activo abrió su ficha. Para el producto inactivo y para un ID inexistente, la API devolvió HTTP 404 y la interfaz mostró «Producto no encontrado».

## HU-03 - Acceso administrativo

Tarea de evidencia: [#84](https://github.com/brayanrodallega/EcomPacific/issues/84) · Historia: [#21](https://github.com/brayanrodallega/EcomPacific/issues/21). Implementación relacionada: [PR #99](https://github.com/brayanrodallega/EcomPacific/pull/99).

- **Acceso válido:** una cuenta administradora de prueba inició sesión y abrió el panel. El catálogo público siguió accesible sin sesión.
- **Intentos rechazados:** las credenciales incorrectas no abrieron el panel; una URL directa sin sesión redirigió al acceso y una cuenta cliente no obtuvo permisos administrativos. La API rechazó solicitudes sin autorización (401) o sin rol suficiente (403).
- **Cierre de sesión:** se ejecutó desde el panel y llegó a la API. Volver atrás no recuperó el acceso; el token de renovación usado por la sesión cerrada fue rechazado.

## HU-04 - Creación de productos

Tarea de evidencia: [#88](https://github.com/brayanrodallega/EcomPacific/issues/88) · Historia: [#22](https://github.com/brayanrodallega/EcomPacific/issues/22). Implementación relacionada: [PR #94](https://github.com/brayanrodallega/EcomPacific/pull/94) y [PR #100](https://github.com/brayanrodallega/EcomPacific/pull/100).

- **Registro y visibilidad:** se guardaron desde el panel un producto activo y otro inactivo. Se comprobó en SQL que el registro y sus existencias iniciales quedaron persistidos; solo el activo apareció en el catálogo público.
- **Validaciones:** se probaron precio, categoría, enlace de imagen y existencias inválidos, además del intento de creación sin autorización. Al fallar la respuesta del servidor, el formulario conservó los valores para poder corregirlos.
- **Confirmación con recarga:** el panel confirmó el registro y ambos productos siguieron en el listado administrativo después de recargar. El precio inválido devolvió HTTP 400, el intento sin sesión devolvió 401 y el intento con rol de cliente devolvió 403.

## Repetición de la prueba

1. Iniciar el frontend y la API de la versión indicada con una base local de pruebas; aplicar las migraciones y cargar datos controlados, sin credenciales ni datos de producción.
2. Preparar productos activos con y sin existencias y un producto inactivo. Comprobar el catálogo y los detalles usando el navegador y la respuesta de la API.
3. Usar una cuenta administradora de prueba y otra con rol de cliente para el acceso. Al probar creación, comprobar la persistencia en la base y la visibilidad en el catálogo tras recargar.

## Alcance de la evidencia

Los resultados documentan pruebas realizadas en el entorno de desarrollo. No acreditan una validación grupal, un despliegue ni el cierre automático de las historias. Si un escenario no se ejecutó, se indica expresamente.

## Evidencias en Railway al cierre del Sprint 3

El 7 de diciembre se documentaron estas validaciones sobre el despliegue de `develop`. Las capturas y los resultados están en los comentarios de GitHub, separados de la validación local del 4 de diciembre.

| Prueba | Evidencia |
|---|---|
| Visibilidad y comportamiento al consultar un producto inactivo | [#107](https://github.com/brayanrodallega/EcomPacific/issues/107#issuecomment-7495959779) |
| Edición de existencias y disponibilidad en el catálogo | [#109](https://github.com/brayanrodallega/EcomPacific/issues/109#issuecomment-7495975643) |
| Agregar productos, persistencia del carrito y límite de existencias | [#113](https://github.com/brayanrodallega/EcomPacific/issues/113#issuecomment-7495977297) |
| Ajustar el carrito y revisar avisos de cambios de precio y stock | [#117](https://github.com/brayanrodallega/EcomPacific/issues/117#issuecomment-7495978758) |

Estas pruebas no cubren registro de pedidos, descuento definitivo de inventario ni concurrencia; corresponden al alcance del Sprint 4.

## Evidencia integrada del Sprint 4

La validación de la revisión 9b90ce6 se ejecutó en navegador, contra la API NestJS y MySQL 8.4.7 desechable, con datos ficticios. No se usó Railway ni el modo mock.

| Caso | Resultado observado | Evidencia |
| --- | --- | --- |
| Solicitud por la última unidad y reintento | Dos compras distintas obtuvieron 201/409 con un solo pedido; repetir el mismo código devuelve el mismo pedido y descuenta una sola vez. Sin pedido ni descuento parcial cuando falla una línea. | [#133](https://github.com/brayanrodallega/EcomPacific/issues/133), [#136](https://github.com/brayanrodallega/EcomPacific/issues/136) |
| Lista y detalle administrativo | Listado vacío inicial, orden desc., detalle histórico y acceso solo ADMIN; sin token 401 y con cliente 403. | [#139](https://github.com/brayanrodallega/EcomPacific/issues/139), [#140](https://github.com/brayanrodallega/EcomPacific/issues/140) |
| Transiciones y restitución única | Cancelación confirmada, historial tras recargar, restitución 0→1 y reintento 409. Flujo pendiente → confirmado → entregado e intentos inválidos comprobados. | [#141](https://github.com/brayanrodallega/EcomPacific/issues/141), [#143](https://github.com/brayanrodallega/EcomPacific/issues/143), [#144](https://github.com/brayanrodallega/EcomPacific/issues/144) |
| Búsqueda y filtros | Búsqueda por mayúsculas, filtro combinado, ausencia de resultados, limpieza y exclusión de inactivos. | [#147](https://github.com/brayanrodallega/EcomPacific/issues/147) |
| Carrito y avisos | Agregar no reserva ni descuenta stock; cambios de precio, stock y visibilidad avisados antes de confirmar. | [#112](https://github.com/brayanrodallega/EcomPacific/issues/112), [#120](https://github.com/brayanrodallega/EcomPacific/issues/120) |

Los scripts de [#168](https://github.com/brayanrodallega/EcomPacific/pull/168) van en una base QA desechable; no son migraciones ni se ejecutan en Railway. Consultar [[Sprint Review y Retrospectiva — Sprint 4]] para estado de la revisión de producto.

## Cierre de acceso administrativo y ajuste de existencias

La revisión e8eefa6, integrada en Sprint 4 mediante [#171](https://github.com/brayanrodallega/EcomPacific/pull/171), comprobó el aprovisionamiento inicial ([#170](https://github.com/brayanrodallega/EcomPacific/issues/170)) y la concurrencia del ajuste de stock ([#169](https://github.com/brayanrodallega/EcomPacific/issues/169)). Backend: compilación y 118 pruebas; frontend: compilación y lint.

- **Administrador inicial:** el [procedimiento de aprovisionamiento inicial](https://github.com/brayanrodallega/EcomPacific/blob/sprint-4/docs/backend/HU-03-autenticacion-administrativa.md#aprovisionamiento-inicial-en-el-entorno-de-entrega) produjo una sola cuenta ADMIN con bcrypt en MySQL desechable. Se rechazaron una base no coincidente y un alta repetida; el login devolvió 200 y la ruta administrativa 401 sin sesión y 200 con sesión. No se creó una cuenta en Railway.
- **Ajuste y pedido concurrentes:** 12 rondas de pruebas con MySQL desechable, más comprobación del flujo en Chromium. Se verificó que ambas rutas de ajuste rechazan un valor desactualizado, que el pedido conserva su descuento y que el ajuste puede reintentarse tras revisar el valor vigente.

## Comprobación posterior al despliegue de Sprint 4

[#172](https://github.com/brayanrodallega/EcomPacific/pull/172) quedó activo en Railway con ambos servicios. Pasaron catálogo y detalle públicos, búsqueda y categoría, agregado y retiro del carrito local, acceso al formulario de confirmación sin enviarlo y protección del panel y del listado de pedidos sin sesión. No se registraron ni cancelaron pedidos en producción. El recorrido completo sigue acreditado por las pruebas aisladas descritas arriba. Ver [[Despliegue en Railway]].
