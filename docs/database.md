# Base de datos de SiGeRU

> Resumen del modelo de [`BCC-Code-Corp/sigeru-project`](https://github.com/BCC-Code-Corp/sigeru-project) (`Backend/database/sigeru_db.sql`, versión 3.0). Motor: **MariaDB / MySQL**, acceso desde PHP con **PDO** y consultas preparadas.

El script define **34 tablas** y se importa una sola vez sobre una base vacía; los cambios posteriores van como migraciones numeradas (`001_coordenadas_contenedores.sql` … `007_datos_simulados_rutas.sql`). En el despliegue Docker, MariaDB 10.11 lo ejecuta automáticamente al inicializar el volumen por primera vez.

![Diagrama entidad-relación](../media/diagramas/diagrama-entidad-relacion.jpg)

## Grupos de tablas

| Grupo | Tablas |
|---|---|
| **Usuarios y perfiles** | `usuarios`, `funcionarios`, `administradores`, `choferes`, `recolectores`, `operarios`, `vecinos` |
| **Flota, cuadrillas y rutas** | `camiones`, `cuadrillas`, `rutas`, `asignaciones`, `mantenimientos` |
| **Contenedores e incidencias** | `contenedores`, `incidencias`, `historial_incidencias`, `reparaciones`, `reclamos`, `recolecciones` |
| **Centros y residuos** | `centros_acopio`, `maquinaria`, `residuos`, `recepciones`, `historial_capacidad` |
| **Relaciones N a N** | `sigue` (cuadrilla↔ruta), `realiza` (camión↔ruta), `contiene` (ruta↔contenedor), `sobre` (contenedor↔incidencia), `gestionan` (centro↔residuo), `recibe` (camión↔mantenimiento), `necesita` (incidencia↔reparación) |
| **Notificaciones** | `notificaciones`, `notificaciones_leidas` |
| **Seguridad y soporte** | `auditoria`, `intentos_login` |

## Jerarquía de usuarios

Los perfiles se modelan como **especializaciones** de `usuarios`: la clave primaria de cada subtipo es también clave foránea a su supertipo.

```mermaid
erDiagram
    USUARIOS ||--o| VECINOS : "es"
    USUARIOS ||--o| FUNCIONARIOS : "es"
    FUNCIONARIOS ||--o| ADMINISTRADORES : "es"
    FUNCIONARIOS ||--o| CHOFERES : "es"
    FUNCIONARIOS ||--o| RECOLECTORES : "es"
    FUNCIONARIOS ||--o| OPERARIOS : "es"
    USUARIOS {
        int id PK
        string nombre
        string email
        string cedula
        string password "bcrypt"
        enum rol
    }
    FUNCIONARIOS {
        int id PK "FK usuarios"
        date fecha_contratacion
        string email_laboral
    }
    CHOFERES {
        int id PK "FK funcionarios"
        string lic_conducir
        int cuadrilla_id FK
    }
    RECOLECTORES {
        int id PK "FK funcionarios"
        string turno
        int cuadrilla_id FK
    }
    OPERARIOS {
        int id PK "FK funcionarios"
        string especialidad
        int centro_id FK
    }
    VECINOS {
        int id PK "FK usuarios"
        string direccion
    }
```

## Operativa de recolección

```mermaid
erDiagram
    CUADRILLAS ||--o{ CHOFERES : "integra"
    CUADRILLAS ||--o{ RECOLECTORES : "integra"
    CUADRILLAS ||--o{ CAMIONES : "usa"
    CUADRILLAS }o--o{ RUTAS : "sigue"
    CAMIONES }o--o{ RUTAS : "realiza"
    RUTAS }o--o{ CONTENEDORES : "contiene"
    ASIGNACIONES }o--|| RUTAS : "ruta"
    ASIGNACIONES }o--|| CUADRILLAS : "cuadrilla"
    ASIGNACIONES }o--|| CAMIONES : "camión"
    RECOLECCIONES }o--|| CONTENEDORES : "en"
    RECOLECCIONES }o--|| RECOLECTORES : "registra"
    CAMIONES }o--o{ MANTENIMIENTOS : "recibe"
    CAMIONES }o--o| CENTROS_ACOPIO : "pertenece"
    CAMIONES {
        int id PK
        string matricula
        decimal capacidad_carga
        string estado
    }
    RUTAS {
        int id PK
        string zona
        string frecuencia
        string horario
        bool activo
    }
    ASIGNACIONES {
        int id PK
        date fecha
    }
```

## Incidencias y seguimiento

```mermaid
erDiagram
    VECINOS ||--o{ INCIDENCIAS : "reporta"
    CONTENEDORES }o--o{ INCIDENCIAS : "sobre"
    CUADRILLAS ||--o{ INCIDENCIAS : "atiende"
    CAMIONES |o--o{ INCIDENCIAS : "asignado"
    INCIDENCIAS ||--o{ HISTORIAL_INCIDENCIAS : "registra"
    INCIDENCIAS ||--o{ RECLAMOS : "recibe"
    INCIDENCIAS }o--o{ REPARACIONES : "necesita"
    INCIDENCIAS ||--o{ NOTIFICACIONES : "genera"
    NOTIFICACIONES ||--o{ NOTIFICACIONES_LEIDAS : "leída por"
    INCIDENCIAS {
        int id PK
        string ubicacion
        decimal latitud
        decimal longitud
        string estado_contenedor
        string tipo_basura
        string estado_incidencia "abierta, en curso, cerrada, reportada"
        datetime fecha_creacion
    }
    CONTENEDORES {
        int id PK
        string ubicacion
        enum estado "funcional, roto, desbordado"
    }
    HISTORIAL_INCIDENCIAS {
        int id PK
        string estado_anterior
        string estado_nuevo
        string observacion
    }
```

## Centros de acopio y residuos

```mermaid
erDiagram
    CENTROS_ACOPIO ||--o{ MAQUINARIA : "tiene"
    CENTROS_ACOPIO ||--o{ OPERARIOS : "trabaja en"
    CENTROS_ACOPIO }o--o{ RESIDUOS : "gestionan"
    RECEPCIONES }o--|| CENTROS_ACOPIO : "en"
    RECEPCIONES }o--|| RESIDUOS : "de"
    RECEPCIONES }o--|| OPERARIOS : "registra"
    CENTROS_ACOPIO ||--o{ HISTORIAL_CAPACIDAD : "registra"
    CENTROS_ACOPIO {
        int id PK
        string nombre
        string ubicacion
        enum tipo_centro "acopio, vertedero"
        string estado
    }
```

## Decisiones de diseño

- **Baja lógica**: usuarios, camiones, contenedores, centros y maquinaria se marcan `activo = 0` con motivo, conservando historial e integridad referencial.
- **Historiales**: `historial_incidencias` (cada cambio de estado) y `historial_capacidad` (cada actualización de un centro).
- **Auditoría**: `auditoria` guarda usuario, recurso, acción, referencia y detalle de cada operación que modifica datos.
- **Fuerza bruta**: `intentos_login` guarda el email como hash, la cantidad de intentos y hasta cuándo está bloqueado.
- **Datos de prueba marcados**: 50 contenedores con ubicaciones oficiales de la Intendencia de Montevideo, 17 incidencias simuladas y recolecciones y recepciones con `datos_prueba` / `simulado = 1`. Las fechas son relativas al mes en curso, así el top de desbordados siempre tiene datos.

![Modelo relacional](../media/diagramas/modelo-relacional.jpg)
