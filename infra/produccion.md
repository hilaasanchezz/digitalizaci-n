# A1.4 · Endurecer la máquina de producción (pro.grupo6)

Máquina: **pro** · IP `192.168.195.16` · usuario `alumno`.
Sobre `pro`, **sin instalar todavía la aplicación**.

## 1. Usuario de servicio `tablon`

Usuario de sistema, sin carpeta personal y sin intérprete de órdenes (no puede iniciar sesión):

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin tablon
```

Comprobar que existe y que no tiene shell de login:

```bash
getent passwd tablon
# tablon:x:988:988::/home/tablon:/usr/sbin/nologin
```

(UID 988: por debajo de 1000, por tanto usuario de sistema.)

Comprobar que no se puede iniciar sesión con él:

```bash
sudo su - tablon
# This account is currently not available.
```

## 2. Carpeta /opt/tablon

Con el usuario `tablon` como propietario:

```bash
sudo mkdir -p /opt/tablon
sudo chown tablon:tablon /opt/tablon
ls -ld /opt/tablon
# drwxr-xr-x 2 tablon tablon 4096 dic  2 16:12 /opt/tablon
```

## 3. Cortafuegos (ufw)

`ufw` no viene instalado de serie:

```bash
sudo apt-get update
sudo apt-get install -y ufw
```

Denegar todo lo entrante salvo 22, 80 y 443:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
```

Salida de `sudo ufw status verbose`:

```
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    Anywhere
80/tcp                     ALLOW IN    Anywhere
443/tcp                    ALLOW IN    Anywhere
22/tcp (v6)                ALLOW IN    Anywhere (v6)
80/tcp (v6)                ALLOW IN    Anywhere (v6)
443/tcp (v6)               ALLOW IN    Anywhere (v6)
```

## 4. Nginx con página de prueba (puerto 80)

```bash
sudo apt-get install -y nginx
sudo systemctl enable --now nginx
```

Comprobación desde `dev` (el puerto 80 responde con la página de prueba de Nginx):

```bash
curl http://192.168.195.16
```

```html
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
...
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>
...
</html>
```

## 5. El puerto 3000 de producción no responde

La API aún no está instalada (llega en la A5), así que el puerto 3000 debe estar cerrado. Desde `dev`:

```bash
curl --max-time 3 http://192.168.195.16:3000/api/version
```

```
curl: (28) Connection timed out after 3002 milliseconds
```

El `timeout` (error 28) confirma que el cortafuegos descarta el tráfico al 3000: no hay respuesta.

## Resumen de puertos

| Puerto | Qué hay | Desde fuera | Cómo se demuestra |
|---|---|---|---|
| 22 | SSH | Sí | Entras por SSH |
| 80 | Nginx (página de prueba) | Sí | `curl http://192.168.195.16` desde dev |
| 443 | Reservado, sin certificado todavía | Abierto, sin servicio | `ufw status verbose` |
| 3000 | La API (a partir de la A5) | No | `curl --max-time 3` desde dev: timeout |
