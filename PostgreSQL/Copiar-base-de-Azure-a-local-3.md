# Copiar la base de Azure a local 3

Trae una copia de la base de producción (Azure) y reemplaza con ella la base `postgres` de local 3 (`127.0.0.1:5434`, contenedor `locar3`).

- **Azure solo se lee.** Ningún paso escribe en producción.
- **La base local anterior no se borra.** Queda con otro nombre, por si hay que volver.
- **Tiempo real (15/12/2026):** 4 min 30 s la descarga y 31 s la restauración. El archivo pesó 224 MB y la base, 2 GB.

> 🎨 **Diagrama visual en Excalidraw (con las 5 imágenes importadas):** [[Flujo-Copiar-Azure-a-Local-3.excalidraw]]

## La idea

1. `pg_dump` saca el respaldo de Azure a un archivo.
2. `pg_restore` lo carga en una base **nueva**, `postgres_nueva`.
3. Se compara la nueva con Azure.
4. Se intercambian los nombres: `postgres` pasa a ser la vieja guardada y `postgres_nueva` pasa a ser `postgres`.

Si algo falla antes del paso 4, la base que usa el ERP sigue intacta.

> ==**💡 Qué pasa en todo este proceso:** Esta guía usa una estrategia de copia segura (tipo *blue-green*): primero descarga un respaldo en solo lectura, luego lo restaura en una base paralela (`postgres_nueva`) sin tocar la base en uso, verifica que todo llegó completo y al final solo cambia los nombres en una fracción de segundo.==
>
> ==**🔄 Qué cambiar si cambias a otra base (origen o destino):** Esta misma guía te sirve para copiar **cualquier base PostgreSQL a otra** (por ejemplo, otro servidor de Azure, AWS RDS, Supabase, staging u otro contenedor local). En cada paso abajo tienes resaltado en amarillo exactamente qué valores reemplazar: **alias de servicio** (`azure` / `local3`), **nombre del contenedor Docker** (`locar3`), **nombre de la base de datos** (`postgres`), **extensiones exclusivas de la nube**, **locale/encoding** y **tabla de migraciones**.==

![Flujo general de la copia de Azure a local](img/01-flujo-general-copia.jpg)

```mermaid
flowchart LR
    A[("Base Origen: Azure (Solo lectura)")] -->|"Paso 3: pg_dump"| B["Archivo .dump en tu PC"]
    B -->|"Paso 4: pg_restore"| C[("postgres_nueva en Docker destino")]
    D[("postgres actual - Intacta pasos 1 a 5")] -.->|"Protegida hasta Paso 6"| E["Paso 6: Intercambio atómico"]
    C -->|"Paso 5: Comparar conteos"| E
    E --> F[("postgres - Copia nueva activa")]
    E --> G[("postgres_pre_azure_... - Respaldo anterior")]
    G -.->|"Paso 7: Rollback si falla"| F
    G -.->|"Paso 8: DROP DATABASE"| H["Espacio liberado"]

    classDef origen fill:#1565c0,stroke:#0d47a1,color:#fff
    classDef archivo fill:#f9a825,stroke:#e65100,color:#111
    classDef destino fill:#2e7d32,stroke:#1b5e20,color:#fff
    classDef respaldo fill:#546e7a,stroke:#37474f,color:#fff
    classDef peligro fill:#c62828,stroke:#8e0000,color:#fff

    class A origen
    class B,E archivo
    class C,F destino
    class D,G respaldo
    class H peligro
```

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

> ==**💡 Qué pasa en el Paso 1:** PostgreSQL lee automáticamente `~/.pg_service.conf` cuando pasas `service=nombre` a `psql`, `pg_dump` o `pg_restore`. Así evitas escribir contraseñas en la terminal (no quedan en el historial y no chocan con caracteres como `$`), y `chmod 600` bloquea el archivo para que solo tu usuario de Linux pueda leerlo.==
>
> ==**🔄 Qué cambiar si cambias a otra base:**==
> - ==**Nombres de bloque (`[azure]` y `[local3]`):** No borres los actuales si los sigues usando; añade bloques nuevos con el nombre que quieras (por ejemplo `[aws_prod]`, `[staging]`, `[local2]`) y usa `service=TU_ALIAS` en los pasos 2 al 8.==
> - ==**`host=` y `port=`:** Cambia por la IP o dominio y puerto del nuevo origen y del nuevo destino (el puerto por defecto es `5432`, pero en Docker local suele cambiar, ej. `5433`, `5434`, `5435`).==
> - ==**`dbname=`:** Si tu base origen o destino **no se llama `postgres`** (por ejemplo `erp_db` o `mi_app`), escribe aquí el nombre real. Recuerda que si cambias el `dbname` destino, también tendrás que cambiar `postgres` por ese nombre en los pasos 6 y 7.==
> - ==**`user=` y `password=`:** En el origen basta un usuario con permiso de lectura (`SELECT` en esquemas, tablas y secuencias). En el destino el usuario debe tener permisos para crear, renombrar y borrar bases (`CREATEDB` o `SUPERUSER`).==
> - ==**`sslmode=require`:** Obligatorio en la mayoría de bases en la nube (Azure, AWS RDS, Neon, Supabase). Si tu nueva base **origen** es local sin SSL, cambia a `sslmode=prefer` o quita esa línea. Si tu nueva base **destino** está en la nube, agrega `sslmode=require` en el bloque destino.==

```mermaid
flowchart LR
    CLI["Comandos: psql / pg_dump / pg_restore"] -->|"service=azure"| CONF["~/.pg_service.conf (chmod 600)"]
    CLI -->|"service=local3"| CONF
    CONF -->|"host, port, dbname, user, sslmode"| AZ[("Servidor Origen: Azure / Otro Postgres")]
    CONF -->|"host, port, dbname, user"| LOC[("Servidor Destino: Docker / Otro Postgres")]

    classDef cli fill:#37474f,stroke:#263238,color:#fff
    classDef conf fill:#f9a825,stroke:#e65100,color:#111
    classDef origen fill:#1565c0,stroke:#0d47a1,color:#fff
    classDef destino fill:#2e7d32,stroke:#1b5e20,color:#fff

    class CLI cli
    class CONF conf
    class AZ origen
    class LOC destino
```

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

> ==**💡 Qué pasa en el Paso 2:** Antes de descargar cientos de MB, verificas tres requisitos: que el contenedor destino esté encendido, que tu `pg_dump` local sea igual o más nuevo que el servidor origen (si es menor, fallará por incompatibilidad) y que ambas credenciales/redes respondan. La bandera `-X` hace que `psql` ignore `~/.psqlrc` para evitar configuraciones personales inesperadas.==
>
> ==**🔄 Qué cambiar si cambias a otra base:**==
> - ==**`docker start locar3`:** Reemplaza `locar3` por el nombre real de tu contenedor Docker destino (puedes listarlo con `docker ps -a`). Si tu nueva base destino **no usa Docker** (por ejemplo Postgres instalado directo en Linux o un servidor remoto), omite este comando o verifica el servicio con `systemctl status postgresql`.==
> - ==**`service=azure` y `service=local3`:** Reemplaza ambos por los alias que creaste en `~/.pg_service.conf` en el Paso 1.==
> - ==**Compatibilidad de versiones:** Revisa la salida de `select version()` en origen y destino. Además de que `pg_dump` sea mayor o igual al origen, procura que el servidor **destino** tenga la misma versión principal (o mayor) que el origen para evitar errores de sintaxis al restaurar.==

```mermaid
flowchart TD
    S1["1. Encender destino: docker start locar3"] --> S2["2. Revisar cliente local: pg_dump --version"]
    S2 --> S3["3. Probar origen: service=azure"]
    S3 --> S4["4. Probar destino: service=local3"]
    S4 --> C{"pg_dump >= origen y ambos responden?"}
    C -->|"Sí"| OK["Listo para el Paso 3"]
    C -->|"No"| FIX["Revisar firewall, credenciales, contenedor o versión de pg_dump"]

    classDef step fill:#1e88e5,stroke:#0d47a1,color:#fff
    classDef check fill:#f9a825,stroke:#e65100,color:#111
    classDef ok fill:#2e7d32,stroke:#1b5e20,color:#fff
    classDef fail fill:#c62828,stroke:#8e0000,color:#fff

    class S1,S2,S3,S4 step
    class C check
    class OK ok
    class FIX fail
```

![Pasos 1 y 2: Conexiones seguras y comprobación](img/02-paso1-2-conexiones-verificacion.jpg)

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

> ==**💡 Qué pasa en el Paso 3:** `pg_dump` toma una foto consistente (snapshot MVCC en solo lectura) de toda la base origen sin bloquear las escrituras de producción, comprime estructura y datos en un archivo binario `.dump` (`--format=custom`) y solo imprime `RESPALDO OK` si terminó sin errores (`&&`). Al final `chmod 600` protege el archivo porque contiene datos sensibles.==
>
> ==**🔄 Qué cambiar si cambias a otra base:**==
> - ==**Carpeta y nombre (`~/backups/erp` y `azure_`):** Cambia la ruta y el prefijo para no mezclar respaldos de distintos proyectos (por ejemplo `~/backups/mi_proyecto/staging_$(date +%Y%m%d_%H%M).dump`).==
> - ==**`service=azure`:** Reemplaza `azure` por el alias de tu **base origen** del Paso 1.==
> - ==**`--exclude-extension=azure` y `--exclude-extension=pgaadauth`:** Esas dos extensiones son **exclusivas de Azure PostgreSQL**. Si tu nuevo origen es AWS RDS, Supabase, Neon u otro Postgres local, **quita esas dos líneas** (o cámbialas solo por extensiones propias de esa nube que no existan en tu destino). Si tu nueva base usa extensiones reales de negocio como `postgis` o `vector` (`pgvector`), **no las excluyas**: asegúrate de que el Postgres destino las tenga instaladas.==
> - ==**`--lock-wait-timeout=30s`:** Si tu nueva base origen tiene consultas pesadas que bloquean tablas por más tiempo, puedes subirlo a `60s` o `120s`.==
> - ==**Si solo quieres copiar un esquema:** Puedes añadir `--schema=public` (o el esquema deseado). Si quieres la base completa, déjalo como está.==

```mermaid
sequenceDiagram
    participant T as Terminal local
    participant O as Base Origen (service=azure)
    participant D as Disco local (~/backups/erp)

    T->>O: pg_dump (snapshot solo lectura)
    Note over O: Producción sigue trabajando normal
    O-->>T: Envía esquema, datos, índices y triggers
    Note over T: Aplica --format=custom, --no-owner, --no-acl y excluye extensiones de Azure
    T->>D: Guarda archivo $ARCHIVO (.dump)
    T->>D: chmod 600 "$ARCHIVO" (solo tu usuario)
    T-->>T: Muestra "RESPALDO OK" si exit code es 0
```

![Paso 3: Sacar el respaldo con pg_dump](img/03-paso3-respaldo-pg-dump.jpg)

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

> ==**💡 Qué pasa en el Paso 4:** Primero te conectas a `template1` (base administrativa) para crear una base vacía llamada `postgres_nueva` a partir de `template0` (plantilla limpia que permite fijar `UTF8` y `LOCALE`). Luego `pg_restore` carga tablas, datos e índices usando 4 hilos en paralelo (`--jobs=4`) y se detiene al primer error (`--exit-on-error`). Al final, `ANALYZE` recalcula las estadísticas del planificador para que las consultas usen bien los índices. Durante todo este paso tu base actual sigue intacta.==
>
> ==**🔄 Qué cambiar si cambias a otra base:**==
> - ==**`service=local3`:** Reemplaza `local3` por el alias de tu **servidor destino** en los tres comandos (y en el `DROP DATABASE` de limpieza si falla).==
> - ==**`dbname=template1`:** Normalmente existe en cualquier PostgreSQL y **no necesitas cambiarlo** (te conecta fuera de la base que vas a crear o renombrar).==
> - ==**`postgres_nueva`:** Puedes cambiarlo por un nombre temporal más claro para tu proyecto (ej. `mi_app_nueva`). Si lo cambias aquí, **usa el mismo nombre en los pasos 4, 5 y 6**.==
> - ==**`ENCODING 'UTF8' LOCALE 'en_US.utf8'`:** Verifica el encoding y locale de tu base origen (`SHOW server_encoding; SHOW lc_collate;`). Si tu contenedor destino usa Linux Alpine o no tiene `en_US.utf8`, este comando fallará: en ese caso cambia a `LOCALE 'C.UTF-8'` o revisa los locales disponibles dentro del contenedor (`locale -a`).==
> - ==**`--jobs=4`:** Ajusta el número según los núcleos de CPU de tu equipo (ej. `2` en equipos modestos, `4` a `8` en equipos potentes).==
> - ==**Variable `$ARCHIVO`:** Si abriste una terminal nueva, vuelve a asignar `ARCHIVO=/ruta/exacta/de/tu.dump` antes de correr `pg_restore`.==

```mermaid
flowchart LR
    F["Archivo $ARCHIVO (.dump comprimido)"] -->|"pg_restore --jobs=4 (4 hilos)"| NEW[("postgres_nueva desde template0")]
    T0["template0 (UTF8 + LOCALE)"] -->|"CREATE DATABASE vía template1"| NEW
    NEW -->|"Paso final"| AN["ANALYZE (actualiza estadísticas)"]
    OLD[("postgres actual - Sin tocar")]
    NEW -.->|"Si hay error"| DROP["DROP DATABASE IF EXISTS postgres_nueva"]

    classDef file fill:#f9a825,stroke:#e65100,color:#111
    classDef newdb fill:#2e7d32,stroke:#1b5e20,color:#fff
    classDef olddb fill:#546e7a,stroke:#37474f,color:#fff
    classDef err fill:#c62828,stroke:#8e0000,color:#fff

    class F,T0 file
    class NEW,AN newdb
    class OLD olddb
    class DROP err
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

> ==**💡 Qué pasa en el Paso 5:** Ejecutas exactamente la misma consulta de auditoría contra la base origen y contra la base recién restaurada (`postgres_nueva`) para comprobar que la cantidad de tablas, triggers y migraciones coincide antes de hacer el cambio definitivo.==
>
> ==**🔄 Qué cambiar si cambias a otra base:**==
> - ==**`service=azure` y `service=local3`:** Reemplaza por los alias de tu **origen** y **destino**.==
> - ==**`dbname=postgres_nueva`:** Cambia `postgres_nueva` si elegiste otro nombre temporal en el Paso 4.==
> - ==**`public.migrations` (¡muy importante!):** Esa tabla pertenece a este ERP. Si cambias a otro proyecto, la tabla de migraciones suele llamarse distinto (o estar en otro esquema): por ejemplo `public._prisma_migrations` (Prisma), `public.django_migrations` (Django), `public.flyway_schema_history` (Flyway), `public.schema_migrations` (Rails) o `public."__EFMigrationsHistory"` (EF Core). Si la otra base no usa tabla de migraciones, quita esa tercera subconsulta o cámbiala por el `count(*)` de una tabla importante de tu proyecto.==

```mermaid
flowchart TD
    Q["Misma CONSULTA SQL: tablas, triggers, migraciones"] --> O[("Origen: service=azure")]
    Q --> N[("Destino: service=local3 / postgres_nueva")]
    O --> CMP{"Los tres conteos coinciden?"}
    N --> CMP
    CMP -->|"Sí"| NEXT["Seguir al Paso 6: Hacer el reemplazo"]
    CMP -->|"No"| STOP["No reemplazar: revisar errores y repetir Paso 4"]

    classDef query fill:#6a1b9a,stroke:#4a148c,color:#fff
    classDef origen fill:#1565c0,stroke:#0d47a1,color:#fff
    classDef destino fill:#2e7d32,stroke:#1b5e20,color:#fff
    classDef check fill:#f9a825,stroke:#e65100,color:#111
    classDef fail fill:#c62828,stroke:#8e0000,color:#fff

    class Q query
    class O origen
    class N destino
    class CMP check
    class NEXT destino
    class STOP fail
```

![Pasos 4 y 5: Restauración paralela y comparación](img/04-paso4-5-restauracion-comparacion.jpg)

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

> ==**💡 Qué pasa en el Paso 6:** El reemplazo no mueve datos, solo renombra metadatos en milisegundos. Con `--single-transaction` y `ON_ERROR_STOP=1` ambos `ALTER DATABASE` funcionan como "todo o nada": si alguien sigue conectado a `postgres`, se cancelan ambos cambios y nada queda a medias. Al terminar, el segundo comando lista todas las bases existentes y cuánto pesa cada una.==
>
> ==**🔄 Qué cambiar si cambias a otra base:**==
> - ==**`VIEJA=postgres_pre_azure_...`:** Cambia el prefijo por el nombre de tu base y tu nuevo origen para identificar bien el respaldo (ej. `VIEJA=mi_app_pre_staging_$(date +%Y%m%d_%H%M%S)`).==
> - ==**`service=local3`:** Reemplaza por el alias de tu **servidor destino** en ambos comandos `psql`.==
> - ==**`postgres` (en ambos `ALTER DATABASE`):** Si la base activa que usa tu aplicación en destino **no se llama `postgres`** (por ejemplo se llama `mi_app`), cambia `postgres` por `mi_app` en las dos sentencias `ALTER DATABASE`. Mantén `dbname=template1` en la conexión para no estar conectado a la base que estás renombrando.==
> - ==**`postgres_nueva`:** Cambia si pusiste otro nombre temporal en el Paso 4.==
> - ==**Conexiones abiertas:** Asegúrate de apagar el backend y cerrar DBeaver/pgAdmin que apunten a la **base destino específica** que vas a renombrar.==

```mermaid
flowchart LR
    subgraph ANTES["Antes del Paso 6"]
        A1[("postgres (Base local vieja)")]
        A2[("postgres_nueva (Copia verificada)")]
    end

    SWAP["--single-transaction: Todo o nada (sin sesiones activas)"]

    subgraph DESPUES["Después del Paso 6"]
        D1[("postgres_pre_azure_... (Respaldo guardado)")]
        D2[("postgres (Nueva base activa)")]
    end

    A1 --> SWAP
    A2 --> SWAP
    SWAP --> D1
    SWAP --> D2

    classDef olddb fill:#546e7a,stroke:#37474f,color:#fff
    classDef newdb fill:#2e7d32,stroke:#1b5e20,color:#fff
    classDef swap fill:#f9a825,stroke:#e65100,color:#111

    class A1,D1 olddb
    class A2,D2 newdb
    class SWAP swap
```

## 7. Volver a la base anterior

Cambia `NOMBRE_DE_LA_VIEJA` por el que muestra la lista del paso 6:

```bash
psql -X -d "service=local3 dbname=template1" -v ON_ERROR_STOP=1 --single-transaction \
  -c "ALTER DATABASE postgres RENAME TO postgres_descartada" \
  -c "ALTER DATABASE NOMBRE_DE_LA_VIEJA RENAME TO postgres"
```

> ==**💡 Qué pasa en el Paso 7:** Es el botón de "deshacer" instantáneo. Si notas algún problema con la copia nueva, vuelves a cerrar el backend y clientes SQL y haces el intercambio inverso en una sola transacción: la base nueva se aparta como `postgres_descartada` y tu base anterior recupera su nombre original.==
>
> ==**🔄 Qué cambiar si cambias a otra base:**==
> - ==**`service=local3`:** Reemplaza por el alias de tu **servidor destino**.==
> - ==**`postgres` (en ambos `ALTER DATABASE`):** Reemplaza por el nombre real de tu base activa si no se llama `postgres` (ej. `mi_app`).==
> - ==**`NOMBRE_DE_LA_VIEJA`:** Pon el nombre exacto con fecha/hora que apareció en la lista del Paso 6.==
> - ==**`postgres_descartada`:** Si ya habías hecho un rollback antes y ya existe una base con ese nombre, cámbialo (ej. `postgres_descartada_2`) o bórrala primero.==

```mermaid
flowchart LR
    B1[("postgres (Copia con problemas)")] -->|"RENAME TO"| R1[("postgres_descartada (Apartada)")]
    B2[("NOMBRE_DE_LA_VIEJA (Respaldo anterior)")] -->|"RENAME TO"| R2[("postgres (Restaurada y activa)")]

    classDef warn fill:#f9a825,stroke:#e65100,color:#111
    classDef olddb fill:#546e7a,stroke:#37474f,color:#fff
    classDef ok fill:#2e7d32,stroke:#1b5e20,color:#fff

    class B1,R1 warn
    class B2 olddb
    class R2 ok
```

## 8. Liberar espacio

Cada copia vieja ocupa unos 2 GB. Esto **no se puede deshacer**, así que hazlo solo cuando ya no la necesites:

```bash
psql -X -d "service=local3 dbname=template1" -c "DROP DATABASE NOMBRE_DE_LA_VIEJA"
```

> ==**💡 Qué pasa en el Paso 8:** Elimina de forma permanente y definitiva la base vieja dentro del servidor PostgreSQL destino para recuperar espacio en el volumen de Docker. Ojo: este comando **no borra** los archivos `.dump` guardados en `~/backups/erp/`; esos ocupan espacio aparte en tu disco y puedes eliminarlos manualmente cuando ya no los necesites.==
>
> ==**🔄 Qué cambiar si cambias a otra base:**==
> - ==**`service=local3`:** Reemplaza por el alias de tu **servidor destino** (verifica dos veces que sea el servidor correcto antes de ejecutar `DROP DATABASE`).==
> - ==**`NOMBRE_DE_LA_VIEJA`:** Pon el nombre exacto de la copia antigua que quieres eliminar (o `postgres_descartada` si hiciste rollback en el Paso 7). Ejecuta antes la consulta de listado del Paso 6 para confirmar que no estás borrando la base activa.==

```mermaid
flowchart LR
    LIST["1. Listar bases (consulta del Paso 6)"] --> VER["2. Confirmar que NO es la base activa"]
    VER --> DROP["3. DROP DATABASE NOMBRE_DE_LA_VIEJA"]
    DROP --> FREE["Espacio liberado en Docker (irreversible)"]
    DUMP["Opcional: borrar .dump viejos en ~/backups/..."] -.-> FREE

    classDef step fill:#1e88e5,stroke:#0d47a1,color:#fff
    classDef check fill:#f9a825,stroke:#e65100,color:#111
    classDef danger fill:#c62828,stroke:#8e0000,color:#fff
    classDef ok fill:#2e7d32,stroke:#1b5e20,color:#fff

    class LIST,DUMP step
    class VER check
    class DROP danger
    class FREE ok
```

![Pasos 6, 7 y 8: Reemplazo atómico, rollback y limpieza](img/05-paso6-7-8-reemplazo-rollback-limpieza.jpg)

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

> ==**💡 Errores extra frecuentes al cambiar a otra base de datos:**==
> - ==**`locale "en_US.utf8" does not exist`:** Pasa al cambiar a contenedores minimalistas (como Alpine). Solución: usa `LOCALE 'C.UTF-8'` en el Paso 4 o revisa los locales instalados en el contenedor.==
> - ==**`extension "postgis"` / `"vector"` / `"..." is not available:** La base origen usa una extensión que tu Postgres destino no tiene instalada. Solución: usa una imagen Docker que incluya esa extensión (ej. `postgis/postgis`, `pgvector/pgvector`) o exclúyela solo si es propia de la nube.==
> - ==**`relation "public.migrations" does not exist`:** En el Paso 5 la nueva base usa otro nombre de tabla de migraciones (o no tiene). Cambia o quita esa subconsulta.==
> - ==**`permission denied to create database` / `must be owner of database`:** El usuario configurado en el bloque destino de `~/.pg_service.conf` no tiene rol `CREATEDB`/`SUPERUSER` o no es dueño de la base a renombrar.==
> - ==**Error de SSL (`no pg_hba.conf entry ... no encryption` o `server does not support SSL`):** Ajusta `sslmode=require` (nube) o `sslmode=prefer` / quitar `sslmode` (local) en `~/.pg_service.conf`.==
>
> ==**✅ Checklist rápido: qué cambiar si usas otra base (resumen):**==
> - ==**Paso 1:** Nuevos bloques `[mi_origen]` y `[mi_destino]` en `~/.pg_service.conf` con `host`, `port`, `dbname`, `user`, `password` y `sslmode`.==
> - ==**Paso 2:** Nombre del contenedor en `docker start ...` (o saltar si no es Docker) y los dos `service=...`.==
> - ==**Paso 3:** Ruta/prefijo de `$ARCHIVO`, `service=` del origen y banderas `--exclude-extension` (solo para extensiones propias de la nube origen).==
> - ==**Paso 4:** `service=` del destino, nombre temporal (`postgres_nueva`), `ENCODING`/`LOCALE` y `--jobs`.==
> - ==**Paso 5:** Ambos `service=`, nombre temporal y el nombre de la tabla de migraciones (`public.migrations`).==
> - ==**Pasos 6, 7 y 8:** `service=` del destino, prefijo `VIEJA=`, nombre real de la base activa (si no es `postgres`) y `NOMBRE_DE_LA_VIEJA`.==
