# 01 · Persistencia Local: SQLite, Rutas del SO y Archivos Atómicos

Las apps de escritorio modernas son **offline-first**: deben funcionar sin internet, respetar las carpetas del sistema operativo y **jamás corromper los datos del usuario** si se corta la luz mientras guardan.

![Persistencia local con app_data_dir, escritura atómica y SQLite WAL](../img/01-persistencia-sqlite-archivos.jpg)

## 1. Dónde guardar archivos según el sistema operativo

Nunca escribas junto al ejecutable (en Windows `Program Files` y en Linux `/usr/bin` son de solo lectura). Usa `app.path().app_data_dir()` de Tauri:

| Sistema Operativo | Ruta típica de `app_data_dir()` | Uso |
|---|---|---|
| **Linux** | `~/.local/share/<bundle_id>/` | Base SQLite, documentos locales, caché |
| **Windows** | `%APPDATA%\<bundle_id>\` | Base SQLite y archivos de usuario |
| **macOS** | `~/Library/Application Support/<bundle_id>/` | Base SQLite y preferencias |

## 2. SQLite embebido en modo WAL (recomendado para apps de escritorio)

Con `rusqlite` (síncrono, ligero) o `sqlx` (asíncrono), toda tu base de datos vive en **un único archivo `.db`** dentro de `app_data_dir()`:

```rust,ignore
use rusqlite::Connection;
use std::path::Path;

pub fn abrir_sqlite(ruta_db: &Path) -> rusqlite::Result<Connection> {
    let conn = Connection::open(ruta_db)?;
    // WAL permite lecturas concurrentes rápidas y mayor resistencia ante cierres bruscos
    conn.pragma_update(None, "journal_mode", "WAL")?;
    conn.pragma_update(None, "foreign_keys", "ON")?;
    conn.execute_batch(
        "CREATE TABLE IF NOT EXISTS notas (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            titulo TEXT NOT NULL,
            cuerpo TEXT NOT NULL,
            actualizado_en INTEGER NOT NULL
        );",
    )?;
    Ok(conn)
}
```

## 3. Escritura atómica de archivos (sin archivos a medias)

Cuando guardas JSON, TOML o Markdown en disco, **nunca sobrescribas directamente** el archivo destino: escribe primero a un archivo temporal `.tmp` en la misma carpeta y luego haz `fs::rename` (operación atómica del sistema de archivos):

```rust
use std::fs;
use std::io;
use std::path::{Path, PathBuf};

pub fn guardar_atomico(destino: &Path, contenido: &str) -> io::Result<()> {
    if let Some(padre) = destino.parent() {
        fs::create_dir_all(padre)?;
    }
    let mut temp: PathBuf = destino.to_path_buf();
    temp.set_extension("tmp");

    fs::write(&temp, contenido)?;
    fs::rename(&temp, destino)?; // Reemplazo atómico: o queda el viejo íntegro o el nuevo completo
    Ok(())
}

fn main() -> io::Result<()> {
    let dir = std::env::temp_dir().join("rust_clase9_demo");
    let archivo = dir.join("config.toml");

    guardar_atomico(&archivo, "tema = \"oscuro\"\nfuente = 14\n")?;
    let leido = fs::read_to_string(&archivo)?;
    assert!(leido.contains("tema = \"oscuro\""));

    let _ = fs::remove_dir_all(&dir);
    println!("Escritura atómica verificada ✓");
    Ok(())
}
```

> ==**💡 Regla práctica:** activa siempre `PRAGMA journal_mode = WAL;` y `PRAGMA foreign_keys = ON;` al abrir SQLite, y usa el patrón `.tmp` + `fs::rename` para guardar configuraciones o documentos importantes.==
