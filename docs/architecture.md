# Arquitectura de SiGeRU

> Resumen de la arquitectura de [`BCC-Code-Corp/sigeru-project`](https://github.com/BCC-Code-Corp/sigeru-project) (versión 3.0) y de su despliegue en [`BCC-Code-Corp/sigeru-project-Despliegue-Docker-`](https://github.com/BCC-Code-Corp/sigeru-project-Despliegue-Docker-).

## Vista general

SiGeRU es una aplicación web clásica de tres capas, sin frameworks:

| Capa | Tecnología | Dónde vive |
|---|---|---|
| Vista | HTML5, CSS3, JavaScript (módulos ES), Leaflet + OpenStreetMap, Nominatim | `Frontend/` |
| Controlador | PHP 8: endpoints REST + controladores | `Backend/api/`, `Backend/controllers/` |
| Modelo | PHP 8 + PDO con consultas preparadas | `Backend/models/` |
| Datos | MariaDB / MySQL | `Backend/database/sigeru_db.sql` + migraciones |

![Modelo Vista Controlador](../media/diagramas/mvc.jpg)

## Las tres APIs

El backend se divide en tres grupos de endpoints, cada uno pensado para una interfaz distinta, todos sobre la misma base de datos. El **backoffice** de administración consume las tres.

```mermaid
flowchart TB
    IR["Interfaz de recolectores<br/>(panel de cuadrilla)"] -->|JSON| AR["API Recolección"]
    IV["Interfaz de vertederos<br/>(panel del operario)"] -->|JSON| AG["API Gestión"]
    IU["Interfaz de usuarios<br/>(login, registro, perfil)"] -->|JSON| AU["API Usuarios"]
    BO["Backoffice de administración"] --> AR & AG & AU
    AR & AG & AU --> DB[("MariaDB / MySQL")]
```

- **API Usuarios**: autenticación (login, registro, logout, sesión), CRUD de usuarios de todos los roles, notificaciones y penalizados.
- **API Gestión**: puntos físicos de residuos (contenedores, centros de acopio y vertederos, capacidad, maquinaria, tipos de residuo), recepciones, relaciones operativas y reportes.
- **API Recolección**: operativa diaria (camiones, cuadrillas, rutas, calendario de asignaciones, recolecciones, mantenimientos, reparaciones, incidencias y reclamos).

El detalle de cada endpoint está en [`api.md`](api.md).

## Recorrido de una petición

```mermaid
sequenceDiagram
    participant N as Navegador (panel.html)
    participant E as api/recoleccion/incidencias.php
    participant S as core/Sesion.php
    participant C as IncidenciaController
    participant M as models/Incidencia
    participant D as MariaDB
    N->>E: POST JSON + X-CSRF-Token
    E->>S: proteger(): sesión, CSRF, JSON
    S-->>E: usuario autenticado y rol
    E->>C: crear(datos)
    C->>C: Validacion + reglas de negocio<br/>(penalización, máx. 2 abiertas)
    C->>M: insertar(...)
    M->>D: INSERT con PDO (prepared)
    D-->>M: id
    M-->>C: incidencia
    C-->>E: resultado + _code 201
    E-->>N: Respuesta::enviarResultado → HTTP 201 JSON
```

Cada endpoint hace solo cuatro cosas: protege la ruta y decodifica el JSON (`Sesion::proteger`), instancia el controlador, llama al método y devuelve el resultado con `Respuesta::enviarResultado`, que traduce el `_code` del controlador al código HTTP real. **Toda la lógica de negocio vive en los controladores y todo el SQL en los modelos.**

## Piezas del núcleo (`Backend/core/`)

| Archivo | Responsabilidad |
|---|---|
| `Respuesta.php` | Estandariza las respuestas JSON y los códigos HTTP. |
| `Sesion.php` | Autenticación, CSRF, transacciones, control de roles (`Sesion::exigir`). |
| `Validacion.php` | Validaciones compartidas de los datos de entrada. |
| `AsignacionRuta.php` | Asigna automáticamente cada incidencia según la ruta de su contenedor. |

### Un controlador genérico para ocho recursos

Cuadrillas, rutas, asignaciones, recolecciones, mantenimientos, reparaciones, reclamos, recepciones, maquinaria, residuos y relaciones comparten un único `OperacionController` y un único modelo `Operacion`, parametrizados por una **tabla de campos permitidos por recurso**. Así se evita repetir el mismo esqueleto CRUD en muchos archivos sin perder la validación específica de cada uno, y el nombre de tabla dinámico siempre se valida contra una lista blanca fija.

## Frontend

| Archivo | Para qué |
|---|---|
| `principal.html`, `impacto-social.html`, `sobre-nosotros.html` | Landing y páginas públicas |
| `login.html`, `registro.html` | Acceso y alta de vecinos |
| `panel.html` | Panel operativo para vecino, chofer, recolector y operario |
| `backoffice.html` | Backoffice de administración |
| `operaciones.js` | CRUD genérico contra las APIs e informe de incidencias |
| `validacion.js` | Validaciones de formularios (cédula uruguaya, contraseñas, fechas…) |
| `estado-cuadrilla.js` | Control del estado de la cuadrilla |
| `agente-socializador.js` | Agente Socializador: mensajes breves sobre impacto social y ambiental, con versión flotante que recuerda si se cerró |
| `confirmaciones.js`, `menu-panel.js`, `config.js` | Diálogos, menú y configuración |

### Mapas

El vecino confirma la ubicación con un **pin en un mapa Leaflet**: el pin se coloca solo buscando la dirección escrita (geocodificación con **Nominatim**, gratuita y sin API key) y se puede arrastrar. La latitud y longitud viajan con el reporte. Los contenedores de demostración tienen coordenadas reales de la **Intendencia de Montevideo**; los que no tienen coordenadas se geolocalizan por dirección al mostrarlos.

## Diagramas del proyecto

| Casos de uso | Diagrama de clases |
|---|---|
| ![Casos de uso](../media/diagramas/casos-de-uso.jpg) | ![Diagrama de clases](../media/diagramas/diagrama-clases.jpg) |

| APIs REST | Tecnologías |
|---|---|
| ![Uso de APIs REST](../media/diagramas/apis-rest.jpg) | ![Tecnologías utilizadas](../media/diagramas/tecnologias.jpg) |

## Proceso

- **Design Thinking**: relevamiento con referentes de la Intendencia, definición del problema (registros dispersos y falta de seguimiento), ideación, prototipos en Figma Make, pruebas de la ubicación en el mapa y de la distribución por perfil, implementación.
- **Scrum** en tres sprints (marzo a noviembre de 2026), planificación con PERT/CPM y matriz de riesgos (el riesgo más alto identificado: exposición de datos personales en la API de Usuarios).

| Design Thinking | Product Vision Board |
|---|---|
| ![Design Thinking](../media/diagramas/design-thinking.jpg) | ![Product Vision Board](../media/diagramas/product-vision-board.jpg) |
