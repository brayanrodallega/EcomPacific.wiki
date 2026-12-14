# EcomPacific — Frontend

Código desplegado: [`frontend/frontend-app` en `main`](https://github.com/brayanrodallega/EcomPacific/tree/main/frontend/frontend-app). Los cambios se integran primero en `develop`. React 19, TypeScript, Vite y React Router. El navegador consume la API REST; no se conecta a MySQL. [Abrir la demo](https://ecopacific-frontend.up.railway.app/).

## Funciones integradas

| Función | Pantalla | API |
| --- | --- | --- |
| Catálogo y detalle (HU-01 y HU-02) | `/`, `/productos/:id` | `GET /api/productos`, `GET /api/productos/:id` |
| Acceso administrativo (HU-03) | `/login`, `/admin` | Inicio/cierre de sesión y consulta de la sesión |
| Listado, creación y edición (HU-04 y HU-05) | `/admin/productos`, `/admin/productos/nuevo`, `/admin/productos/:id/editar` | Listado y categorías administrativos, `POST /api/productos`, detalle administrativo y `PATCH /api/productos/:id` |
| Visibilidad y existencias (HU-06 y HU-07) | Formulario de edición de producto | `PATCH /api/productos/:id`; envía los campos modificados y, al cambiar existencias, la cantidad observada. Ante un cambio concurrente, el panel pide revisar y reintentar. |
| Carrito (HU-08 y HU-09) | Catálogo, detalle y `/carrito` | Consulta precios, visibilidad y existencias vigentes en la API. |
| Confirmación contraentrega (HU-10) | /carrito | POST /api/pedidos; confirma recogida en tienda. |
| Lista y detalle de pedidos (HU-11) | /admin/pedidos y /admin/pedidos/:id | GET /api/pedidos y GET /api/pedidos/:id; requieren ADMIN. |
| Gestionar pedido (HU-12) | /admin/pedidos/:id | PATCH /api/pedidos/:id/estado; requiere ADMIN. |
| Búsqueda y categoría (HU-13) | / | GET /api/productos con criterios combinados. |

El carrito guarda la selección, permite modificarla y avisa si cambia el precio o el stock. Agregar al carrito no crea un pedido ni reserva inventario; se registra un pedido únicamente al confirmar en la pantalla de carrito.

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
