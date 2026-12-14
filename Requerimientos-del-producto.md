# Requerimientos del producto — EcomPacific

**Estado del Sprint 4:** los pedidos contraentrega, la administración de pedidos y la búsqueda por categoría quedaron integrados; el incremento está publicado en Railway. Las evidencias distinguen la validación en entorno local de la comprobación pública de Railway. El Sprint 4 quedó cerrado técnica y documentalmente, con el Daily asíncrono y la retrospectiva reconstruida desde las evidencias. No se registran reuniones celebradas ni aceptación formal del Product Owner. La trazabilidad por historia está en el [[Cronograma de liberación]].

## Requerimientos funcionales

| ID | Requerimiento | Historias relacionadas |
|---|---|---|
| RF-01 | Mostrar los productos activos y permitir consultar su detalle, precio y disponibilidad. | HU-01, HU-02 |
| RF-02 | Permitir que el administrador inicie y cierre sesión. El panel y sus operaciones requieren autorización. | HU-03 |
| RF-03 | Permitir al administrador crear y editar productos, activar o desactivar su publicación y ajustar sus existencias. | HU-04 a HU-07 |
| RF-04 | Permitir al comprador agregar productos al carrito, modificar cantidades, retirar productos y revisar el total. | HU-08, HU-09 |
| RF-05 | Permitir registrar un pedido como invitado, mostrar su referencia e indicar que se paga al recoger en tienda. | HU-10 |
| RF-06 | Permitir al administrador consultar los pedidos y sus detalles, y actualizar su estado. | HU-11, HU-12 |
| RF-07 | Permitir buscar por nombre y filtrar por categoría en el catálogo público, por separado o en combinación. | HU-13 |

## Reglas de negocio

- Los precios se muestran en pesos colombianos (COP) y las existencias se expresan en unidades enteras no negativas.
- Los productos inactivos no aparecen en el catálogo. Los productos activos sin existencias se muestran como agotados y no se pueden agregar al carrito.
- Agregar un producto al carrito no reserva existencias. Al registrar el pedido, el sistema verifica el precio y el stock vigentes y descuenta las unidades si el registro es exitoso.
- Todo pedido comienza como **Pendiente**. Puede pasar a **Confirmado** y luego a **Entregado**. Se puede cancelar desde **Pendiente** o **Confirmado**; la cancelación devuelve las unidades al inventario una sola vez.
- Los cambios en el catálogo no alteran el nombre ni el precio guardados en pedidos anteriores.

## Requerimientos de calidad

- **Acceso:** las operaciones administrativas rechazan solicitudes sin autorización. Los datos de contacto de los compradores no se exponen en el catálogo público.
- **Integridad:** si falla el registro de un pedido, no se guarda parcialmente ni se descuentan unidades por separado.
- **Usabilidad:** el catálogo y el detalle pueden consultarse desde móvil y escritorio, con mensajes claros cuando no hay resultados o falla la consulta.