# Despliegue en Railway

El entorno de demostración de EcoPacific se publicó el 4 de diciembre de 2026 en el plan Free de Railway. Usa una base nueva con productos ficticios de ejemplo, no datos de clientes.

| Componente | URL o conexión | Código desplegado |
| --- | --- | --- |
| Frontend React + Vite | [Abrir EcoPacific](https://virtuous-nature-production-e95e0b2c.up.railway.app/) | `develop`, directorio `frontend/frontend-app/`. |
| Backend NestJS | [Catálogo de la API](https://ecompacific-production.up.railway.app/api/productos) | `develop`, directorio `backend/`. |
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

## Cambio del 7 de diciembre

Frontend y backend quedaron conectados a `develop`; el PR #132 está activo en ambos servicios. Conservan sus dominios. MySQL, credenciales y variables no se modificaron. `sprint-4` es la rama de trabajo, no la fuente de la demo estable.
