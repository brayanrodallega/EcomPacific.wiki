# Arquitectura y modelo de datos — EcomPacific

## Componentes del sistema

| Componente | Tecnología | Responsabilidad |
|---|---|---|
| Frontend | React, TypeScript y Vite | Catálogo, detalle, acceso, administración de productos y pedidos. El carrito conserva la selección en el navegador y permite confirmarla como pedido de recogida mediante la API. |
| Backend | NestJS, TypeScript y Sequelize | API de catálogo, autenticación, productos, inventario y pedidos. Confirma pedidos dentro de una transacción y aplica permisos y transiciones de estado. |
| Base de datos | MySQL | Persiste categorías, productos, inventario, usuarios, pedidos, líneas, estados, transiciones e historial. |

El navegador se comunica con el backend mediante la API. El backend consulta y actualiza MySQL; el frontend no se conecta directamente a la base de datos.

## Estructura del repositorio

| Carpeta | Contenido |
|---|---|
| `frontend/frontend-app/` | Aplicación React y configuración de Vite. |
| `backend/` | API y reglas de negocio. |
| `database/` | Diagramas y SQL de diseño inicial. Los scripts de database/qa son datos de ensayo, no migraciones. |
| `backend/src/migrations/` | Migraciones Sequelize para el esquema que usa la aplicación. |

## Esquema vigente de la aplicación

Las [migraciones de Sequelize](https://github.com/brayanrodallega/EcomPacific/tree/sprint-4/backend/src/migrations) son la fuente del esquema de Sprint 4. A las tablas de catálogo, inventario y autenticación se suman pedido, detalle_pedido, historial_estado_pedido, estado_pedido y transicion_estado_pedido. El carrito sigue en el navegador y no reserva inventario; la confirmación del pedido registra líneas con copias de nombre y precio y descuenta inventario dentro de la misma transacción. Las tablas del SQL inicial se conservan como diseño histórico.

## Diseño de la base de datos

**Responsable:** Cristian Arias. Los siguientes archivos conservan el diseño inicial del Sprint 1. No ejecutes ese SQL en lugar de `npm run db:migrate` para preparar la base de la aplicación actual.

| Entregable | Qué debe mostrar | Enlace |
|---|---|---|
| Diagrama entidad–relación | Entidades del producto, relaciones y cardinalidades. | https://github.com/brayanrodallega/EcomPacific/blob/sprint-1/database/ModeloER.jpeg |
| Modelo relacional | Tablas, columnas, claves primarias y foráneas, y restricciones. | https://github.com/brayanrodallega/EcomPacific/blob/sprint-1/database/modelorelacional.jpeg |
| Script SQL inicial | Creación del esquema en MySQL conforme al modelo relacional. | https://github.com/brayanrodallega/EcomPacific/blob/sprint-1/database/eccomercePacific.sql |