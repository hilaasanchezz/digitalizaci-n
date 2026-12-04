# A1.6 · Medir el corte de servicio

Despliegue **manual** del tablón sobre `pro` (192.168.195.16), midiendo el corte
de servicio con un testigo que consulta `/api/version` una vez por segundo.

El testigo (desde `dev`):

```bash
while true; do
  echo "$(date +%T) $(curl -s -o /dev/null -w '%{http_code}' http://192.168.195.16/api/version)"
  sleep 1
done | tee testigo.txt
```

Segundos sin servicio = líneas cuyo código HTTP no es `200`:

```bash
grep -vc ' 200$' testigo.txt
```

## Mediciones

| Operación | Duración de la operación | Segundos sin servicio |
|---|---|---|
| Desplegar 1.1.0 (1ª vez) | ≈0,30 s | 1 s |
| Rollback a 1.0.0 | 0,323 s | 1 s |
| Desplegar 1.1.0 (2ª vez) | 0,284 s | 1 s |

> La "duración de la operación" es solo del bloque de comandos (`tar` + `chown` +
> `sed` + `systemctl restart`), medida con `time`. Hecho **a mano de principio a
> fin** (copiar el artefacto, conectarse por SSH, teclear, verificar), cada
> despliegue lleva **varios minutos**. Ese es el número que se compara en la UD4
> con el despliegue automatizado.

**Corte de servicio: ~1 segundo por despliegue**, el que tarda `systemctl restart`
en parar la API y volver a levantarla. Durante ese segundo Nginx no tiene la API
detrás y responde `502`.

## Problemas encontrados al desplegar a mano

1. **`config.js` pisa la configuración de producción.** El artefacto puede
   arrastrar ficheros específicos del entorno. El `.tgz` de la 1.0.0 (hecho antes
   de aprender a excluirlo) llevaba un `web/config.js` apuntando a `localhost:3000`;
   al extraerlo sobrescribía el de producción y la web dejaba de conectar. Hubo que
   extraer con `--exclude='tablon/web/config.js'`.

2. **La versión no cambia sola al hacer rollback.** `APP_VERSION` vive en el `.env`,
   que **no viaja** en el artefacto. Al volver a la 1.0.0 había que bajarlo a mano;
   si no, `/api/version` seguía anunciando `1.1.0` con el código viejo.

3. **Cada `systemctl restart` corta el servicio ~1 s.** No hay despliegue sin
   caída: todos los despliegues y el rollback dieron 1 segundo de `502`.

4. **Un `200` no garantiza que sea la versión correcta.** El testigo solo ve
   códigos HTTP. Tras cada despliegue hubo que verificar aparte `entorno` y
   `version` en `/api/version` y abrir el tablón en el navegador.

5. **Verificar justo tras el restart da falso negativo.** Un `curl` lanzado medio
   segundo después del `restart` devuelve `502` aunque el despliegue sea correcto,
   porque la API tarda ~1-2 s en levantar y conectar con la BD. Hay que esperar.

6. **Muchos pasos manuales entre dos máquinas, propensos a error.** Copiar el
   artefacto a la máquina equivocada, `scp` con sintaxis de PowerShell dentro de
   bash, saltar de una VM a otra por SSH sin clave autorizada, el teclado de la
   consola noVNC, o el pegado que mete caracteres raros en la terminal: todo suma
   riesgo en un despliegue a mano.

7. **Propiedad de la tabla en la base de datos.** Cargar el `init.sql` con el
   usuario equivocado (`postgres` en vez de `tablon`) deja la tabla sin permisos
   para la aplicación, que entra como `tablon`.

## Conclusión

El despliegue a mano **siempre corta el servicio** (~1 s aquí, y más cuanto más
grande sea el arranque) y depende de que la persona recuerde cada paso manual
(exclusiones, `.env`, verificación). En la UD4 se repetirá esta misma medición con
despliegue automatizado para comparar.
