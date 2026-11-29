---
title: Snapper en Fedora 45
description: Configuración y restauración de snapper en Fedora 45
date: 2026-11-29 07:00:00+02:00
draft: false
categories:
   - Fedora
tags:
   - Admin
weight: 1
---

# Snapper en Fedora 45 (btrfs sobre LUKS)

Guía de configuración de snapper en una instalación por defecto de Fedora 45 con disco cifrado, con integración en dnf5 y procedimiento de restauración desde live USB.

> **Resumen:** snapper funciona bien en Fedora para *crear* snapshots, pero `snapper rollback` no encaja con el layout de Fedora. Para volver a un estado anterior, lo fiable es **restaurar manualmente desde un live USB** (sección 8). Para recuperar ficheros sueltos, basta con copiarlos desde el snapshot (sección 9).

> **Estado de esta guía:** la instalación, las configs, los timers y la integración con dnf5 se han probado en una máquina de pruebas con Fedora 45. Es vital que el procedimiento de restauración desde live USB (sección 8) **sea ensayado por el usuario**: haz test en una máquina de pruebas antes de necesitarlo de verdad. No me hago responsable de ningún desastre.

---

## 1. Layout de disco

La instalación por defecto de Fedora crea **un único sistema de archivos btrfs dentro de LUKS**, con subvolúmenes de primer nivel. No son dos volúmenes btrfs independientes.

Comprobación:

```bash
findmnt -t btrfs
sudo btrfs subvolume list /
```

Salida esperada:

```
ID 256 gen ... top level 5 path home
ID 257 gen ... top level 5 path root
ID 258 gen ... top level 257 path var/lib/machines
```

| Subvolumen | Montado en | Notas |
|---|---|---|
| `root` (ID 257) | `/` | Primer nivel, **sin `@`** |
| `home` (ID 256) | `/home` | Primer nivel |
| `var/lib/machines` (ID 258) | `/var/lib/machines` | Anidado en `root`; es de systemd-nspawn, no tocar |

Fuera de btrfs quedan `/boot` (ext4) y `/boot/efi` (vfat). **Los snapshots no los incluyen.**

---

## 2. Instalación y configuración inicial

```bash
sudo dnf install snapper
sudo snapper -c root create-config /
sudo snapper -c home create-config /home
```

Esto crea un subvolumen `.snapshots` **anidado** dentro de cada subvolumen (`/.snapshots` y `/home/.snapshots`). Los snapshots de `/` no incluyen los de `/home`, ni el propio `.snapshots` (btrfs no hace snapshots recursivos de subvolúmenes anidados, así que no hay bucle).

SELinux está activo en Fedora. Si ves denegaciones relacionadas con `.snapshots`:

```bash
sudo restorecon -R /.snapshots /home/.snapshots
```

---

## 3. Retención

Edita `/etc/snapper/configs/root` y `/etc/snapper/configs/home`. Valores de ejemplo para `root`:

```
TIMELINE_CREATE="yes"
TIMELINE_LIMIT_HOURLY="5"
TIMELINE_LIMIT_DAILY="7"
TIMELINE_LIMIT_WEEKLY="2"
TIMELINE_LIMIT_MONTHLY="1"
TIMELINE_LIMIT_YEARLY="0"

NUMBER_CLEANUP="yes"
NUMBER_LIMIT="10"
NUMBER_LIMIT_IMPORTANT="10"
```

- `TIMELINE_*` controla los snapshots periódicos.
- `NUMBER_*` controla los pares pre/post de dnf (cleanup `number`).
- Para `home` puedes ser más agresivo o poner `TIMELINE_CREATE="no"` si te basta con snapshots manuales.

### Listar sin sudo (opcional)

En cada config:

```
ALLOW_USERS="tu_usuario"
SYNC_ACL="yes"
```

Para crear snapshots o revertir seguirás necesitando `sudo`.

---

## 4. Timers

```bash
sudo systemctl enable --now snapper-timeline.timer snapper-cleanup.timer
```

Comprobar:

```bash
systemctl list-timers | grep snapper
```

---

## 5. Integración con dnf5 (snapshots pre/post)

En dnf5 el plugin antiguo `python3-dnf-plugin-snapper` **no sirve**. Se usa el plugin *actions* de libdnf5:

```bash
sudo dnf install libdnf5-plugin-actions
sudo nano /etc/dnf/libdnf5-plugins/actions.d/snapper.actions
```

Contenido (solo `root`: dnf no modifica `/home`, así que snapshotearlo en cada transacción solo ensucia la lista):

```
# Descripción del snapshot: el comando dnf que lo lanzó
pre_transaction::::/usr/bin/sh -c echo\ "tmp.cmd=$(ps\ -o\ command\ --no-headers\ -p\ '${pid}')"

# Snapshot PRE de root; guarda su número en una variable
pre_transaction::::/usr/bin/sh -c echo\ "tmp.snapper_pre_root=$(snapper\ -c\ root\ create\ -t\ pre\ -p\ -d\ '${tmp.cmd}'\ --cleanup-algorithm\ number)"

# Snapshot POST de root, enlazado al PRE (solo si el PRE existe)
post_transaction::::/usr/bin/sh -c [\ -n\ "${tmp.snapper_pre_root}"\ ]\ &&\ snapper\ -c\ root\ create\ -t\ post\ --pre-number\ "${tmp.snapper_pre_root}"\ -d\ "${tmp.cmd}"\ --cleanup-algorithm\ number
```

Los backslashes son obligatorios: el formato separa los argumentos por espacios sin escapar.

### Verificación

```bash
sudo dnf install htop
sudo snapper -c root list
sudo snapper -c root status N..M      # N y M = números del par pre/post
```

Resultado esperado: un par `pre`/`post` con la descripción `dnf install htop` y cleanup `number`.

Si no aparece, revisa `journalctl -b | grep -i snapper` y que el plugin esté activo (`enabled=1` en `/etc/dnf/libdnf5-plugins/actions.conf`).

---

## 6. Snapshot de referencia

Antes de empezar a trastear, crea un punto de partida que no se borre solo (sin cleanup):

```bash
sudo snapper -c root create -d "base limpia"
```

---

## 7. Limitaciones y cosas a tener en cuenta

- **`/boot` queda fuera de los snapshots.** Si restauras un snapshot anterior a una actualización de kernel, `/usr/lib/modules` (restaurado) no coincide con los kernels e initramfs de `/boot` (más nuevos). Ver sección 8.5.
- **Los logs se revierten.** `/var/log` está dentro de `root`, así que un `undochange` o una restauración completa devuelve también los logs a su estado anterior. Si te molesta, la solución sería mover `/var/log` a un subvolumen propio.
- **`/` y `/home` comparten pool.** `df` mostrará el mismo espacio libre para ambos. Es lo esperable.
- **Flatpak no pasa por dnf**: no genera pares pre/post. Sus datos del sistema (`/var/lib/flatpak`) caen en `root`, así que los snapshots periódicos sí los incluyen; los de usuario (`~/.var/app`) caen en `home`.
- **Actualizaciones offline (GNOME Software / PackageKit):** se aplican durante el arranque. No está verificado que el plugin *actions* dispare ahí los snapshots. Si usas GNOME Software para actualizar, comprueba con `snapper -c root list` que se creó el par; si no, actualiza siempre con `sudo dnf upgrade`.
- **Aviso "A pending offline transaction ... will be invalidated"** al usar dnf: viene de GNOME Software, que tiene una actualización descargada y programada. Es inofensivo. Se evita desactivando las descargas automáticas de actualizaciones en GNOME Software.

---

## 8. Restauración desde live USB

### 8.0 Por qué no `snapper rollback`

`snapper rollback` (y herramientas externas como `snapper-rollback`) asumen el layout de openSUSE o de Arch: un subvolumen `@` como raíz, un subvolumen por defecto cambiable con `btrfs subvolume set-default`, y `.snapshots` fuera del subvolumen raíz. En Fedora:

- `root` es un subvolumen de primer nivel **sin `@`**.
- Fedora monta con `subvol=root` explícito (en `fstab` y en `rootflags` del kernel), así que cambiar el subvolumen por defecto no tiene efecto.
- `.snapshots` está anidado dentro de `root`.

El resultado es que el rollback automático no funciona de forma fiable. El procedimiento manual de abajo es más simple y predecible.

**Idea:** mover el `root` actual a un lado y crear uno nuevo, escribible, como snapshot del snapshot deseado, **llamándolo `root`** para que `fstab` y el arranque sigan funcionando sin tocarlos.

### 8.1 Arrancar y desbloquear

1. Arranca desde un live USB de Fedora (modo "Try").
2. Abre una terminal e identifica la partición cifrada:

```bash
lsblk -f
```

Busca la que tenga `crypto_LUKS` (por ejemplo `nvme0n1p3` o `sda3`). Desbloquéala:

```bash
sudo cryptsetup open /dev/XXXX cryptroot
```

### 8.2 Montar el nivel superior de btrfs

```bash
sudo mount -o subvolid=5 /dev/mapper/cryptroot /mnt
ls /mnt
```

Deberías ver `root` y `home`. Importante: monta con `subvolid=5` para ver el árbol completo, no solo el subvolumen `root`.

### 8.3 Elegir el snapshot

Los snapshots de `root` están en `/mnt/root/.snapshots/N/snapshot`. Cada uno tiene un `info.xml` con la fecha y la descripción:

```bash
ls /mnt/root/.snapshots/
sudo cat /mnt/root/.snapshots/N/info.xml
```

Para deshacer una actualización de dnf, elige el snapshot **`pre`** de esa transacción. Para volver a la referencia, el de "base limpia".

### 8.4 Sustituir `root`

Sustituye `N` por el número elegido:

```bash
# 1. Apartar el root actual (arrastra su .snapshots anidado)
sudo mv /mnt/root /mnt/root.broken

# 2. Crear el nuevo root como snapshot escribible del snapshot elegido
sudo btrfs subvolume snapshot /mnt/root.broken/.snapshots/N/snapshot /mnt/root

# 3. Recuperar el historial de snapshots en el nuevo root
sudo rmdir /mnt/root/.snapshots
sudo mv /mnt/root.broken/.snapshots /mnt/root/.snapshots
```

Notas:

- El paso 3 conserva todos los snapshots. El nuevo `root` trae un directorio `.snapshots` vacío (btrfs no incluye subvolúmenes anidados en un snapshot), que se sustituye por el subvolumen real. Si el `mv` fallase, los snapshots siguen a salvo en `root.broken/.snapshots`; puedes dejarlos ahí y recrear la config de snapper tras arrancar.
- Los atributos extendidos, incluidas las etiquetas SELinux, se conservan en el snapshot. Normalmente no hace falta reetiquetar. Si tras arrancar ves denegaciones masivas de SELinux, crea `/mnt/root/.autorelabel` y reinicia (tarda).
- No hace falta tocar `/etc/fstab`: sigue apuntando a `subvol=root`.

### 8.5 Kernel y `/boot`

`/boot` no se ha revertido. Si el snapshot restaurado es anterior a una actualización de kernel:

- En el GRUB, elige un kernel **antiguo** de la lista (el que corresponda al sistema restaurado). Sus módulos están en el `/usr/lib/modules` restaurado.
- Una vez dentro, ejecuta `sudo dnf upgrade`. Reinstalará el kernel nuevo con módulos y entradas de arranque coherentes.

Si el snapshot es posterior al último cambio de kernel, no hay desfase.

### 8.6 Cerrar y reiniciar

```bash
sudo umount /mnt
sudo cryptsetup close cryptroot
reboot
```

### 8.7 Comprobar y limpiar

Tras arrancar:

```bash
findmnt -t btrfs
sudo snapper -c root list
```

Si todo va bien y ya no necesitas el estado anterior, borra el `root` apartado (monta de nuevo el nivel superior):

```bash
sudo mount -o subvolid=5 /dev/mapper/luks-XXXX /mnt   # nombre en: lsblk
sudo btrfs subvolume delete --recursive /mnt/root.broken
sudo umount /mnt
```

No lo borres hasta haber comprobado que el sistema restaurado funciona.

### 8.8 Restaurar también `home`

Normalmente no hace falta: dnf no toca `/home`. Si lo necesitas, el procedimiento es idéntico con `home` en lugar de `root` (`/mnt/home/.snapshots/N/snapshot`). Casi siempre es mejor restaurar solo los ficheros que necesites (sección 9).

---

## 9. Recuperar ficheros sueltos (sin live USB)

Desde el sistema en marcha, copia directamente desde el snapshot:

```bash
sudo cp -a /.snapshots/N/snapshot/etc/fichero /etc/fichero
sudo cp -a /home/.snapshots/N/snapshot/usuario/documento ~/documento
```

O con snapper, para revertir solo un fichero entre un snapshot y el estado actual (0 = estado actual):

```bash
sudo snapper -c root undochange N..0 /etc/fichero
```

Para revertir todos los cambios entre dos snapshots (por ejemplo, una instalación de dnf):

```bash
sudo snapper -c root undochange N..M
```

`undochange` deshace los ficheros, pero **no es un rollback completo del subvolumen** y también revierte logs. Es útil para deshacer una instalación concreta; para un desastre, usa la sección 8.

---

## 10. Comandos útiles

```bash
sudo snapper -c root list                      # listar snapshots
sudo snapper -c root create -d "descripción"   # snapshot manual
sudo snapper -c root delete N                  # borrar uno
sudo snapper -c root status N..M               # ficheros cambiados entre dos snapshots
sudo snapper -c root diff N..M /ruta           # diff de un fichero
sudo snapper -c root cleanup number            # forzar limpieza de pre/post
sudo snapper -c root cleanup timeline          # forzar limpieza del timeline
sudo btrfs filesystem usage /                  # espacio real usado
```

---

## 11. Checklist rápido

- [ ] `snapper` instalado y configs `root` y `home` creadas
- [ ] Retención ajustada en `/etc/snapper/configs/*`
- [ ] Timers `snapper-timeline` y `snapper-cleanup` activos
- [ ] `libdnf5-plugin-actions` instalado y `snapper.actions` creado
- [ ] Probado: `sudo dnf install <paquete>` genera par pre/post
- [ ] Snapshot "base limpia" creado
- [ ] Procedimiento de la sección 8 ensayado una vez en una máquina de pruebas