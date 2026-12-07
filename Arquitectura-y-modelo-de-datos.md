# Arquitectura y modelo de datos — EcomPacific

## Componentes del sistema

| Componente | Tecnología | Responsabilidad |
|---|---|---|
| Frontend | React, TypeScript y Vite | Catálogo, detalle, acceso y panel para crear y editar productos. Consume la API. El carrito guarda la selección en el navegador y consulta precios y existencias vigentes en la API; no registra pedidos. |
| Backend | NestJS, TypeScript y Sequelize | API de catálogo y autenticación, validación de solicitudes y operaciones administrativas de productos. Pedidos sigue como alcance previsto. |
| Base de datos | MySQL | Persistir categorías, productos, inventario y usuarios del incremento actual. |

El navegador se comunica con el backend mediante la API. El backend consulta y actualiza MySQL; el frontend no se conecta directamente a la base de datos.

## Estructura del repositorio

| Carpeta | Contenido |
|---|---|
| `frontend/frontend-app/` | Aplicación React y configuración de Vite. |
| `backend/` | API y reglas de negocio. |
| `database/` | Diagramas y SQL de diseño inicial. |
| `backend/src/migrations/` | Migraciones Sequelize para el esquema que usa la aplicación. |

## Esquema vigente de la aplicación

Las [migraciones de Sequelize](https://github.com/brayanrodallega/EcomPacific/tree/develop/backend/src/migrations) de la rama `develop` son la referencia para levantar el backend local. Crean `categorias`, `producto`, `inventario` y `usuarios`. El campo `producto.activo` controla si el producto se muestra en el catálogo. Las tablas de carrito y pedidos del SQL inicial pertenecen al diseño, no a esas migraciones.

## Diseño de la base de datos

**Responsable:** Cristian Arias. Los siguientes archivos conservan el diseño inicial del Sprint 1. No ejecutes ese SQL en lugar de `npm run db:migrate` para preparar la base de la aplicación actual.

| Entregable | Qué debe mostrar | Enlace |
|---|---|---|
| Diagrama entidad–relación | Entidades del producto, relaciones y cardinalidades. | https://github.com/brayanrodallega/EcomPacific/blob/sprint-1/database/ModeloER.jpeg |
| Modelo relacional | Tablas, columnas, claves primarias y foráneas, y restricciones. | https://github.com/brayanrodallega/EcomPacific/blob/sprint-1/database/modelorelacional.jpeg |
| Script SQL inicial | Creación del esquema en MySQL conforme al modelo relacional. | https://github.com/brayanrodallega/EcomPacific/blob/sprint-1/database/eccomercePacific.sql |
