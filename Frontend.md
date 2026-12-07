# EcomPacific — Frontend

Código actual: [`frontend/frontend-app`](https://github.com/brayanrodallega/EcomPacific/tree/develop/frontend/frontend-app). React 19, TypeScript, Vite y React Router. El navegador consume la API REST; no se conecta a MySQL.

## Funciones integradas

| Función | Pantalla | API |
| --- | --- | --- |
| Catálogo y detalle (HU-01 y HU-02) | `/`, `/productos/:id` | `GET /api/productos`, `GET /api/productos/:id` |
| Acceso administrativo (HU-03) | `/login`, `/admin` | Inicio/cierre de sesión y consulta de la sesión |
| Listado, creación y edición (HU-04 y HU-05) | `/admin/productos`, `/admin/productos/nuevo`, `/admin/productos/:id/editar` | Listado y categorías administrativos, `POST /api/productos`, detalle administrativo y `PATCH /api/productos/:id` |

| Visibilidad y existencias (HU-06 y HU-07) | Formulario de edición de producto | `PATCH /api/productos/:id`; envía solo los campos modificados. |
| Carrito (HU-08 y HU-09) | Catálogo, detalle y `/carrito` | Consulta precios, visibilidad y existencias vigentes en la API. |

El carrito guarda la selección en el navegador, permite ajustar cantidades y quitar productos, y avisa si cambia el precio o el stock. Agregar al carrito no reserva inventario ni registra un pedido. El flujo de pedidos y la búsqueda combinada con filtros son alcance del Sprint 4.

## Ejecutar localmente

Usar Node.js 22.12 o posterior y npm. Levantar primero la API según [[Backend]]. Si Vite y la API usan puertos distintos, configura en el backend `CORS_ORIGIN=http://localhost:5173` o el origen exacto que muestre Vite.

```bash
cd frontend/frontend-app
npm ci
VITE_API_BASE_URL=http://localhost:3000/api npm run dev
```

- `VITE_API_BASE_URL` incluye `/api`. El Vite de este repositorio no configura un proxy. Si omites la variable, el frontend usa `/api` en su mismo origen, que debe servir o redirigir las peticiones a la API.
- Para probar datos reales, deja `VITE_ECO_MODE` sin definir. El modo `mock` sirve para la demo del catálogo, no para validar la integración administrativa.
- `npm run build` genera el frontend; define la URL correcta antes de compilar para otro entorno. No guardes credenciales en variables `VITE_*`.

Pruebas y límites: [[Pruebas integradas del catálogo y la administración]] y [PR #105](https://github.com/brayanrodallega/EcomPacific/pull/105).
