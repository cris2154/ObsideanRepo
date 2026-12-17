# 01 · Persistencia en PostgreSQL con SQLx

**SQLx** te permite escribir **SQL real** (sin la magia oculta de un ORM pesado), 100% asíncrono con Tokio, con un superpoder único en Rust: las macros `sqlx::query_as!` **verifican tu SQL y los tipos de cada columna contra PostgreSQL en tiempo de compilación**.

![Persistencia con PgPool, migraciones y transacciones en SQLx](../img/01-postgresql-sqlx.jpg)

## 1. Dependencias y conexión con `PgPool`

```toml
[dependencies]
sqlx = { version = "0.8", features = ["runtime-tokio", "tls-rustls", "postgres", "migrate", "uuid"] }
```

Un `PgPool` maneja internamente un conjunto reutilizable de conexiones y ya envuelve un `Arc` por dentro, así que **clonarlo en `AppState` es prácticamente gratis**:

```rust,ignore
use sqlx::{postgres::PgPoolOptions, PgPool};
use std::time::Duration;

#[derive(Debug, sqlx::FromRow)]
pub struct CuentaDb {
    pub id: i64,
    pub titular: String,
    pub saldo_centavos: i64,
}

pub async fn crear_pool(database_url: &str) -> Result<PgPool, sqlx::Error> {
    let pool = PgPoolOptions::new()
        .max_connections(10)
        .acquire_timeout(Duration::from_secs(5))
        .connect(database_url)
        .await?;

    // Ejecuta migraciones embebidas de `./migrations/*.sql`
    sqlx::migrate!("./migrations").run(&pool).await?;
    Ok(pool)
}
```

## 2. Transacciones atómicas (todo o nada)

Si una transferencia descuenta de `origen` y falla al acreditar en `destino`, **el `Drop` de `Transaction` hace `ROLLBACK` automáticamente** si no llegaste a `tx.commit().await?`:

```rust,ignore
pub async fn transferir(pool: &PgPool, origen: i64, destino: i64, centavos: i64) -> Result<(), sqlx::Error> {
    let mut tx = pool.begin().await?;

    sqlx::query("UPDATE cuentas SET saldo_centavos = saldo_centavos - $1 WHERE id = $2 AND saldo_centavos >= $1")
        .bind(centavos)
        .bind(origen)
        .execute(&mut *tx)
        .await?;

    sqlx::query("UPDATE cuentas SET saldo_centavos = saldo_centavos + $1 WHERE id = $2")
        .bind(centavos)
        .bind(destino)
        .execute(&mut *tx)
        .await?;

    tx.commit().await?; // Si ocurre un `?` antes de esta línea, PostgreSQL hace ROLLBACK automático
    Ok(())
}
```

## 3. Semántica de transacción atómica en Rust puro (modelo mental)

Este mismo principio de *confirmar solo si todo sale bien* se entiende perfecto sin BD:

```rust
use std::collections::HashMap;

fn transferir_atomico(
    cuentas: &mut HashMap<&str, i64>,
    origen: &str,
    destino: &str,
    centavos: i64,
) -> Result<(), &'static str> {
    if centavos <= 0 {
        return Err("Monto debe ser positivo");
    }
    let saldo_origen = *cuentas.get(origen).ok_or("Cuenta origen inexistente")?;
    if !cuentas.contains_key(destino) {
        return Err("Cuenta destino inexistente");
    }
    if saldo_origen < centavos {
        return Err("Fondos insuficientes");
    }

    // Solo muta después de validar todas las condiciones (todo o nada)
    *cuentas.get_mut(origen).unwrap() -= centavos;
    *cuentas.get_mut(destino).unwrap() += centavos;
    Ok(())
}

fn main() {
    let mut banco = HashMap::from([("ana", 10_000), ("luis", 2_000)]);
    assert!(transferir_atomico(&mut banco, "ana", "fantasma", 5_000).is_err());
    assert_eq!(banco["ana"], 10_000); // Intacto tras el error (rollback lógico)

    transferir_atomico(&mut banco, "ana", "luis", 3_000).unwrap();
    assert_eq!((banco["ana"], banco["luis"]), (7_000, 5_000));
    println!("Transferencia atómica OK -> {banco:?}");
}
```

> ==**💡 Regla práctica:** guarda siempre montos de dinero en **enteros de centavos (`i64`)** o `DECIMAL`/`Numeric` (nunca `f64`), parametriza todas las consultas con `$1, $2` (cero inyección SQL) y pon un `acquire_timeout` explícito en tu `PgPool`.==
