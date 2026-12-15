# Copiar la base de Azure a local 3

Trae una copia de la base de producción (Azure) y reemplaza con ella la base `postgres` de local 3 (`127.0.0.1:5434`, contenedor `locar3`).

- **Azure solo se lee.** Ningún paso escribe en producción.
- **La base local anterior no se borra.** Queda con otro nombre, por si hay que volver.
- **Tiempo real (15/12/2026):** 4 min 30 s la descarga y 31 s la restauración. El archivo pesó 224 MB y la base, 2 GB.

## La idea

1. `pg_dump` saca el respaldo de Azure a un archivo.
2. `pg_restore` lo carga en una base **nueva**, `postgres_nueva`.
3. Se compara la nueva con Azure.
4. Se intercambian los nombres: `postgres` pasa a ser la vieja guardada y `postgres_nueva` pasa a ser `postgres`.

Si algo falla antes del paso 4, la base que usa el ERP sigue intacta.

## 1. Guardar las conexiones (una sola vez)

Crea el archivo `~/.pg_service.conf`:

```bash
nano ~/.pg_service.conf
```

Pega esto y completa el host y las contraseñas con los valores de `.env.local`:

```ini
[azure]
host=HOST_DE_AZURE
port=5432
dbname=postgres
user=admin_erp
password=CONTRASEÑA_DE_AZURE
sslmode=require

[local3]
host=127.0.0.1
port=5434
dbname=postgres
user=admin_erp
password=CONTRASEÑA_DE_LOCAL_3
```

Protégelo para que solo lo lea tu usuario:

```bash
chmod 600 ~/.pg_service.conf
```

Desde aquí, `service=azure` y `service=local3` reemplazan al host, el puerto, el usuario y la contraseña. No subas ese archivo a ningún repositorio.

## 2. Comprobar que todo responde

Si `locar3` está apagado, enciéndelo:

```bash
docker start locar3
```

Prueba las dos conexiones:

```bash
pg_dump --version
psql -X -d "service=azure" -c "select version()"
psql -X -d "service=local3" -c "select version()"
```

`pg_dump` debe ser de la misma versión que Azure o de una mayor. Hoy todo es 18.6.

## 3. Sacar el respaldo de Azure

Usa la misma terminal para los pasos 3 al 6, porque comparten la variable `ARCHIVO`.

```bash
mkdir -p ~/backups/erp
ARCHIVO=~/backups/erp/azure_$(date +%Y%m%d_%H%M).dump

pg_dump -d "service=azure" \
  --format=custom \
  --no-owner --no-acl \
  --lock-wait-timeout=30s \
  --exclude-extension=azure \
  --exclude-extension=pgaadauth \
  --file="$ARCHIVO" && echo "RESPALDO OK: $ARCHIVO"
```

Si no aparece `RESPALDO OK`, no sigas.

| Opción | Para qué sirve |
|---|---|
| `--format=custom` | Archivo comprimido que entiende `pg_restore` |
| `--no-owner --no-acl` | No copia dueños ni permisos de Azure, porque esos usuarios no existen en local |
| `--lock-wait-timeout=30s` | Si una tabla está bloqueada, corta en vez de quedarse esperando |
| `--exclude-extension` | Deja fuera `azure` y `pgaadauth`, que solo existen en Azure |

El archivo tiene datos reales de clientes. Quítales el acceso a los demás usuarios:

```bash
chmod 600 "$ARCHIVO"
```

## 4. Restaurar en una base nueva

```bash
psql -X -d "service=local3 dbname=template1" -v ON_ERROR_STOP=1 \
  -c "CREATE DATABASE postgres_nueva TEMPLATE template0 ENCODING 'UTF8' LOCALE 'en_US.utf8'"

pg_restore -d "service=local3 dbname=postgres_nueva" \
  --no-owner --no-acl --exit-on-error --jobs=4 \
  "$ARCHIVO" && echo "RESTAURACION OK"

psql -X -d "service=local3 dbname=postgres_nueva" -c "ANALYZE"
```

`ANALYZE` actualiza las estadísticas para que las consultas no salgan lentas.

Si falla, borra la base a medias y repite este paso:

```bash
psql -X -d "service=local3 dbname=template1" -c "DROP DATABASE IF EXISTS postgres_nueva"
```

## 5. Comparar con Azure

```bash
CONSULTA="select
  (select count(*) from information_schema.tables
    where table_type = 'BASE TABLE'
      and table_schema not in ('pg_catalog', 'information_schema')) as tablas,
  (select count(*) from pg_trigger where not tgisinternal) as triggers,
  (select count(*) from public.migrations) as migraciones"

psql -X -d "service=azure" -c "$CONSULTA"
psql -X -d "service=local3 dbname=postgres_nueva" -c "$CONSULTA"
```

Los tres números deben coincidir. El 15/12/2026 fueron 1440 tablas, 214 triggers y 1697 migraciones.

Si comparas filas, es normal que Azure tenga unas pocas más en las tablas de leads: producción sigue recibiendo datos después del respaldo.

## 6. Hacer el reemplazo

Apaga el backend y cierra DBeaver, pgAdmin o cualquier `psql` conectado a local 3. Postgres no deja renombrar una base en uso.

```bash
VIEJA=postgres_pre_azure_$(date +%Y%m%d_%H%M%S)

psql -X -d "service=local3 dbname=template1" -v ON_ERROR_STOP=1 --single-transaction \
  -c "ALTER DATABASE postgres RENAME TO $VIEJA" \
  -c "ALTER DATABASE postgres_nueva RENAME TO postgres" && echo "LISTO. La anterior quedó como $VIEJA"
```

`--single-transaction` hace los dos cambios juntos o ninguno. `.env.local` no se toca, porque la base se sigue llamando `postgres`.

Comprueba el resultado:

```bash
psql -X -d "service=local3" -c "select datname, pg_size_pretty(pg_database_size(datname)) from pg_database where not datistemplate order by 1"
```

## 7. Volver a la base anterior

Cambia `NOMBRE_DE_LA_VIEJA` por el que muestra la lista del paso 6:

```bash
psql -X -d "service=local3 dbname=template1" -v ON_ERROR_STOP=1 --single-transaction \
  -c "ALTER DATABASE postgres RENAME TO postgres_descartada" \
  -c "ALTER DATABASE NOMBRE_DE_LA_VIEJA RENAME TO postgres"
```

## 8. Liberar espacio

Cada copia vieja ocupa unos 2 GB. Esto **no se puede deshacer**, así que hazlo solo cuando ya no la necesites:

```bash
psql -X -d "service=local3 dbname=template1" -c "DROP DATABASE NOMBRE_DE_LA_VIEJA"
```

## Errores comunes

| Mensaje | Causa y solución |
|---|---|
| `database "postgres" is being accessed by other users` | Algo sigue conectado. Apaga el backend y cierra los clientes SQL |
| `schema "public" does not exist` | Se borró `public` en la base nueva. El respaldo no lo crea: déjalo como viene |
| `extension "azure" is not available` | Faltó `--exclude-extension` en el paso 3 |
| `server version mismatch` | `pg_dump` es más antiguo que Azure. Actualiza el cliente de Postgres |
| `connection refused` en el puerto 5434 | El contenedor está apagado: `docker start locar3` |
| Tiempo agotado al conectar con Azure | Tu IP no está permitida en el firewall de Azure, o no hay internet |
| La contraseña falla al escribirla en la terminal | Si tiene `$`, la terminal lo interpreta. Usa el archivo del paso 1 o comillas simples |
