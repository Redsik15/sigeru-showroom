# Infraestructura y despliegue de SiGeRU

> Resumen de [`BCC-Code-Corp/sigeru-project-Despliegue-Docker-`](https://github.com/BCC-Code-Corp/sigeru-project-Despliegue-Docker-) (carpeta `sigeru-infra/`) y de la presentación final del proyecto. Este repositorio de despliegue lo armé yo (Giuliano Crotti) y luego el equipo lo actualizó a la versión 3.0 de la aplicación.

## Servicios

La aplicación se separa en **seis servicios** con su propio `Dockerfile`, más la base de datos y el gateway:

| Servicio | Imagen / base | Qué sirve | Redes |
|---|---|---|---|
| `gateway` | `nginx:stable-alpine3.24-slim` | Único punto publicado (80, y 443 con TLS) | `proxy` |
| `landing` | `nginx:stable-alpine3.24-slim` (estático) | Portada y páginas públicas | `proxy` |
| `frontend` | `nginx:stable-alpine3.24-slim` (estático) | Acceso, registro y panel operativo | `proxy` |
| `backoffice` | `php:8.3-apache` | Interfaz de administración | `proxy` |
| `api-usuarios` | `php:8.3-apache` + `pdo_mysql` | API Usuarios | `proxy`, `data` |
| `api-gestion` | `php:8.3-apache` + `pdo_mysql` | API Gestión | `proxy`, `data` |
| `api-recoleccion` | `php:8.3-apache` + `pdo_mysql` | API Recolección | `proxy`, `data` |
| `db` | `mariadb:10.11` con *healthcheck* | Base `sigeru_db`, inicializada desde `db/001-sigeru.sql` | `data` (interna) |

- La red `data` es **interna** (`internal: true`): la base no tiene salida ni puerto publicado, y el gateway y el backoffice no están en ella.
- Las APIs esperan a que MariaDB esté sana (`depends_on: condition: service_healthy`) y reciben las credenciales por variables de entorno desde `.env` (excluido de Git; Compose falla con un mensaje claro si falta alguna).
- Las tres APIs montan el volumen **`sigeru_php_sessions`**: una sesión creada por el login en `api-usuarios` es reconocida por `api-gestion` y `api-recoleccion`.
- Volúmenes nombrados: `sigeru_db_data` (datos) y `sigeru_php_sessions` (sesiones).

## Rutas del gateway Nginx

| URL pública | Servicio |
|---|---|
| `/` | `landing` |
| `/Frontend/` y archivos del panel (`login.html`, `panel.html`, `*.js`…) | `frontend` |
| `/backoffice/`, `/backoffice.html` | `backoffice` — **solo desde la red de administración / VPN** (`admin-allowlist.conf`) |
| `/Backend/api/usuarios/` | `api-usuarios` (se reenvía sin el prefijo: `/login.php`) |
| `/Backend/api/gestion/` | `api-gestion` |
| `/Backend/api/recoleccion/` | `api-recoleccion` |
| `/health` | Respuesta `ok` para monitoreo |

Con TLS (`nginx.tls.conf`): redirección 301 de HTTP a HTTPS, TLS 1.2 y 1.3, HTTP/2 y `Strict-Transport-Security`. Los certificados se montan de solo lectura desde `certs/` y nunca se suben al repositorio.

## Levantarlo en un solo equipo

```bash
cd sigeru-infra
cp .env.example .env          # definir MARIADB_USER, MARIADB_PASSWORD y MARIADB_ROOT_PASSWORD
docker compose config         # revisar la configuración
docker compose up -d --build  # construir e iniciar
# http://localhost:8080 (o el puerto de HTTP_PORT)
docker compose ps
docker compose logs -f
```

En desarrollo, `compose.dev.yaml` publica los puertos internos de cada servicio solo en `127.0.0.1`. Para detener sin perder datos: `docker compose down` (sin `-v`).

## Esquema seguro en tres servidores

```mermaid
flowchart LR
    U(("Usuarios")) -->|"HTTPS 443<br/>(80 redirige)"| FW1
    ADM(("Administración<br/>por VPN")) -->|"SSH por clave<br/>backoffice"| FW1
    subgraph H1["1 · Aplicaciones"]
        FW1["Firewall"] --> NG["Nginx gateway"]
        NG --> APPS["landing · frontend · backoffice<br/>api-usuarios · api-gestion · api-recoleccion"]
        IDS["Suricata (IDS)"]
        F2B["Fail2ban (SSH)"]
    end
    subgraph H2["2 · Base de datos"]
        FW2["Firewall: 3306 solo<br/>desde la IP de aplicaciones"] --> MDB[("MariaDB<br/>ligada a DB_BIND_IP privada")]
    end
    subgraph H3["3 · Respaldos"]
        BK[("Receptor SSH<br/>sin puertos de aplicación")]
    end
    APPS -->|"red privada / VPN"| FW2
    MDB -->|"mariadb-dump → gzip → age<br/>rsync por SSH"| BK
```

| Host | Archivo | Puntos clave |
|---|---|---|
| Aplicaciones | `compose.app-server.yaml` + `app-server.env.example` | Solo el gateway publica 80/443; las APIs llegan a MariaDB por la IP privada del host de base de datos. |
| Base de datos | `compose.database-server.yaml` + `database-server.env.example` | 3306 ligado a `DB_BIND_IP` privada; el firewall acepta solo la IP de aplicaciones. |
| Respaldos | `host-security/backup-database.sh` + `BACKUPS.md` | El host de base de datos inicia el envío; los dumps viajan cifrados con la clave pública `age`. La clave privada vive solo en el host de respaldos. |

### Endurecimiento del host (`host-security/`)

- **Firewall**: plantilla UFW (`configure-ufw.sh`) y advertencia documentada: los puertos publicados por Docker pueden saltearse UFW, así que hay que filtrar también en el firewall perimetral o en la cadena `DOCKER-USER`.
- **SSH**: `sshd/99-sigeru.conf.example` (acceso por clave, usuario no root), aplicado recién después de verificar una segunda sesión abierta.
- **Fail2ban**: `fail2ban/sshd.local` para SSH.
- **Suricata**: procedimiento para modo IDS (validar con `suricata -T`); IPS queda pendiente de pruebas.
- **Matriz de requisitos y evidencias**: la guía `docs/SEGURIDAD-Y-DESPLIEGUE.md` separa lo que quedó configurado en código de lo que hay que demostrar en los servidores reales (capturas de firewall, prueba de HTTPS, restauración de un respaldo, informe OWASP).

## Servidor del laboratorio

![Despliegue distribuido](../media/diagramas/despliegue-distribuido.jpg)

- **Sistema operativo**: Rocky Linux, administrado con DNF, systemd, NetworkManager, SSH, Bash y cron.
- **Entorno**: tres máquinas virtuales (aplicaciones, base de datos y respaldos).
- **Plan de respaldo**: incremental de lunes a sábado a las 20:00, completo los domingos a las 19:00, en el servidor de respaldo, conservando las cinco copias finalizadas más recientes y registrando cada ejecución con la hora de Montevideo.

![Plan de respaldo](../media/diagramas/plan-de-respaldo.jpg)

## Opciones de instalación (modelo comercial)

| | Instalación en servidor del cliente | Despliegue en la nube |
|---|---|---|
| Stack | Rocky Linux + Docker Compose | Servidores de BCC Code Corp |
| Ventaja | Control total de los datos y la infraestructura | Sin inversión en infraestructura propia |
| Incluye | Documento del software, manuales de instalación y capacitación | Configuración, capacitación, respaldos y actualizaciones |
