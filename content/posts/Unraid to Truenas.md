---
title: Migración de Unraid a Truenas
description: Pequeño manual para migrar de Truenas a Unraid
date: 2026-09-11 07:00:00 +01:00
categories: 
    - Nas
tags: 
    - Unraid
    - Software
    - Config
    - Truenas
weight: 1
---

## IMPORTANTE: USA ESTE MANUAL BAJO TU PROPIA RESPONSABILIDAD. NO ME HAGO CARGO DE PERDIDAS DE DATOS  
## En muchos aspectos, este manual se ha simplificado

# Manual de migración: Unraid → TrueNAS SCALE

## Objetivo

Migrar un NAS existente basado en Unraid a TrueNAS SCALE reutilizando el mismo equipo físico.

La migración se realizará mediante copia de archivos desde los discos XFS de Unraid a nuevos pools ZFS de TrueNAS usando `rsync`.

No se importarán directamente los discos de Unraid como pools de TrueNAS, porque los discos de origen están formateados en XFS y los pools de TrueNAS usarán ZFS.

---

## Inventario de origen: Unraid

| Disco | Tipo | Tamaño | Uso actual | Sistema de archivos |
|---|---:|---:|---|---|
| Disco multimedia | HDD mecánico | 10 TB | Multimedia | XFS |
| Disco rápido | NVMe | 1 TB | `appdata`, Nextcloud, Immich y aplicaciones | XFS |
| Disco backup | HDD mecánico | 4 TB | Backups | XFS |

Servicios actuales relevantes:

- Nextcloud
- Immich
- Bases de datos de los contenedores
- Redis, si está instalado
- Borg/Borgmatic u otro sistema de backup
- Contenedores Docker adicionales
- Multimedia para Plex, Jellyfin u otros servicios

---

## Inventario de destino: TrueNAS SCALE

| Dispositivo | Tipo | Tamaño | Uso previsto |
|---|---:|---:|---|
| SSD SATA | SSD | 120 GB | Sistema operativo TrueNAS SCALE |
| HDD nuevo | HDD mecánico | 10 TB | `POOL-MULTIMEDIA` |
| NVMe nuevo temporal | NVMe | 250 GB | `POOL-RAPIDO` temporal |
| HDD reutilizado | HDD mecánico | 4 TB | `POOL-BACKUP` |
| NVMe antiguo Unraid | NVMe | 1 TB | Sustituirá al NVMe temporal de 250 GB |

El NVMe de 1 TB se conectará inicialmente mediante una caja/adaptador USB solo para leer y migrar datos. Posteriormente se instalará en el único slot M.2 interno de la placa base.

> **Importante:** no se debe crear un pool ZFS permanente sobre un disco conectado por USB. El USB se utilizará únicamente como conexión temporal durante la copia.

---

# Principios de seguridad

Antes de empezar, se aplicarán estas reglas:

1. No borrar, formatear ni reutilizar los discos originales de Unraid hasta que TrueNAS esté validado.
2. No confiar en un backup Borg sin comprobar que se puede restaurar.
3. No copiar una base de datos mientras está activa.
4. No utilizar `rsync --delete` en la primera transferencia.
5. Identificar siempre los discos por modelo, tamaño y número de serie; nunca solo por `/dev/sdX`.
6. Mantener al menos dos copias de los datos importantes durante toda la migración:
   - Los discos originales de Unraid.
   - La copia nueva en TrueNAS.
7. No crear el pool de datos de TrueNAS sobre dispositivos USB.
8. Documentar rutas, usuarios, UID/GID, variables de entorno y configuración de los contenedores antes de apagar Unraid.

---

# Fase 0: preparación en Unraid

## 0.1 Verificar que el origen está sano

Antes de desmontar discos, comprobar:

- El array no tiene errores.
- Ningún disco está deshabilitado.
- No hay errores SMART críticos.
- Los datos importantes son accesibles.
- Las aplicaciones funcionan antes de iniciar el cambio.

Revisar:

- Estado del array.
- Estado SMART del HDD de 10 TB.
- Estado SMART del HDD de 4 TB.
- Estado SMART del NVMe de 1 TB.
- Logs de Docker.
- Logs de Nextcloud e Immich.
- Errores del sistema de backups Borg/Borgmatic.

> Si Borg muestra repositorios en rojo o backups fallidos, no se debe considerar una copia garantizada hasta hacer una restauración de prueba.

---

## 0.2 Registrar configuración de Unraid

Guardar en un ordenador externo o imprimir/anotar:

- Direcciones IP estáticas.
- VLAN, si se usan.
- Puertos publicados.
- Redes Docker.
- Variables de entorno de todos los contenedores.
- Mapeos de volúmenes.
- UID/GID usados por los contenedores.
- Usuario y grupo de ficheros multimedia.
- Rutas de Nextcloud.
- Rutas de Immich.
- Rutas de MariaDB/PostgreSQL.
- Rutas de Redis.
- Rutas de los backups.
- Configuración de proxy inverso, DNS, VPN y certificados.
- Ficheros `docker-compose.yml`, `.env`, scripts y configuraciones personalizadas.

Ejemplo de información a conservar:

```text
PUID=99
PGID=100
TZ=Europe/Madrid

/appdata/nextcloud
/appdata/immich
/appdata/postgres
/appdata/mariadb
/appdata/redis

/mnt/user/Media
/mnt/user/Backups
/mnt/user/domains
```

Guardar también los ficheros de configuración de cada servicio:

```bash
docker-compose.yml
compose.yaml
.env
traefik.yml
dynamic.yml
config.php
immich.env
nextcloud.env
borgmatic/config.yaml
```

---

## 0.3 Crear exports lógicos de bases de datos

Aunque se vaya a copiar `appdata`, se recomienda crear exports lógicos de las bases de datos.

Esto ofrece una vía de recuperación si el directorio de datos de una base de datos no arranca correctamente en TrueNAS.

### MariaDB / MySQL

Primero identifica el nombre real del contenedor:

```bash
docker ps --format 'table {{.Names}}\t{{.Image}}'
```

Después ejecuta un dump completo:

```bash
docker exec NOMBRE_CONTENEDOR_MARIADB \
  mariadb-dump --all-databases --single-transaction --routines --events \
  > /mnt/user/Backups/mariadb-all.sql
```

Si el binario disponible es `mysqldump`:

```bash
docker exec NOMBRE_CONTENEDOR_MARIADB \
  mysqldump --all-databases --single-transaction --routines --events \
  > /mnt/user/Backups/mariadb-all.sql
```

Comprobar que el archivo se ha creado:

```bash
ls -lh /mnt/user/Backups/mariadb-all.sql
head -n 20 /mnt/user/Backups/mariadb-all.sql
```

### PostgreSQL

Identifica el contenedor:

```bash
docker ps --format 'table {{.Names}}\t{{.Image}}'
```

Exporta todas las bases de datos:

```bash
docker exec -u postgres NOMBRE_CONTENEDOR_POSTGRES \
  pg_dumpall \
  > /mnt/user/Backups/postgres-all.sql
```

Comprobar el resultado:

```bash
ls -lh /mnt/user/Backups/postgres-all.sql
head -n 20 /mnt/user/Backups/postgres-all.sql
```

> Si PostgreSQL necesita autenticación, adapta el usuario, la variable `PGPASSWORD` o el comando a la configuración real del contenedor.

---

## 0.4 Detener aplicaciones antes de la copia final

No detener todavía los contenedores si se quiere hacer una primera copia inicial mientras Unraid sigue funcionando.

Sin embargo, antes de la segunda y última sincronización deben detenerse todos los servicios que escriban datos.

Por ejemplo:

```bash
docker stop nextcloud
docker stop immich-server
docker stop immich-machine-learning
docker stop mariadb
docker stop postgres
docker stop redis
docker stop plex
docker stop jellyfin
docker stop NOMBRE_OTROS_CONTENEDORES
```

O detener todos los contenedores:

```bash
docker stop $(docker ps -q)
```

Verificar:

```bash
docker ps
```

La salida debe estar vacía o contener solamente los contenedores que deliberadamente se hayan dejado activos.

---

# Fase 1: instalar TrueNAS SCALE

## 1.1 Conectar los discos iniciales

Instalar en el mismo NAS:

- SSD SATA de 120 GB para el sistema operativo.
- HDD nuevo de 10 TB para multimedia.
- NVMe nuevo de 250 GB para el pool rápido temporal.
- HDD de 4 TB procedente de Unraid para el pool de backup.

No conectar todavía el NVMe antiguo de 1 TB como miembro de ningún pool ZFS.

Si se conecta mediante caja USB, será solo para copiar su contenido posteriormente.

---

## 1.2 Instalar TrueNAS SCALE

1. Crear un USB de instalación de TrueNAS SCALE.
2. Arrancar el servidor desde el USB.
3. Instalar TrueNAS SCALE en el SSD SATA de 120 GB.
4. No seleccionar ninguno de los discos de datos.
5. Configurar red e IP fija.
6. Acceder a la interfaz web.
7. Activar SSH temporalmente para la migración si resulta necesario.

Ejemplo de información de red:

```text
IP TrueNAS: 192.168.1.20
Gateway: 192.168.1.1
DNS: 192.168.1.1
Hostname: truenas
```

> El dispositivo de arranque de 120 GB debe ser exclusivamente para el sistema. No almacenar datos de aplicaciones ni multimedia en el disco de sistema.

---

# Fase 2: crear los pools ZFS

## 2.1 Crear `POOL-MULTIMEDIA`

Crear un pool ZFS usando el HDD nuevo de 10 TB.

Nombre:

```text
POOL-MULTIMEDIA
```

Topología:

```text
Un único disco
```

Datasets recomendados:

```text
POOL-MULTIMEDIA/multimedia
POOL-MULTIMEDIA/documentos
POOL-MULTIMEDIA/fotos
POOL-MULTIMEDIA/descargas
```

Si la biblioteca de Immich es muy grande, puede estar en este pool:

```text
POOL-MULTIMEDIA/immich-library
```

> Un único disco ZFS no proporciona redundancia. Si falla ese HDD y no existe backup, se perderán los datos almacenados en él.

---

## 2.2 Crear `POOL-RAPIDO`

Crear un pool ZFS usando el NVMe de 250 GB.

Nombre:

```text
POOL-RAPIDO
```

Topología:

```text
Un único disco
```

Datasets recomendados:

```text
POOL-RAPIDO/appdata
POOL-RAPIDO/databases
POOL-RAPIDO/immich-cache
POOL-RAPIDO/nextcloud-data
POOL-RAPIDO/docker
```

### Recomendación de distribución

| Tipo de dato | Dataset recomendado |
|---|---|
| Configuración de contenedores | `POOL-RAPIDO/appdata` |
| MariaDB/PostgreSQL | `POOL-RAPIDO/databases` |
| Redis | `POOL-RAPIDO/appdata/redis` |
| Caché y miniaturas de Immich | `POOL-RAPIDO/immich-cache` |
| Biblioteca original de fotos/vídeos | `POOL-MULTIMEDIA/immich-library` |
| Datos de usuario de Nextcloud | Según tamaño: `POOL-RAPIDO/nextcloud-data` o `POOL-MULTIMEDIA/nextcloud-data` |

> El NVMe de 250 GB es temporal y se sustituirá posteriormente por el NVMe de 1 TB. No llenarlo demasiado; dejar margen suficiente para sistema de archivos, snapshots y bases de datos.

---

## 2.3 Crear `POOL-BACKUP`

Crear un pool ZFS usando el HDD de 4 TB.

Nombre:

```text
POOL-BACKUP
```

Dataset recomendado:

```text
POOL-BACKUP/backups
```

Opcionales:

```text
POOL-BACKUP/borg
POOL-BACKUP/database-dumps
POOL-BACKUP/configuration
POOL-BACKUP/replication
```

> Al crear este pool se borrará el contenido existente del disco de 4 TB que venía de Unraid. Antes de hacerlo, asegúrate de que sus backups importantes se han copiado a otro sitio o de que no son la única copia existente.

---

## 2.4 Configurar propiedades básicas de datasets

Ajustar según el uso, evitando configuraciones demasiado agresivas al principio.

Recomendación inicial:

| Dataset | Compresión | `atime` | Uso |
|---|---|---|---|
| Multimedia | `lz4` | Off | Archivos grandes de vídeo/audio |
| Appdata | `lz4` | Off | Configuración de aplicaciones |
| Databases | `lz4` | Off | MariaDB/PostgreSQL |
| Backups | `lz4` | Off | Borg, exports SQL y ficheros críticos |

Para bases de datos, mantener `sync=standard` salvo que se comprenda perfectamente la implicación de modificarlo.

No configurar inicialmente:

```text
sync=disabled
```

porque puede aumentar el riesgo de corrupción tras corte eléctrico o fallo del sistema.

---

# Fase 3: conectar y montar discos XFS de Unraid

## 3.1 Conectar los discos de origen

Conectar temporalmente:

- HDD de 10 TB de Unraid.
- NVMe de 1 TB de Unraid mediante adaptador/caja USB.
- Otros discos necesarios de Unraid.

El objetivo es solo leer desde ellos y copiar al destino ZFS.

No añadir estos discos a pools ZFS.

No pulsar opciones de formateo.

No ejecutar comandos destructivos sobre ellos.

---

## 3.2 Identificar discos con seguridad

Ejecutar:

```bash
lsblk -o NAME,SIZE,FSTYPE,LABEL,MODEL,SERIAL,MOUNTPOINTS
```

También puede ser útil:

```bash
blkid
```

Ejemplo orientativo:

```text
NAME        SIZE FSTYPE MODEL                 SERIAL
sda         111G        Crucial BX500         ...
sdb         9.1T  zfs   WDC WD100...          ...
sdc         3.6T  zfs   Seagate...            ...
sdd         9.1T  xfs   WDC WD100...          ...
sde       931.5G  xfs   Samsung SSD...        ...
```

En este ejemplo:

- `/dev/sdb` sería el nuevo HDD de 10 TB con ZFS.
- `/dev/sdc` sería el HDD de 4 TB convertido a ZFS.
- `/dev/sdd` sería el HDD XFS de 10 TB de Unraid.
- `/dev/sde` sería el NVMe XFS de 1 TB conectado por USB.

> Los nombres `/dev/sdX` pueden cambiar tras reiniciar, conectar o desconectar unidades. Confirmar siempre modelo, tamaño y número de serie.

---

## 3.3 Crear puntos de montaje temporales

```bash
mkdir -p /mnt/import-unraid-media
mkdir -p /mnt/import-unraid-nvme
```

---

## 3.4 Montar los discos XFS en solo lectura

Montar el HDD XFS de multimedia:

```bash
mount -o ro -t xfs /dev/sdX1 /mnt/import-unraid-media
```

Montar el NVMe XFS de appdata:

```bash
mount -o ro -t xfs /dev/sdY1 /mnt/import-unraid-nvme
```

Sustituir:

- `/dev/sdX1` por la partición XFS del HDD multimedia de Unraid.
- `/dev/sdY1` por la partición XFS del NVMe de Unraid.

Comprobar que están montados:

```bash
findmnt /mnt/import-unraid-media
findmnt /mnt/import-unraid-nvme
```

Comprobar contenido:

```bash
ls -lah /mnt/import-unraid-media
ls -lah /mnt/import-unraid-nvme
```

Buscar estructura de origen:

```bash
find /mnt/import-unraid-media -maxdepth 2 -type d | sort | head -n 100
find /mnt/import-unraid-nvme -maxdepth 2 -type d | sort | head -n 100
```

---

# Fase 4: primera transferencia con rsync

## 4.1 Regla esencial

La primera copia se realiza:

- Sin `--delete`.
- Con los discos de origen montados en modo lectura.
- Con `--dry-run` antes de la copia real.
- Conservando permisos, ACL y atributos extendidos.

---

## 4.2 Crear directorios de destino

Crear los directorios base si no existen:

```bash
mkdir -p /mnt/POOL-MULTIMEDIA/multimedia
mkdir -p /mnt/POOL-MULTIMEDIA/immich-library
mkdir -p /mnt/POOL-RAPIDO/appdata
mkdir -p /mnt/POOL-RAPIDO/databases
mkdir -p /mnt/POOL-BACKUP/backups
```

> En TrueNAS es preferible crear datasets desde la interfaz web y usar esas rutas. No crear directorios manuales como sustituto de datasets cuando se necesita una separación real de propiedades, snapshots o permisos.

---

## 4.3 Simulación de multimedia

Primero realizar una simulación:

```bash
rsync -aHAXn \
  --numeric-ids \
  --info=progress2 \
  /mnt/import-unraid-media/ \
  /mnt/POOL-MULTIMEDIA/multimedia/
```

Revisar que:

- El origen termina con `/`.
- El destino es el dataset correcto.
- No se intenta copiar a un directorio erróneo.
- No se muestran errores de permisos o I/O.
- No se copian rutas inesperadas.

Diferencia importante:

```bash
/origen/
```

copia el contenido de `origen`.

```bash
/origen
```

copia el directorio `origen` dentro del destino.

---

## 4.4 Copia real de multimedia

Cuando la simulación sea correcta:

```bash
rsync -aHAX \
  --numeric-ids \
  --info=progress2 \
  --partial \
  --partial-dir=.rsync-partial \
  /mnt/import-unraid-media/ \
  /mnt/POOL-MULTIMEDIA/multimedia/
```

Las opciones usadas significan:

| Opción | Función |
|---|---|
| `-a` | Modo archivo: conserva estructura, permisos, fechas, propietarios y enlaces |
| `-H` | Conserva hardlinks |
| `-A` | Conserva ACL |
| `-X` | Conserva atributos extendidos |
| `--numeric-ids` | Conserva UID/GID numéricos sin traducirlos a nombres |
| `--info=progress2` | Muestra progreso global |
| `--partial` | Conserva archivos parciales tras una interrupción |
| `--partial-dir=.rsync-partial` | Guarda partes incompletas en un directorio temporal |
| `-n` | Simulación; no se usa en la copia real |

> Si una transferencia se interrumpe, vuelve a ejecutar exactamente el mismo comando. Rsync comparará origen y destino y continuará copiando únicamente lo que falte o haya cambiado.

---

## 4.5 Copiar appdata

Antes de copiar `appdata`, verificar cómo se organiza el NVMe de Unraid:

```bash
find /mnt/import-unraid-nvme -maxdepth 3 -type d | sort | head -n 200
```

Simulación:

```bash
rsync -aHAXn \
  --numeric-ids \
  --info=progress2 \
  /mnt/import-unraid-nvme/appdata/ \
  /mnt/POOL-RAPIDO/appdata/
```

Copia real:

```bash
rsync -aHAX \
  --numeric-ids \
  --info=progress2 \
  --partial \
  --partial-dir=.rsync-partial \
  /mnt/import-unraid-nvme/appdata/ \
  /mnt/POOL-RAPIDO/appdata/
```

> La primera copia de `appdata` puede hacerse para adelantar trabajo, pero la copia definitiva deberá realizarse con todos los contenedores detenidos en Unraid.

---

## 4.6 Copiar biblioteca de Immich

Primero identifica en Unraid dónde están:

- `UPLOAD_LOCATION`.
- Fotos originales.
- Vídeos originales.
- Archivos procesados.
- Miniaturas.
- `library`.
- `upload`.
- `thumbs`.
- `encoded-video`.
- Datos de PostgreSQL.

Ejemplo de copia de biblioteca al HDD multimedia:

```bash
rsync -aHAXn \
  --numeric-ids \
  --info=progress2 \
  /mnt/import-unraid-nvme/immich-library/ \
  /mnt/POOL-MULTIMEDIA/immich-library/
```

Cuando se valide:

```bash
rsync -aHAX \
  --numeric-ids \
  --info=progress2 \
  --partial \
  --partial-dir=.rsync-partial \
  /mnt/import-unraid-nvme/immich-library/ \
  /mnt/POOL-MULTIMEDIA/immich-library/
```

La base de datos PostgreSQL debe ir al dataset rápido:

```bash
rsync -aHAX \
  --numeric-ids \
  --info=progress2 \
  --partial \
  --partial-dir=.rsync-partial \
  /mnt/import-unraid-nvme/appdata/postgres/ \
  /mnt/POOL-RAPIDO/databases/postgres/
```

> No arranques Immich hasta tener la biblioteca y la base de datos copiadas desde un estado consistente.

---

## 4.7 Copiar datos de Nextcloud

Identificar por separado:

- Configuración de Nextcloud.
- Directorio `config`.
- Directorio `custom_apps`.
- Directorio de datos (`data`).
- Base de datos MariaDB/PostgreSQL.
- Redis, si se utiliza.

Ejemplo de estructura de destino:

```text
POOL-RAPIDO/appdata/nextcloud
POOL-RAPIDO/databases/mariadb
POOL-MULTIMEDIA/nextcloud-data
```

Ejemplo de copia de configuración:

```bash
rsync -aHAX \
  --numeric-ids \
  --info=progress2 \
  --partial \
  --partial-dir=.rsync-partial \
  /mnt/import-unraid-nvme/appdata/nextcloud/ \
  /mnt/POOL-RAPIDO/appdata/nextcloud/
```

Ejemplo de copia de datos de usuario si están en el HDD multimedia:

```bash
rsync -aHAX \
  --numeric-ids \
  --info=progress2 \
  --partial \
  --partial-dir=.rsync-partial \
  /mnt/import-unraid-media/nextcloud-data/ \
  /mnt/POOL-MULTIMEDIA/nextcloud-data/
```

Ejemplo de copia de MariaDB:

```bash
rsync -aHAX \
  --numeric-ids \
  --info=progress2 \
  --partial \
  --partial-dir=.rsync-partial \
  /mnt/import-unraid-nvme/appdata/mariadb/ \
  /mnt/POOL-RAPIDO/databases/mariadb/
```

---

# Fase 5: sincronización final

## 5.1 Detener Unraid correctamente

Una vez completada la primera copia, detener todos los contenedores en Unraid.

Ejemplo:

```bash
docker stop $(docker ps -q)
```

Verificar:

```bash
docker ps
```

Crear los últimos dumps de bases de datos:

```bash
docker exec NOMBRE_CONTENEDOR_MARIADB \
  mariadb-dump --all-databases --single-transaction --routines --events \
  > /mnt/user/Backups/mariadb-final.sql
```

```bash
docker exec -u postgres NOMBRE_CONTENEDOR_POSTGRES \
  pg_dumpall \
  > /mnt/user/Backups/postgres-final.sql
```

Copiar esos exports SQL también al destino TrueNAS.

---

## 5.2 Segunda pasada de multimedia

Primero comprobar diferencias:

```bash
rsync -aHAXn \
  --numeric-ids \
  --delete \
  --itemize-changes \
  /mnt/import-unraid-media/ \
  /mnt/POOL-MULTIMEDIA/multimedia/
```

Revisar cuidadosamente:

- Archivos nuevos.
- Archivos modificados.
- Archivos que se borrarían.
- Rutas inesperadas.
- Directorios incorrectos.

Solo si la salida es correcta, ejecutar la sincronización final:

```bash
rsync -aHAX \
  --numeric-ids \
  --delete \
  --info=progress2 \
  /mnt/import-unraid-media/ \
  /mnt/POOL-MULTIMEDIA/multimedia/
```

---

## 5.3 Segunda pasada de appdata

Simulación:

```bash
rsync -aHAXn \
  --numeric-ids \
  --delete \
  --itemize-changes \
  /mnt/import-unraid-nvme/appdata/ \
  /mnt/POOL-RAPIDO/appdata/
```

Sincronización final:

```bash
rsync -aHAX \
  --numeric-ids \
  --delete \
  --info=progress2 \
  /mnt/import-unraid-nvme/appdata/ \
  /mnt/POOL-RAPIDO/appdata/
```

Hacer lo mismo con datasets separados:

```bash
rsync -aHAX \
  --numeric-ids \
  --delete \
  --info=progress2 \
  /mnt/import-unraid-nvme/appdata/postgres/ \
  /mnt/POOL-RAPIDO/databases/postgres/
```

```bash
rsync -aHAX \
  --numeric-ids \
  --delete \
  --info=progress2 \
  /mnt/import-unraid-nvme/appdata/mariadb/ \
  /mnt/POOL-RAPIDO/databases/mariadb/
```

---

## 5.4 Verificación final con rsync

Después de cada copia, ejecutar una comprobación sin modificar archivos:

```bash
rsync -aHAXn \
  --numeric-ids \
  --itemize-changes \
  /mnt/import-unraid-media/ \
  /mnt/POOL-MULTIMEDIA/multimedia/
```

Y para appdata:

```bash
rsync -aHAXn \
  --numeric-ids \
  --itemize-changes \
  /mnt/import-unraid-nvme/appdata/ \
  /mnt/POOL-RAPIDO/appdata/
```

Una salida vacía o sin cambios relevantes significa que origen y destino están sincronizados según los atributos comparados por rsync.

Comprobar tamaños globales:

```bash
du -sh /mnt/import-unraid-media
du -sh /mnt/POOL-MULTIMEDIA/multimedia
```

```bash
du -sh /mnt/import-unraid-nvme/appdata
du -sh /mnt/POOL-RAPIDO/appdata
```

Comprobar algunos hashes de archivos importantes:

```bash
sha256sum /mnt/import-unraid-media/ruta/archivo-importante
sha256sum /mnt/POOL-MULTIMEDIA/multimedia/ruta/archivo-importante
```

---

# Fase 6: configurar servicios en TrueNAS

## 6.1 Elegir método de aplicaciones

TrueNAS SCALE puede ejecutar aplicaciones mediante su sistema de Apps, normalmente basado en Docker.

Antes de desplegar:

- Usar rutas de datasets estables.
- Mantener los permisos coherentes.
- Adaptar UID/GID a la forma de gestión de usuarios de TrueNAS.
- No exponer bases de datos por SMB.
- Separar datos de aplicaciones, bases de datos y bibliotecas de usuario.

Ejemplo de rutas de host:

```text
/mnt/POOL-RAPIDO/appdata/nextcloud
/mnt/POOL-RAPIDO/appdata/immich
/mnt/POOL-RAPIDO/databases/postgres
/mnt/POOL-RAPIDO/databases/mariadb
/mnt/POOL-MULTIMEDIA/immich-library
/mnt/POOL-MULTIMEDIA/nextcloud-data
/mnt/POOL-MULTIMEDIA/multimedia
```

---

## 6.2 Permisos

Antes de arrancar contenedores, comprobar propietarios:

```bash
ls -lan /mnt/POOL-RAPIDO/appdata
ls -lan /mnt/POOL-RAPIDO/databases
ls -lan /mnt/POOL-MULTIMEDIA/immich-library
```

Los UID/GID copiados desde Unraid pueden no coincidir con los usuarios de TrueNAS.

No ejecutar `chown -R` indiscriminadamente sobre datasets grandes antes de conocer qué usuario requiere cada aplicación.

Primero consultar los valores esperados por cada contenedor:

```bash
id
getent passwd
getent group
```

Ejemplo de ajuste, solo después de confirmar el UID/GID adecuado:

```bash
chown -R UID:GID /mnt/POOL-RAPIDO/appdata/NOMBRE_SERVICIO
```

---

## 6.3 Restaurar Nextcloud

Antes de poner Nextcloud accesible:

1. Configurar contenedor web/PHP.
2. Configurar base de datos.
3. Restaurar o reutilizar la configuración `config.php`.
4. Configurar la ruta correcta de `datadirectory`.
5. Configurar Redis si se usaba.
6. Activar modo mantenimiento inicialmente.
7. Comprobar que la instancia detecta todos los archivos.
8. Ejecutar reparaciones necesarias mediante `occ`.

Ejemplo orientativo:

```bash
php occ maintenance:mode --on
php occ status
php occ maintenance:repair
php occ files:scan --all
php occ maintenance:mode --off
```

Los comandos exactos dependen de cómo se despliegue el contenedor en TrueNAS.

---

## 6.4 Restaurar Immich

Antes de iniciar Immich:

1. Configurar PostgreSQL.
2. Asegurar que los datos de PostgreSQL son coherentes o restaurar desde dump SQL.
3. Configurar Redis si se utiliza.
4. Configurar las rutas de la biblioteca.
5. Confirmar permisos de lectura y escritura.
6. Arrancar Immich.
7. Revisar logs.
8. Confirmar que aparecen usuarios, álbumes, activos y miniaturas.

Comprobar logs:

```bash
docker logs NOMBRE_CONTENEDOR_IMMICH --tail 200
docker logs NOMBRE_CONTENEDOR_POSTGRES --tail 200
```

No borrar el origen de Unraid aunque Immich arranque. Validar:

- Número aproximado de activos.
- Álbumes.
- Usuarios.
- Fotos y vídeos recientes.
- Acceso a originales.
- Previsualizaciones.
- Función de subida.
- Acceso desde Android.
- Acceso desde el proxy inverso.

---

# Fase 7: validación de TrueNAS

## 7.1 Validar almacenamiento ZFS

Comprobar estado de pools:

```bash
zpool status
```

El estado esperado es:

```text
state: ONLINE
```

Comprobar datasets:

```bash
zfs list
```

Comprobar capacidad:

```bash
zpool list
df -h
```

Ejecutar scrub después de que la migración esté terminada:

```bash
zpool scrub POOL-MULTIMEDIA
zpool scrub POOL-RAPIDO
zpool scrub POOL-BACKUP
```

Consultar estado:

```bash
zpool status
```

> Un scrub verifica la integridad de los datos almacenados en ZFS, pero no sustituye un backup. En un pool de un único disco, ZFS puede detectar corrupción mediante checksums, pero no puede repararla sin una copia redundante.

---

## 7.2 Validar aplicaciones

Comprobar como mínimo:

- Nextcloud inicia correctamente.
- Usuarios pueden iniciar sesión.
- Archivos antiguos abren correctamente.
- Se pueden subir nuevos archivos.
- El cliente Android sincroniza.
- Immich muestra fotos y vídeos.
- Immich permite abrir originales.
- Immich permite subir una imagen de prueba.
- Plex/Jellyfin detecta las bibliotecas.
- Reproducción de un vídeo local y remota.
- Proxy inverso funciona.
- DNS, TLS y VPN funcionan si se utilizan.

---

## 7.3 Validar backups

No considerar terminado el proceso hasta probar una restauración.

Crear un archivo de prueba:

```bash
echo "Prueba de backup TrueNAS" > /mnt/POOL-RAPIDO/appdata/backup-test.txt
```

Ejecutar una tarea de backup.

Restaurar el archivo en una ruta temporal.

Comprobar:

```bash
cat /ruta/restauracion/backup-test.txt
```

Si se usa Borg:

```bash
borg list REPOSITORIO
borg extract REPOSITORIO::NOMBRE_ARCHIVO ruta/del/archivo
```

> Debe probarse una restauración real, no solo comprobar que el backup aparece como “correcto” en el panel.

---

# Fase 8: sustituir NVMe temporal de 250 GB por NVMe de 1 TB

## 8.1 Requisitos previos

No sustituir el NVMe hasta completar:

- Migración de datos.
- Arranque de aplicaciones.
- Verificación de Nextcloud.
- Verificación de Immich.
- Verificación de multimedia.
- Verificación de backups.
- Scrub inicial de los pools.
- Revisión de logs sin errores críticos.

Además, debe existir otra copia válida de los datos importantes.

---

## 8.2 Método recomendado: recrear el pool rápido

Dado que `POOL-RAPIDO` es un pool de un solo disco temporal de 250 GB, el método más claro y controlado suele ser:

1. Copiar los datos de `POOL-RAPIDO` temporalmente a otro pool con espacio suficiente.
2. Exportar o destruir `POOL-RAPIDO`.
3. Apagar TrueNAS.
4. Retirar el NVMe de 250 GB.
5. Instalar internamente el NVMe de 1 TB.
6. Arrancar TrueNAS.
7. Crear un nuevo `POOL-RAPIDO` en el NVMe de 1 TB.
8. Crear los mismos datasets.
9. Copiar o restaurar los datos.
10. Ajustar rutas y arrancar aplicaciones.

Ejemplo de copia temporal si hay espacio disponible:

```bash
rsync -aHAX \
  --numeric-ids \
  --info=progress2 \
  /mnt/POOL-RAPIDO/ \
  /mnt/POOL-MULTIMEDIA/migracion-pool-rapido/
```

Verificar:

```bash
rsync -aHAXn \
  --numeric-ids \
  --itemize-changes \
  /mnt/POOL-RAPIDO/ \
  /mnt/POOL-MULTIMEDIA/migracion-pool-rapido/
```

> No ejecutar la destrucción del pool hasta que la copia se haya comprobado.

---

## 8.3 Alternativa: reemplazar el disco del pool

También es posible usar la función de reemplazo de dispositivo de TrueNAS para sustituir el NVMe de 250 GB por el NVMe de 1 TB.

Sin embargo, para un pool de un solo disco y una migración inicial, recrear el pool puede resultar más claro, especialmente si se van a reorganizar datasets, permisos, snapshots o rutas.

La decisión depende de:

- Espacio temporal disponible.
- Complejidad de aplicaciones ya configuradas.
- Necesidad de conservar snapshots del NVMe temporal.
- Comodidad administrando operaciones ZFS.
- Estado de la configuración en el momento del cambio.

---

# Fase 9: política de backup posterior

## 9.1 Qué respaldar

Prioridad alta:

```text
Configuración de TrueNAS
Docker Compose / ficheros de Apps
Variables .env
Configuración de proxy inverso
Certificados y claves
Configuración DNS
Configuración VPN
Exports SQL de MariaDB/PostgreSQL
Appdata
Documentos personales
Fotos y vídeos irremplazables
Datos de Nextcloud
Biblioteca de Immich
```

Prioridad media:

```text
Multimedia descargable
Metadatos de Plex/Jellyfin
Configuraciones de clientes
Scripts y automatizaciones
```

---

## 9.2 Regla 3-2-1

Aplicar el principio 3-2-1:

- Tres copias de los datos.
- En dos tipos de almacenamiento distintos.
- Una copia fuera del NAS o fuera de la vivienda.

Ejemplo:

| Copia | Ubicación | Tipo |
|---|---|---|
| Producción | Pools TrueNAS | ZFS local |
| Backup local | `POOL-BACKUP` | HDD interno independiente |
| Backup externo | Otro NAS, disco USB rotativo, VPS/S3/cloud | Fuera del pool principal |

> Un backup en otro dataset del mismo disco no protege frente a fallo físico del disco. Un backup en el mismo NAS tampoco protege frente a robo, incendio, sobretensión grave o error administrativo amplio.

---

## 9.3 Borg después de la migración

Borg/Borgmatic es especialmente recomendable para:

- Configuraciones.
- Bases de datos exportadas.
- `appdata`.
- Documentos.
- Fotos personales.
- Configuraciones de servicios.
- Datos pequeños o medianos que cambian con frecuencia.

No necesariamente es la mejor herramienta para duplicar una biblioteca multimedia grande y fácilmente recuperable. En ese caso puede tener más sentido:

- `rsync` a otro NAS.
- Replicación ZFS a otro servidor TrueNAS.
- Copia a discos externos rotativos.
- Copia cloud selectiva solo para contenido irremplazable.

---

# Checklist final de migración

## Antes de desmontar Unraid

- [ ] Los discos de Unraid se han revisado.
- [ ] No hay errores SMART críticos.
- [ ] Se han guardado `docker-compose.yml`, `.env` y configuraciones.
- [ ] Se han anotado UID/GID, rutas y puertos.
- [ ] Se han creado dumps SQL de MariaDB/PostgreSQL.
- [ ] Se ha confirmado dónde están los datos de Nextcloud e Immich.
- [ ] Se ha revisado el estado de Borg/Borgmatic.
- [ ] Existen copias adicionales de los datos irremplazables.

## Durante la migración

- [ ] TrueNAS está instalado solo en el SSD de 120 GB.
- [ ] Los pools ZFS se han creado en discos correctos.
- [ ] Los discos XFS se han montado en modo solo lectura.
- [ ] Se ha confirmado modelo, tamaño y serie antes de usar `/dev/sdX`.
- [ ] Se ha ejecutado `rsync --dry-run`.
- [ ] La primera copia se realizó sin `--delete`.
- [ ] Las aplicaciones de Unraid se detuvieron antes de la copia final.
- [ ] Se han hecho dumps finales de las bases de datos.
- [ ] La sincronización final se realizó con `--delete` solo después de revisar el dry-run.
- [ ] Se verificaron diferencias finales con `rsync -n`.

## Antes de reutilizar discos de Unraid

- [ ] Los pools ZFS están `ONLINE`.
- [ ] Se ha ejecutado al menos un scrub.
- [ ] Nextcloud funciona correctamente.
- [ ] Immich funciona correctamente.
- [ ] Se verificaron fotos, vídeos y archivos originales.
- [ ] Plex/Jellyfin funciona, si se utiliza.
- [ ] Proxy inverso, DNS, TLS y VPN funcionan, si se utilizan.
- [ ] Existe un backup nuevo probado.
- [ ] Se ha probado una restauración real.
- [ ] Los discos originales de Unraid siguen intactos como rollback.

## Después de validar TrueNAS

- [ ] Se ha decidido si recrear o reemplazar `POOL-RAPIDO`.
- [ ] El NVMe de 1 TB se ha instalado internamente.
- [ ] Se ha creado/restaurado el nuevo pool rápido.
- [ ] Las aplicaciones se han probado nuevamente.
- [ ] Se han configurado snapshots ZFS.
- [ ] Se ha configurado una política de backup 3-2-1.
- [ ] Solo entonces se reutilizan o se borran los discos antiguos de Unraid.

---

# Comandos de consulta rápida

## Identificar discos

```bash
lsblk -o NAME,SIZE,FSTYPE,LABEL,MODEL,SERIAL,MOUNTPOINTS
blkid
```

## Ver montajes

```bash
findmnt
mount | column -t
```

## Ver pools ZFS

```bash
zpool status
zpool list
zfs list
```

## Simulación rsync

```bash
rsync -aHAXn --numeric-ids --itemize-changes ORIGEN/ DESTINO/
```

## Copia rsync reanudable

```bash
rsync -aHAX \
  --numeric-ids \
  --info=progress2 \
  --partial \
  --partial-dir=.rsync-partial \
  ORIGEN/ DESTINO/
```

## Sincronización final con borrado controlado

```bash
rsync -aHAXn \
  --numeric-ids \
  --delete \
  --itemize-changes \
  ORIGEN/ DESTINO/
```

```bash
rsync -aHAX \
  --numeric-ids \
  --delete \
  --info=progress2 \
  ORIGEN/ DESTINO/
```

## Scrub ZFS

```bash
zpool scrub POOL-MULTIMEDIA
zpool scrub POOL-RAPIDO
zpool scrub POOL-BACKUP
zpool status
```