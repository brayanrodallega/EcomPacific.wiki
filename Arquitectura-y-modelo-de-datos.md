# Arquitectura y modelo de datos — EcomPacific

## Componentes del sistema

| Componente | Tecnología prevista | Responsabilidad |
|---|---|---|
| Frontend | React, TypeScript y Vite | Mostrar el catálogo, el carrito y el panel administrativo. Consume la API. |
| Backend | NestJS, TypeScript y Sequelize | Exponer la API, validar solicitudes, controlar el acceso administrativo y aplicar las reglas de catálogo, inventario y pedidos. |
| Base de datos | MySQL | Guardar productos, categorías, cuentas administrativas y pedidos. |

El navegador se comunica con el backend mediante la API. El backend consulta y actualiza MySQL; el frontend no se conecta directamente a la base de datos.

## Estructura del repositorio

| Carpeta | Contenido |
|---|---|
| `frontend/` | Aplicación web. |
| `backend/` | API y reglas de negocio. |
| `database/` | Diagrama entidad–relación, modelo relacional y script SQL inicial. |

## Diseño de la base de datos

**Responsable:** Cristian Arias.

| Entregable | Qué debe mostrar | Enlace |
|---|---|---|
| Diagrama entidad–relación | Entidades del producto, relaciones y cardinalidades. | https://github.com/brayanrodallega/EcomPacific/blob/sprint-1/database/ModeloER.jpeg |
| Modelo relacional | Tablas, columnas, claves primarias y foráneas, y restricciones. | https://github.com/brayanrodallega/EcomPacific/blob/sprint-1/database/modelorelacional.jpeg |
| Script SQL inicial | Creación del esquema en MySQL conforme al modelo relacional. | https://github.com/brayanrodallega/EcomPacific/blob/sprint-1/database/eccomercePacific.sql |
