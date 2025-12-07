# Entorno de Desarrollo MariaDB con Docker

Un entorno de desarrollo MariaDB basado en Docker con PHPMyAdmin para facilitar la gestión de bases de datos.

## Características

- Servidor de base de datos **MariaDB** (última versión)
- Interfaz web **PHPMyAdmin** para la administración de bases de datos
- Almacenamiento de datos **persistente**
- **Red personalizada** para la comunicación entre servicios
- **Configuración sencilla** con Docker Compose

## Requisitos Previos

- [Docker](https://docs.docker.com/get-docker/) instalado
- [Docker Compose](https://docs.docker.com/compose/install/) instalado
- Puertos 3306 y 8080 disponibles en tu máquina host

## Inicio Rápido

1. Clona el repositorio:
```bash
git clone <your-repo-url>
cd docker-mariadb
```

2. Inicia los servicios:
```bash
docker-compose up -d
```

3. Accede a PHPMyAdmin en [http://localhost:8080](http://localhost:8080)

## Arquitectura

### Servicios

- **mariadb**: Servidor de base de datos MariaDB expuesto en el puerto 3306
- **phpmyadmin**: Herramienta de gestión de base de datos basada en web en el puerto 8080

### Red

Ambos servicios se comunican a través de una red bridge personalizada de Docker llamada `mariadb-network`.

### Persistencia de Datos

Los archivos de la base de datos se almacenan en el directorio `./mariadb-data/`, que se monta en `/var/lib/mysql` dentro del contenedor. Esto asegura que tus datos persistan incluso cuando los contenedores se detengan o eliminen.

## Configuración

### Credenciales de la Base de Datos

| Configuración | Valor |
|---------------|-------|
| Contraseña Root | `rootpassword` |
| Base de Datos | `workflowup` |
| Usuario | `admindb` |
| Contraseña Usuario | `admindb` |

**Nota**: Cambia estas credenciales en `docker-compose.yml` antes de desplegar en producción.

### Variables de Entorno

La configuración utiliza las variables de entorno oficiales de la imagen MariaDB:
- `MARIADB_ROOT_PASSWORD`
- `MARIADB_DATABASE`
- `MARIADB_USER`
- `MARIADB_PASSWORD`

## Uso

### Iniciar Servicios

```bash
docker-compose up -d
```

### Detener Servicios

```bash
docker-compose down
```

### Ver Logs

```bash
# Logs de MariaDB
docker-compose logs -f mariadb

# Logs de PHPMyAdmin
docker-compose logs -f phpmyadmin
```

### Acceder a la CLI de MariaDB

**Como usuario root:**
```bash
docker exec -it mariadb_1 mariadb -u root -p
# Password: rootpassword
```

**Como usuario de aplicación:**
```bash
docker exec -it mariadb_1 mariadb -u admindb -p
# Password: admindb
```

### Reiniciar Servicios

```bash
docker-compose restart
```

### Eliminar Contenedores (Mantener Datos)

```bash
docker-compose down
```

### Eliminar Todo Incluyendo Datos

```bash
docker-compose down -v
rm -rf mariadb-data/
```

## Métodos de Conexión

### 1. Interfaz Web PHPMyAdmin

Navega a [http://localhost:8080](http://localhost:8080) e inicia sesión con:
- **Servidor**: `mariadb`
- **Usuario**: `root` o `admindb`
- **Contraseña**: `rootpassword` o `admindb`

### 2. Conexión Directa a la Base de Datos

Conéctate a MariaDB directamente usando cualquier cliente MySQL:
- **Host**: `localhost`
- **Puerto**: `3306`
- **Usuario**: `admindb`
- **Contraseña**: `admindb`
- **Base de Datos**: `workflowup`

### 3. Acceso al Shell del Contenedor

```bash
docker exec -it mariadb_1 bash
```

## Estructura de Archivos

```
docker-mariadb/
├── docker-compose.yml          # Configuración activa de Docker Compose
├── docker-compose.yml-v1       # Versión anterior (referencia)
├── mariadb-data/              # Almacenamiento persistente de base de datos (creado automáticamente)
├── CLAUDE.md                  # Instrucciones para Claude Code
└── README.md                  # Este archivo
```

## Solución de Problemas

### Puerto Ya en Uso

Si el puerto 3306 o 8080 ya está en uso, puedes modificar el mapeo de puertos en `docker-compose.yml`:

```yaml
ports:
  - "3307:3306"  # Cambia el puerto del host a 3307
```

### Problemas de Permisos

Si encuentras problemas de permisos con el directorio `mariadb-data`:

```bash
sudo chown -R $(id -u):$(id -g) mariadb-data/
```

### Reiniciar Base de Datos

Para comenzar de nuevo con una base de datos limpia:

```bash
docker-compose down -v
rm -rf mariadb-data/
docker-compose up -d
```

## Notas de Seguridad

- **Cambia las contraseñas por defecto** antes de usar en producción
- El directorio `mariadb-data/` contiene datos sensibles - agrégalo a `.gitignore`
- Considera usar Docker secrets o archivos de entorno para las credenciales
- Restringe el acceso a PHPMyAdmin en entornos de producción

## Historial de Versiones

- **v1**: Configuración inicial usando variables de entorno `MYSQL_*`
- **Actual**: Actualizado para usar variables de entorno `MARIADB_*` (convención oficial de MariaDB)

## Licencia

Este proyecto es de código abierto y está disponible bajo la [Licencia MIT](LICENSE).

## Contribuciones

¡Las contribuciones son bienvenidas! No dudes en enviar un Pull Request.
