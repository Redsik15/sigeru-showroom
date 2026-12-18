<div align="center">

<img src="media/diagramas/landing.jpg" alt="Portada de SiGeRU" width="760">

# SiGeRU · Sistema de Gestión de Residuos Urbanos

**Vitrina del proyecto de grado 2026 del equipo BCC Code Corp (ESI - UTU, Montevideo).**
Una plataforma web para que los vecinos reporten contenedores desbordados o rotos desde un mapa, y para que la organización coordine cuadrillas, camiones, rutas y centros de acopio.

![PHP 8](https://img.shields.io/badge/PHP-8-777BB4?logo=php&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB%20%2F%20MySQL-PDO-003545?logo=mariadb&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES%20modules-F7DF1E?logo=javascript&logoColor=black)
![Leaflet](https://img.shields.io/badge/Leaflet-1.9-199900?logo=leaflet&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-gateway-009639?logo=nginx&logoColor=white)
![Rocky Linux](https://img.shields.io/badge/Rocky%20Linux-servidor-10B981?logo=rockylinux&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-tests-FF6C37?logo=postman&logoColor=white)

[Video](#-video) · [Problema y solución](#-el-problema) · [Funciones](#-funciones-por-perfil) · [Arquitectura](#️-arquitectura) · [Infraestructura](#-infraestructura-y-despliegue) · [Mi rol](#-mi-rol-giuliano-crotti) · [Equipo](#-equipo-y-créditos) · [English](#-english-summary)

</div>

> [!NOTE]
> Este repositorio es una **vitrina**: documenta el proyecto, su arquitectura y mi participación. **El código fuente pertenece al equipo** y está en la organización [BCC-Code-Corp](https://github.com/BCC-Code-Corp):
> - [`BCC-Code-Corp/sigeru-project`](https://github.com/BCC-Code-Corp/sigeru-project) — aplicación (Frontend + Backend PHP + base de datos).
> - [`BCC-Code-Corp/sigeru-project-Despliegue-Docker-`](https://github.com/BCC-Code-Corp/sigeru-project-Despliegue-Docker-) — la misma aplicación separada en servicios Docker, gateway Nginx y seguridad del host.

---

## 🎬 Video

<div align="center">

[![Ver el video de SiGeRU](media/sigeru-poster.jpg)](media/sigeru-720p.mp4)

*Versión A: presentación de SiGeRU con las grabaciones reales del equipo en la defensa final (MP4, 720p, 2:47). Hacé clic en la imagen para verlo.*

</div>

<details>
<summary>🤖 Versión B: el mismo video narrado con las voces del equipo clonadas por IA</summary>

<div align="center">

[![SiGeRU, versión con voces clonadas por IA](media/sigeru-B-poster.jpg)](media/sigeru-B-720p.mp4)

</div>

Experimento: un guion nuevo leído por cada integrante con su propia voz, clonada a partir de las grabaciones de la defensa con **XTTS-v2** (Coqui), y cada frase verificada con **Whisper**. El video lo indica en pantalla todo el tiempo. Son las mismas animaciones y la misma música que la versión A (MP4, 720p, 2:42).

</details>

<details>
<summary>🎞️ Demo oficial de la aplicación (grabación del equipo)</summary>

[![Demo oficial de SiGeRU](media/sigeru-demo-oficial-poster.jpg)](media/sigeru-demo-oficial-720p.mp4)

Recorrido de 2 minutos por el panel del vecino, el reporte desde el mapa, la administración, la asignación de cuadrillas y el panel del operario.

</details>

## ❓ El problema

En la gestión de residuos de una ciudad la información está **dispersa**: los reclamos de los vecinos llegan por distintos canales, no hay un seguimiento claro del estado de cada incidencia y coordinar rutas, camiones y cuadrillas depende de planillas y llamadas. El vecino no sabe si su reporte se atendió y la organización no tiene una foto del estado de sus contenedores.

## 💡 La solución

**SiGeRU** centraliza todo en una plataforma web con **paneles por perfil**:

- El **vecino** elige el contenedor en un **mapa**, reporta si está desbordado o roto y sigue el estado de su incidencia, con notificaciones.
- El **administrador** ve un tablero con indicadores y el **top de contenedores desbordados del mes**, asigna cuadrilla y camión a cada incidencia y gestiona toda la flota, las rutas y los centros.
- La **cuadrilla** (chofer y recolectores) ve sus incidencias asignadas, cambia su estado de trabajo y registra recolecciones.
- El **operario** de un centro de acopio o vertedero actualiza su capacidad y registra las recepciones de residuos.
- Un **Agente Socializador** acompaña al vecino con mensajes breves sobre el impacto social y ambiental de cuidar el espacio público.

Visión del producto: *centralizar la gestión de residuos urbanos de Montevideo, conectando a vecinos y equipos municipales para seguir incidencias, coordinar la recolección y promover el cuidado del espacio público.* Público objetivo: intendencias, municipios y empresas de recolección o logística.

## 📸 Capturas

| Inicio del vecino | Reportar un contenedor desde el mapa |
|---|---|
| ![Panel del vecino con indicadores y noticias ambientales](media/capturas/vecino-inicio.jpg) | ![Selección de contenedor en el mapa para reportar](media/capturas/reporte-contenedor.jpg) |

| Panel de administración | Asignación de cuadrillas y camiones |
|---|---|
| ![Dashboard del administrador con el top de contenedores desbordados](media/capturas/sigeru-admin-panel.jpg) | ![Gestión de incidencias con asignación de cuadrilla y camión](media/capturas/asignacion-cuadrillas.jpg) |

| Mis incidencias en el mapa | Panel del operario |
|---|---|
| ![Mapa de incidencias del vecino](media/capturas/mapa-incidencias.jpg) | ![Panel del operario de un centro de acopio](media/capturas/operario-panel.jpg) |

<details>
<summary>Más capturas</summary>

| Notificaciones | Reporte desde el mapa |
|---|---|
| ![Notificaciones de seguimiento](media/capturas/notificaciones.jpg) | ![Reporte desde el mapa](media/capturas/sigeru-reporte-mapa.jpg) |

| Panel del vecino | Gestión de incidencias |
|---|---|
| ![Panel del vecino](media/capturas/sigeru-vecino-panel.jpg) | ![Gestión de incidencias](media/capturas/sigeru-gestion-incidencias.jpg) |

Las capturas muestran **datos de prueba** (usuarios "Prueba" y contenedores de demostración).

</details>

## ✨ Funciones por perfil

| Perfil | Qué puede hacer |
|---|---|
| **Vecino** | Registrarse (la cuenta queda pendiente de aprobación), reportar incidencias eligiendo el contenedor en el mapa (máximo dos reportes abiertos), ver el estado y el historial, hacer reclamos sobre sus incidencias, recibir notificaciones. |
| **Administrador** | Backoffice completo: usuarios de todos los roles, camiones, contenedores, centros de acopio y vertederos, maquinaria, cuadrillas, rutas, tipos de residuo, calendario de asignaciones, informe de incidencias, reportes por período, anuncios y penalizaciones. |
| **Chofer / Recolector (cuadrilla)** | Ver el camión y las incidencias asignadas, cambiar el estado de la cuadrilla (*trabajando*, *inactivo*, *yendo a descarga*), resolver incidencias o marcarlas como reporte falso, registrar recolecciones. |
| **Operario** | Actualizar la capacidad ocupada y el estado de su centro, registrar recepciones de residuos. |

Reglas de negocio destacadas:

- **Asignación automática por ruta**: cada contenedor pertenece a una sola ruta, y las incidencias se asignan según la ruta de su contenedor.
- **Penalizaciones por reportes falsos**: nivel 1 = 24 h, nivel 2 = 72 h, nivel 3 o más = permanente; mientras dura, el vecino no puede crear incidencias.
- **Nada se borra**: usuarios, camiones, contenedores, centros y maquinaria tienen baja lógica con motivo; las incidencias no se eliminan, avanzan de estado y guardan historial.
- **Alertas**: cada incidencia nueva avisa a los administradores; el vecino recibe un aviso cuando se asigna o se resuelve.

## 🏗️ Arquitectura

```mermaid
flowchart TB
    subgraph Clientes
        V["🏠 Vecino"]
        C["🚛 Cuadrilla"]
        O["🏭 Operario"]
        A["🛡️ Administrador"]
    end
    subgraph Frontend["Frontend · HTML5, CSS, JavaScript (ES modules) + Leaflet"]
        L["Landing<br/>principal · impacto social · sobre nosotros"]
        P["Panel operativo<br/>panel.html"]
        B["Backoffice<br/>backoffice.html"]
    end
    subgraph Backend["Backend · PHP 8 · API REST · MVC"]
        U["API Usuarios<br/>login · registro · sesión · usuarios · notificaciones · penalizados"]
        G["API Gestión<br/>contenedores · centros · maquinaria · capacidad · residuos · recepciones · relaciones · reportes"]
        R["API Recolección<br/>camiones · cuadrillas · rutas · asignaciones · recolecciones · mantenimientos · reparaciones · reclamos · incidencias"]
    end
    DB[("MariaDB / MySQL<br/>34 tablas")]
    NOM["Nominatim / OpenStreetMap<br/>geocodificación"]
    V & C & O --> P
    A --> B
    V --> L
    P & B -->|"fetch + JSON<br/>X-CSRF-Token"| U & G & R
    P & B -.-> NOM
    U & G & R -->|PDO, consultas preparadas| DB
```

Cada petición sigue el mismo camino **MVC**: `Frontend (fetch)` → `endpoint en api/` → `Controller` (validación, permisos, reglas de negocio) → `Model` (SQL con PDO) → `MariaDB`, y la respuesta vuelve en JSON con el código HTTP correcto (200, 201, 400, 401, 403, 404, 405, 409, 415, 429, 500).

Más detalle en [`docs/architecture.md`](docs/architecture.md) · endpoints en [`docs/api.md`](docs/api.md) · modelo de datos en [`docs/database.md`](docs/database.md).

## 🔒 Seguridad

| Amenaza | Medida |
|---|---|
| Inyección SQL | PDO con *prepared statements* reales (`ATTR_EMULATE_PREPARES = false`) y lista blanca para recursos dinámicos |
| Contraseñas | `password_hash()` (bcrypt) |
| Fuerza bruta | Bloqueo de 15 minutos tras 5 intentos fallidos (`intentos_login`, HTTP 429) |
| CSRF | Header `X-CSRF-Token` obligatorio en POST / PUT / DELETE |
| Sesión | Cookies `HttpOnly` + `SameSite=Strict`, expiración a los 30 min de inactividad, invalidación al cambiar rol o contraseña |
| Autorización | Rol verificado en cada endpoint y listados filtrados por alcance |
| XSS | Escape de todo dato de la base antes de mostrarlo |
| Trazabilidad | Tabla `auditoria` con cada operación que modifica datos |
| Fuga de información | Modo `SIGERU_DEBUG = false`: errores genéricos, sin detalles internos |
| Infraestructura | Gateway como único punto expuesto, red de base de datos interna, backoffice restringido por IP, HTTPS, SSH por clave, Fail2ban, Suricata (IDS), copias cifradas con `age` |

## 🐳 Infraestructura y despliegue

```mermaid
flowchart LR
    I(("Internet")) -->|"80 → 443"| GW
    subgraph APP["Servidor de aplicaciones"]
        GW["Nginx gateway<br/>TLS 1.2/1.3 · HSTS"]
        GW --> LND["landing"]
        GW --> FE["frontend"]
        GW -->|"solo VPN / red admin"| BO["backoffice"]
        GW --> AU["api-usuarios"]
        GW --> AG["api-gestion"]
        GW --> AR["api-recoleccion"]
        SES[("volumen compartido<br/>de sesiones PHP")]
        AU & AG & AR --- SES
    end
    subgraph DBH["Servidor de base de datos"]
        MDB[("MariaDB 10.11<br/>3306 solo IP privada")]
    end
    subgraph BK["Servidor de respaldos"]
        BKP[("dumps cifrados<br/>age + rsync/SSH")]
    end
    AU & AG & AR -->|red privada| MDB
    MDB -->|"backup-database.sh"| BKP
```

- **Seis contenedores de aplicación** (landing y frontend estáticos sobre Nginx; backoffice y las tres APIs sobre `php:8.3-apache`) + **MariaDB 10.11**, orquestados con **Docker Compose**.
- **Nginx** como gateway único: enruta `/`, `/Frontend/`, `/backoffice/` y `/Backend/api/{usuarios,gestion,recoleccion}/` a cada servicio, con *health check* en `/health`.
- La base vive en una red Docker **interna**, sin puerto publicado; en el esquema de tres servidores se liga solo a la IP privada.
- Las tres APIs comparten un volumen de sesiones PHP para que el login de una sirva en las otras.
- Servidor con **Rocky Linux** (DNF, systemd, NetworkManager, SSH, Bash y cron) en un laboratorio de **tres máquinas virtuales**: aplicaciones, base de datos y respaldos.
- **Plan de respaldo**: incremental de lunes a sábado a las 20:00 y completo los domingos a las 19:00, conservando las cinco copias más recientes.

Paso a paso en [`docs/deploy.md`](docs/deploy.md).

## 🧪 Calidad y pruebas

- **Postman**: colección con un request por recurso y casos que cubren cada código HTTP (alta correcta, duplicado, datos inválidos, recurso inexistente, método no soportado, baja), cada uno con su test.
- **Integración en PHP**: `Backend/tests/integracion.php` recorre un flujo real (alta por rol, login, CRUD, bajas, logout) y verifica el código HTTP de cada paso.
- **Caja blanca**: diez grafos de decisiones del código PHP documentados. **Caja negra**: entradas válidas e inválidas contra resultados visibles.
- **Validación doble**: el frontend valida antes de enviar (incluida la cédula uruguaya con dígito verificador) y el backend repite todo, más las reglas que solo el servidor puede resolver.

## 🛠️ Tecnologías

| Capa | Tecnologías |
|---|---|
| Frontend | HTML5, CSS3, JavaScript (módulos ES, sin frameworks), Leaflet 1.9 + OpenStreetMap, Nominatim |
| Backend | PHP 8 (API REST, MVC), PDO |
| Datos | MariaDB / MySQL (34 tablas), JSON |
| Infraestructura | Docker y Docker Compose, Nginx, Apache (`php:8.3-apache`), Rocky Linux, Bash, cron, UFW, Fail2ban, Suricata, `age` |
| Herramientas | Git, GitHub, Postman, Figma Make |
| Metodología | Scrum (tres sprints, de marzo a noviembre de 2026), Design Thinking, PERT/CPM, matriz de riesgos |

## 👤 Mi rol (Giuliano Crotti)

**Desarrollador Full Stack y Administrador de Sistemas e Infraestructura.**

- **Infraestructura y despliegue**: armé el repositorio de despliegue con Docker ([commits](https://github.com/BCC-Code-Corp/sigeru-project-Despliegue-Docker-/commits/main)): separación de la aplicación en seis servicios, gateway Nginx, el esquema seguro en **tres servidores** (aplicaciones, base de datos y respaldos), TLS, la lista de acceso al backoffice, plantillas de firewall, SSH, Fail2ban y Suricata, copias cifradas y el **volumen de sesiones compartido** para que el login funcione entre las tres APIs.
- **Servidor**: configuración de Rocky Linux (red, SSH y respaldos), políticas de seguridad y de red.
- **Base de datos**: primera versión del script SQL con el DDL completo según el diagrama entidad-relación y su concordancia con el MER.
- **Frontend**: interfaces y estilos responsive del panel y las tablas, mejoras del mapa.
- **Documentación técnica** y colaboración en el resto del sistema (éramos tres).

## 👥 Equipo y créditos

**BCC Code Corp** — empresa de software creada para el Proyecto de Pasaje de Grado 2026 de la Escuela Superior de Informática (ESI - UTU).

| Integrante | Rol en el equipo |
|---|---|
| Francisco Barreto | Coordinador |
| Mateo Cortizo | Subcoordinador |
| Giuliano Crotti | Integrante · Full Stack e infraestructura |

Todo el código de SiGeRU es obra conjunta del equipo y está en [github.com/BCC-Code-Corp](https://github.com/BCC-Code-Corp). Esta vitrina no incluye código fuente; sus textos y diagramas resumen la documentación de los repositorios originales y la presentación final del proyecto.

## 🇬🇧 English summary

**SiGeRU** (Urban Waste Management System) is the 2026 capstone project of team **BCC Code Corp** at ESI - UTU (Montevideo, Uruguay). Residents report overflowing or broken waste containers by picking them on a **Leaflet map**; administrators see KPIs and the month's most-overflowing containers, assign crews and trucks, and manage fleet, routes, collection centres and machinery; crews and operators get their own dashboards. It is built with **HTML/CSS/vanilla JavaScript**, a **PHP 8 REST API in MVC** split into three APIs (Users, Management, Collection) and **MariaDB** (34 tables), with CSRF tokens, bcrypt, brute-force lockout, role checks and an audit log. It is deployed with **Docker Compose** behind an **Nginx** gateway, designed for a three-server setup (apps, database, encrypted backups) on **Rocky Linux**. **My role (Giuliano Crotti):** full-stack developer and systems/infrastructure administrator — Docker deployment and secure three-server design, server setup, the initial database script, frontend styling and technical documentation. The source code belongs to the team and lives at [BCC-Code-Corp](https://github.com/BCC-Code-Corp); this repository is a showcase.

---

<div align="center">

Portfolio: [redsik15.github.io/giulianocrottis-portfolio](https://redsik15.github.io/giulianocrottis-portfolio/) · GitHub: [@Redsik15](https://github.com/Redsik15)

</div>
