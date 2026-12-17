---
title: DNS over TLS
description: NS Over TLS con systemd-resolved y Adguard Home. Nuestro firewall online 
date: 2026-12-17 08:00:00 +0100
categories:
   - Fedora
tags:
   - Admin
weight: 1
---

AdGuard Home es una solución basada en red para bloquear anuncios y rastreadores. Instálala una sola vez en tu router para proteger todos los dispositivos de tu red doméstica; no se requiere software cliente adicional. Esto es especialmente importante para diversos dispositivos IoT que a menudo representan una amenaza para tu privacidad.  

## Configuración de DNS over TLS en Fedora

Fedora usa por defecto NetworkManager junto con systemd-resolved, así que solo tenemos que decirle a systemd-resolved qué servidores usar. No hace falta tocar nada en los ajustes de red de GNOME.

### 1. Comprobar el punto de partida

Habilitamos y arrancamos el servicio, si no lo está ya:

```bash
sudo systemctl enable --now systemd-resolved.service
```

Comprobamos que `/etc/resolv.conf` apunta al resolver local:

```bash
ls -l /etc/resolv.conf
```

Debe apuntar a `../run/systemd/resolve/stub-resolv.conf`. Si no es así, creamos el enlace:

```bash
sudo ln -sf ../run/systemd/resolve/stub-resolv.conf /etc/resolv.conf
```

### 2. Configurar los servidores

En lugar de editar el fichero principal, creamos un fichero propio en `/etc/systemd/resolved.conf.d/`. El directorio puede no existir, y el nombre del fichero **tiene que terminar en `.conf`**:

```bash
sudo mkdir -p /etc/systemd/resolved.conf.d
sudo nano /etc/systemd/resolved.conf.d/10-adguard.conf
```

Copiamos la configuración que aparece en nuestro panel de adguard para systemd-resolved y **añadimos la línea `Domains=~.`**:

```ini
[Resolve]
DNS=45.90.28.0#AAAAAA.dns.midominio-adguard.com
DNS=2a07:a8c0::#AAAAAA.dns.midominio-adguard.com
DNS=45.90.30.0#AAAAAA.dns.midominio-adguard.com
DNS=2a07:a8c1::#AAAAAA.dns.midominio-adguard.com
DNSOverTLS=yes
Domains=~.
```

Hay que sustituir `AAAAAA` por el identificador de nuestro perfil.

`Domains=~.` es la línea importante: indica que estos servidores son los preferentes para todos los dominios. Sin ella, se pueden seguir usando los DNS que entrega el router por DHCP.

Si preferimos Quad9 en lugar de adguard:

```ini
[Resolve]
DNS=9.9.9.9#dns.quad9.net 149.112.112.112#dns.quad9.net
DNS=2620:fe::fe#dns.quad9.net 2620:fe::9#dns.quad9.net
DNSOverTLS=yes
Domains=~.
```

### 3. Aplicar los cambios

```bash
sudo systemctl restart systemd-resolved.service
sudo systemctl restart NetworkManager.service
```

### 4. Verificar

```bash
resolvectl status
```

En la sección `Global` deben aparecer `+DNSOverTLS`, nuestros servidores y el dominio `~.`.

```bash
resolvectl query fedoraproject.org
curl -sL https://test.adguard.io
```

El primer comando debe indicar que los datos se obtuvieron por un transporte cifrado (`encrypted transport: yes`). El segundo debe devolver `"status": "ok"` y `"protocol": "DOT"`.

![dns-systemd.png](dns-systemd.png)

## Problemas habituales

### La configuración no se aplica

Podemos ver qué ficheros está leyendo systemd-resolved y en qué orden:

```bash
systemd-analyze cat-config systemd/resolved.conf
```

Para depurar, activamos temporalmente los logs detallados:

```bash
sudo resolvectl log-level debug
journalctl -u systemd-resolved -f
```

Al terminar, volvemos al nivel normal:

```bash
sudo resolvectl log-level info
```

### Tailscale

En mi caso, el portátil resolvía con el perfil de adguard configurado en el panel de Tailscale en lugar del configurado en el equipo. Ocurre cuando en Tailscale está activado **Override DNS servers**: la interfaz `tailscale0` también reclama todos los dominios.

Hay varias soluciones:

- Desactivar **Override DNS servers** en el panel de Tailscale (afecta a toda la tailnet).
- Ignorar el DNS de Tailscale solo en este equipo. Se pierde la resolución de nombres de MagicDNS, pero se puede seguir accediendo por IP:

```bash
sudo tailscale set --accept-dns=false
```

- Usar el mismo perfil de adguard en Tailscale y en el equipo.

### Navegadores

Si el navegador tiene activado su propio DNS seguro (DNS over HTTPS), se salta esta configuración. Conviene desactivarlo en los ajustes de Firefox o Chrome.

### Wifis con portal cautivo

Con `DNSOverTLS=yes` no hay vuelta atrás a DNS sin cifrar, así que en hoteles o aeropuertos puede que no cargue la página de acceso o que la red bloquee el puerto 853. Para desactivarlo temporalmente:

```bash
sudo mv /etc/systemd/resolved.conf.d/10-adguard.conf{,.off}
sudo systemctl restart systemd-resolved.service
```

Para reactivarlo:

```bash
sudo mv /etc/systemd/resolved.conf.d/10-adguard.conf{.off,}
sudo systemctl restart systemd-resolved.service
```

---

Fuentes:
- [Adguard Home](https://adguard.com/en/adguard-home/overview.html)
- [resolved.conf(5)](https://www.freedesktop.org/software/systemd/man/latest/resolved.conf.html)
- [systemd-resolved en la ArchWiki](https://wiki.archlinux.org/title/Systemd-resolved)
- [Tailscale: Linux DNS](https://tailscale.com/docs/reference/linux-dns)