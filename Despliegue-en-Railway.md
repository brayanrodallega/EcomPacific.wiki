# Despliegue en Railway

El entorno de demostración de EcoPacific se publicó el 4 de diciembre de 2026 en el plan Free de Railway. Usa una base nueva con productos ficticios de ejemplo, no datos de clientes.

| Componente | URL o conexión | Rama fuente configurada |
| --- | --- | --- |
| Frontend React + Vite | [Abrir EcoPacific](https://ecopacific-frontend.up.railway.app/) | `main`, directorio `frontend/frontend-app/`. |
| Backend NestJS | [Catálogo de la API](https://ecompacific-production.up.railway.app/api/productos) | `main`, directorio `backend/`. |
| MySQL | Red privada de Railway, sin acceso público | Volumen persistente y esquema creado con migraciones de Sequelize. |

## Configuración aplicada

- Frontend: `npm run build`; el servidor estático entrega `dist` y conserva las rutas de React al recargar. `VITE_API_BASE_URL` apunta a la URL HTTPS de la API con el prefijo `/api`.
- Backend: `npm run build`; arranque con `npm run db:migrate && npm run start:prod`. `CORS_ORIGIN` permite el dominio público del frontend.
- MySQL: el backend y Sequelize CLI usan `DB_SSL_CA_BASE64` para validar el certificado con la CA del servicio. Las credenciales y las claves JWT se configuran como variables en Railway y no se publican. No se cargaron las cuentas predeterminadas del repositorio.

## Verificación

- Desde el navegador, el catálogo mostró los datos de MySQL y abrió la ficha del teclado de prueba. El producto inactivo no apareció en el catálogo público.
- En la API publicada se verificaron login, consulta de sesión y logout con una cuenta temporal. Se eliminó al terminar. Para mostrar el panel en otra sesión, se debe provisionar una cuenta propia de administrador.
- El plan Free puede dormir servicios por inactividad o detenerlos si agota el crédito disponible. Conviene abrir el entorno y comprobar el catálogo antes de la sustentación.

[Volver a Home](https://github.com/brayanrodallega/EcomPacific/wiki)

## Histórico · cambio del 7 de diciembre

Frontend y backend quedaron conectados a `develop`; el PR #132 quedó activo entonces en ambos servicios. Conservan sus dominios. MySQL, credenciales y variables no se modificaron. `sprint-4` es la rama de trabajo, no la fuente de la demo estable.

## Verificación de liberación del Sprint 4

1. Antes de promover la rama, verificar copia de respaldo o snapshot de MySQL y considerar las tres migraciones de pedidos del Sprint 4. No ejecutar los datos de database/qa en Railway.
2. Integrar en develop, promover por PR a main y confirmar que ambos servicios usan la revisión promovida. Si hay migraciones nuevas, confirmar que terminaron antes de validar el navegador.
3. Comprobar catálogo, búsqueda y filtros, acceso administrativo y flujo de pedido con datos ficticios controlados. La prueba de cancelación debe registrar el cambio y restituir inventario una sola vez. Si no existe un entorno o una cuenta de prueba autorizada para una comprobación, registrarla como pendiente sin usar datos de clientes.
4. Registrar el enlace al PR, revisión desplegada, fecha y resultados observados. El registro del 7 de diciembre y las evidencias locales de Sprint 4 no prueban que Sprint 4 ya esté activo en Railway.

### Resultado observado · 13 de diciembre de 2026 (Colombia)

- [#172](https://github.com/brayanrodallega/EcomPacific/pull/172) promovió Sprint 4 a develop (revisión 30943b619ded6851a11a3660e222cd2bb763d670). El frontend y el backend quedaron activos y Railway marcó ambos despliegues como exitosos.
- Los registros de arranque de las 8:51 p. m. (Colombia) confirmaron la ejecución de las tres migraciones nuevas: creación de pedidos, estados de pedidos y restricción del vínculo entre el detalle y el producto. NestJS inició correctamente.
- En el dominio usado en ese despliegue histórico cargaron tres productos activos de la API. Buscar TECLADO y filtrar Tecnología dejó un resultado. Se abrió el detalle público, se agregó y quitó un artículo del carrito local y se abrió el formulario de confirmación sin enviarlo.
- Entrar al área administrativa sin sesión redirigió al login. GET /api/pedidos sin token devolvió 401. No se creó ninguna cuenta, pedido ni cancelación en producción y no se modificaron datos de clientes. El recorrido positivo con registro, listado y cancelación se validó únicamente en el entorno local aislado con MySQL, NestJS y Chromium. Ver [[Pruebas integradas del catálogo y la administración]].

## Rama de producción: main

Flujo de liberación: integrar el trabajo en develop, promover a main mediante un PR y verificar el despliegue que Railway inicia desde main. En GitHub, main es la rama predeterminada.

[#173](https://github.com/brayanrodallega/EcomPacific/pull/173) promovió develop a main en la revisión 391320f2bac29471f8bd0f3aa38c87f539b2c259. El árbol de código es idéntico al que se liberó en develop con [#172](https://github.com/brayanrodallega/EcomPacific/pull/172).

La fuente de Railway se cambió de develop a main en frontend y backend. Ambos servicios quedaron activos y Railway marcó exitoso el redespliegue de #173. Los registros del backend a las 9:06 p. m. del 13 de diciembre (Colombia) confirmaron que el esquema ya estaba actualizado, no se ejecutaron migraciones nuevas y NestJS inició correctamente. Desde el frontend recién desplegado se verificaron el catálogo real, la búsqueda TECLADO combinada con Tecnología y la redirección al login administrativo. Estas pruebas no escribieron datos en producción. No se modificaron MySQL, dominios, variables ni secretos.

## Demo vigente

La dirección actual del frontend es [EcoPacific en Railway](https://ecopacific-frontend.up.railway.app/). En la comprobación del catálogo se observaron 93 productos públicos repartidos en 8 categorías. Este resultado describe la demo, no una sustentación ni una aceptación formal. El registro del PR #172 conserva el catálogo observado en ese despliegue anterior.
