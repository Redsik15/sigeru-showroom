# API REST de SiGeRU

> Resumen de los endpoints de [`BCC-Code-Corp/sigeru-project`](https://github.com/BCC-Code-Corp/sigeru-project) (versión 3.0). Todos reciben y devuelven **JSON**.

## Convenciones

- **Rutas**: `Backend/api/<grupo>/<recurso>.php`. En el despliegue Docker, el gateway Nginx las reenvía a cada servicio: `/Backend/api/usuarios/login.php` llega como `/login.php` al contenedor `api-usuarios`.
- **Autenticación**: sesión PHP iniciada por `login.php`. `sesion.php` devuelve el perfil y el **token CSRF**.
- **CSRF**: toda operación que modifica datos (`POST`, `PUT`, `DELETE`) debe enviar el header `X-CSRF-Token`.
- **Cuerpo**: `Content-Type: application/json` (si no, `415`).
- **Autorización**: cada endpoint valida el rol (`Sesion::exigir`) y filtra por alcance: un operario solo ve su centro, una cuadrilla sus rutas y un vecino sus propias incidencias y reclamos.
- **Bajas lógicas**: los recursos con historial no se borran (`activo = 0` + motivo); las incidencias nunca se eliminan, cambian de estado.

### Códigos HTTP

| Código | Cuándo |
|---|---|
| `200 OK` | Lectura o actualización/baja exitosa |
| `201 Created` | Alta exitosa |
| `400 Bad Request` | Faltan datos o no pasan la validación |
| `401 Unauthorized` | Sin sesión, credenciales incorrectas o sesión vencida |
| `403 Forbidden` | Sin permiso para esa operación (o vecino penalizado) |
| `404 Not Found` | El recurso no existe |
| `405 Method Not Allowed` | Verbo no soportado por el endpoint |
| `409 Conflict` | Duplicado (email, cédula, matrícula) o conflicto de estado |
| `415 Unsupported Media Type` | El cuerpo no es `application/json` |
| `429 Too Many Requests` | Demasiados intentos de login (5 fallos → 15 min de bloqueo) |
| `500 Internal Server Error` | Error inesperado (sin detalles internos con `SIGERU_DEBUG = false`) |

## API Usuarios — `Backend/api/usuarios/`

| Endpoint | Métodos | Descripción |
|---|---|---|
| `login.php` | POST | Inicia sesión |
| `logout.php` | POST | Cierra sesión |
| `sesion.php` | GET | Perfil de la sesión activa + token CSRF |
| `registro.php` | POST | Alta pública; siempre rol `vecino`, queda pendiente de aprobación |
| `usuarios.php` | GET · POST · PUT · DELETE | CRUD de usuarios de todos los roles (`?id=` o `?email=`) |
| `penalizados.php` | GET · PUT | Solo administrador. Lista penalizaciones vigentes; `PUT ?id=` con `{ horas }` (0 = despenalizar) |
| `notificaciones.php` | GET · POST · PUT | Lista por `?usuario_id=` o `?anuncios=1`; publica anuncios; `PUT ?id=` marca como leída |

## API Gestión — `Backend/api/gestion/`

| Endpoint | Métodos | Descripción |
|---|---|---|
| `contenedores.php` | GET · POST · PUT · DELETE | CRUD de contenedores; al crear, `latitud` y `longitud` (elegidas en el mapa) son obligatorias |
| `centros_acopio.php` | GET · POST · PUT · DELETE | CRUD de centros de acopio y vertederos (con coordenadas) |
| `maquinaria.php` | GET · POST · PUT · DELETE | Maquinaria por instalación |
| `capacidad.php` | PUT | El operario actualiza la capacidad ocupada y el estado de su centro |
| `residuos.php` | GET · POST · PUT | Tipos de residuo |
| `recepciones.php` | GET · POST | Recepciones de residuos en un centro |
| `relaciones.php` | POST | Vínculos: integrante↔cuadrilla (`miembro` / `quitar_miembro`), chofer↔camión, operario↔centro, contenedor↔ruta, residuo↔centro |
| `reportes.php` | GET | Solo administrador. Estadísticas por período `?desde=&hasta=`, incluido el top de `contenedores_desbordados` |

## API Recolección — `Backend/api/recoleccion/`

| Endpoint | Métodos | Descripción |
|---|---|---|
| `camiones.php` | GET · POST · PUT · DELETE | Flota (`?matricula=`); `PUT ?accion=asignar_cuadrilla\|desasignar_cuadrilla` |
| `cuadrillas.php` | GET · POST · PUT | Cuadrillas (no se eliminan); `PUT ?id=&accion=estado` con `{ estado }`: `trabajando`, `inactivo` o `yendo_a_descarga` |
| `rutas.php` | GET · POST · PUT · DELETE | Rutas (baja lógica) |
| `asignaciones.php` | GET · POST | Calendario: cuadrilla + camión + ruta + fecha |
| `recolecciones.php` | GET · POST | Recolecciones registradas en el terreno |
| `mantenimientos.php` | GET · POST | Mantenimientos preventivos y correctivos de camiones |
| `reparaciones.php` | GET · POST | Reparaciones asociadas a incidencias de contenedores |
| `reclamos.php` | GET · POST | Reclamos de un vecino sobre una incidencia propia abierta |
| `incidencias.php` | GET · POST · PUT | Lista o filtra (`?usuario_id=`); crea; `PUT ?id=&accion=asignar\|resolver\|reportar`; `GET ?reportadas=1` (solo administrador) |

### Ciclo de vida de una incidencia

```mermaid
stateDiagram-v2
    [*] --> abierta: el vecino reporta<br/>(máx. 2 abiertas, sin penalización)
    state "en curso" as en_curso
    abierta --> en_curso: el administrador asigna<br/>cuadrilla + camión
    en_curso --> cerrada: la cuadrilla la resuelve
    en_curso --> reportada: la cuadrilla la marca falsa<br/>(motivo_reporte)
    reportada --> [*]: el vecino recibe una penalización<br/>24 h → 72 h → permanente
    cerrada --> [*]
```

Cada cambio de estado queda en `historial_incidencias`, genera notificaciones (alerta a los administradores al crearla; aviso al vecino al asignarla o resolverla) y se registra en `auditoria`.

## Ejemplo

```http
POST /Backend/api/recoleccion/incidencias.php
Content-Type: application/json
X-CSRF-Token: <token de sesion.php>

{ "contenedor_id": 196, "ubicacion": "Nicolás Piaggio 1335, Buceo, Montevideo",
  "estado_contenedor": "desborde", "tipo_basura": "Normal / Orgánica",
  "descripcion": "Contenedor desbordado", "latitud": -34.89, "longitud": -56.14 }
```

| Respuesta | Caso |
|---|---|
| `201` | Reporte creado |
| `400` | Falta un dato obligatorio |
| `401` | Requiere iniciar sesión |
| `403` | Vecino penalizado |
| `409` | Ya tiene dos reportes abiertos |

> `estado_contenedor` acepta `roto` o `desborde`; latitud y longitud van juntas o no van. Los valores del ejemplo son ilustrativos; la colección Postman del repositorio original (`Backend/tests/SiGeRU.postman_collection.json`) tiene los requests exactos.

## Pruebas

- **Postman**: un request por recurso y casos para cada código HTTP, con tests automáticos (Collection Runner).
- **Integración**: `php Backend/tests/integracion.php <url> --base-de-prueba` recorre altas, login, CRUD, bajas y logout verificando cada código HTTP.

![Pruebas de APIs con Postman](../media/diagramas/pruebas-postman.jpg)
