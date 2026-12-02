# A1.5 · Poner el tablón en producción (pro.grupo6)

Máquinas:
- **dev** → `192.168.195.6` (se construye el artefacto aquí)
- **pro** → `192.168.195.16` (se despliega aquí)

> Sustituye `192.168.195.16` por el dominio del grupo si lo tenéis configurado.

---

## 1. Preparar `pro`: Node, PostgreSQL y base de datos

En **pro** (por SSH):

```bash
sudo apt-get update
sudo apt-get install -y nodejs npm postgresql
```

Crear el rol y la base de datos (el `init.sql` no viaja en el artefacto, se carga aparte).
El `init.sql` se copia desde dev — ver el paso 3; o clónalo suelto. Con el fichero ya en `/tmp/init.sql`:

```bash
sudo -u postgres psql -c "CREATE USER tablon WITH PASSWORD 'tablon';"
sudo -u postgres createdb tablon --owner=tablon
# Importante: cargar el init.sql COMO tablon, para que la tabla sea suya.
# Si lo cargas con 'sudo -u postgres', la tabla queda en manos de postgres y
# la API (que entra como tablon) recibira "permiso denegado".
PGPASSWORD=tablon psql -h localhost -U tablon -d tablon -f /tmp/init.sql
```

Comprobar que se cargaron los 3 avisos de ejemplo:

```bash
PGPASSWORD=tablon psql -h localhost -U tablon -d tablon -c "SELECT id, titulo FROM avisos;"
```

> Nota: este `tablon` es un **rol de PostgreSQL**, distinto del usuario de sistema
> `tablon` creado en la A1.4.

---

## 2. Construir el artefacto en `dev`

En **dev**, dentro del repo del proyecto (`~/tablon-avisos`):

```bash
cd ~/tablon-avisos

# Version que lleva el nombre del .tgz (sale del package.json: 1.0.0)
VERSION=$(node -p "require('./api/package.json').version")
echo "Version: $VERSION"

# Solo dependencias de produccion
cd api
npm install --omit=dev
cd ..

# Preparar el contenido del artefacto: SOLO api/ y web/ (no db/, no .env)
rm -rf /tmp/artefacto
mkdir -p /tmp/artefacto/tablon
cp -r api /tmp/artefacto/tablon/api
cp -r web /tmp/artefacto/tablon/web
rm -f /tmp/artefacto/tablon/api/.env   # por si existiera, el .env nunca viaja

# Empaquetar con la version en el nombre
tar -czf ~/tablon-$VERSION.tgz -C /tmp/artefacto tablon
ls -lh ~/tablon-$VERSION.tgz
```

---

## 3. Copiar a `pro` y desplegar en `/opt/tablon`

Desde **dev**, copiar el artefacto y el `init.sql` a `pro`:

```bash
scp ~/tablon-1.0.0.tgz alumno@192.168.195.16:/tmp/
scp ~/tablon-avisos/db/init.sql alumno@192.168.195.16:/tmp/init.sql
```

En **pro**, desplegar en `/opt/tablon`:

```bash
sudo tar -xzf /tmp/tablon-1.0.0.tgz -C /opt
sudo chown -R tablon:tablon /opt/tablon
ls /opt/tablon          # debe mostrar: api  web
```

Crear el fichero de entorno de producción `/opt/tablon/api/.env`:

```bash
sudo tee /opt/tablon/api/.env > /dev/null <<'EOF'
PORT=3000
ENTORNO=produccion
DB_HOST=localhost
DB_PORT=5432
DB_NAME=tablon
DB_USER=tablon
DB_PASSWORD=tablon
APP_VERSION=1.0.0
GIT_COMMIT=sin-commit
MIN_CLIENT_VERSION=0.0.0
EOF
sudo chown tablon:tablon /opt/tablon/api/.env
sudo chmod 600 /opt/tablon/api/.env
```

---

## 4. Servicio systemd `tablon-api.service`

En **pro**, crear el fichero `/etc/systemd/system/tablon-api.service` con este contenido:

```ini
[Unit]
Description=API del tablon de avisos
After=network.target postgresql.service
Wants=postgresql.service

[Service]
Type=simple
User=tablon
Group=tablon
WorkingDirectory=/opt/tablon/api
EnvironmentFile=/opt/tablon/api/.env
ExecStart=/usr/bin/node /opt/tablon/api/server.js
Restart=on-failure
RestartSec=3

[Install]
WantedBy=multi-user.target
```

> Comprueba antes la ruta de node con `which node`. Si no es `/usr/bin/node`,
> cambia la línea `ExecStart` por la ruta que te devuelva.

Habilitar y arrancar:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now tablon-api
sudo systemctl status tablon-api        # debe salir active (running)
curl localhost:3000/api/version         # entorno: produccion
```

---

## 5. Nginx: servir la web y redirigir `/api/`

En **pro**, crear `/etc/nginx/sites-available/tablon` con:

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name _;

    root /opt/tablon/web;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location /api/ {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Activarlo y quitar el sitio por defecto:

```bash
sudo ln -sf /etc/nginx/sites-available/tablon /etc/nginx/sites-enabled/tablon
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
```

---

## 6. Ajustar `web/config.js` al dominio de producción

En **pro**, editar `/opt/tablon/web/config.js` para que apunte a `pro`:

```bash
sudo tee /opt/tablon/web/config.js > /dev/null <<'EOF'
const CONFIG = {
  API_URL: 'http://192.168.195.16',
};
EOF
```

> La web llama a `http://192.168.195.16/api/...` y Nginx lo reenvía a la API.
> Si usáis un dominio del grupo, ponedlo aquí en lugar de la IP.

---

## 7. Reiniciar la máquina entera y comprobar que vuelve sola

```bash
sudo reboot
```

Todo está habilitado (`postgresql`, `tablon-api`, `nginx`), así que al volver debe
arrancar solo. Tras el reinicio, en **pro**:

```bash
systemctl is-active postgresql tablon-api nginx   # active / active / active
```

---

## 8. Comprobación final

Desde **dev** o desde el navegador del PC:

```bash
curl http://192.168.195.16/api/version
# {"version":"1.0.0","commit":"sin-commit","entorno":"produccion","minClientVersion":"0.0.0"}

curl http://192.168.195.16/api/avisos
# [ ... los 3 avisos ... ]
```

En el navegador: `http://192.168.195.16` → se ve el tablón con los avisos y, abajo
del todo, la versión `v1.0.0 · sin-commit · produccion`.

**(Aquí va la captura del tablón funcionando con la versión visible abajo.)**
