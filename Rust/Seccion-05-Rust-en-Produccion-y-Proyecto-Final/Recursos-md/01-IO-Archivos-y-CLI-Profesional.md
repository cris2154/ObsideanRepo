# 01 · I/O, Archivos, Entorno y CLI Profesional

Para interactuar con el sistema operativo de forma rápida y portable, la librería estándar ofrece `std::fs`, `std::io::{BufReader, BufWriter}`, `std::path::Path` y `std::env`.

![I/O con BufReader, Path y CLI en Rust](../img/01-io-archivos-cli.jpg)

## 1. Lectura eficiente con `BufReader` vs `fs::read_to_string`

- **`fs::read_to_string(ruta)`**: ideal para archivos pequeños (configuración, JSON liviano).
- **`BufReader` + `.lines()`**: obligatorio para logs o CSV grandes; lee en bloques amortiguados sin cargar gigabytes en RAM.

```rust
use std::io::{self, BufRead, BufReader, Cursor, Write};

fn filtrar_lineas<R: BufRead, W: Write>(lector: R, mut escritor: W, termino: &str) -> io::Result<usize> {
    let mut coincidencias = 0;
    for linea in lector.lines() {
        let texto = linea?;
        if texto.contains(termino) {
            writeln!(escritor, "{texto}")?;
            coincidencias += 1;
        }
    }
    Ok(coincidencias)
}

fn main() -> io::Result<()> {
    // Usar `BufRead` y `Write` permite testear en memoria sin tocar disco real
    let datos = "INFO inicio\nERROR conexion\nINFO ok\nERROR timeout\n";
    let lector = BufReader::new(Cursor::new(datos));
    let mut salida = Vec::new();

    let total = filtrar_lineas(lector, &mut salida, "ERROR")?;
    println!("Coincidencias: {total}\n{}", String::from_utf8_lossy(&salida));
    Ok(())
}
```

## 2. `Path` / `PathBuf` y `std::env` (argumentos y variables de entorno)

Nunca concatenes rutas con `"/"` a mano: usa `PathBuf::join` para que funcione igual en Linux, macOS y Windows.

```rust
use std::env;
use std::path::PathBuf;

fn main() {
    // Construir rutas portables
    let ruta: PathBuf = ["datos", "2026", "reporte.csv"].iter().collect();
    println!("Archivo: {:?} | Extensión: {:?}", ruta.file_name(), ruta.extension());

    // Variables de entorno con fallback seguro
    let entorno = env::var("APP_ENV").unwrap_or_else(|_| String::from("desarrollo"));
    let args: Vec<String> = env::args().skip(1).collect();
    println!("APP_ENV={entorno} | Args recibidos={args:?}");
}
```

### Mapa rápido de herramientas CLI en Rust

| Necesidad | Librería estándar (`std`) | Crate estándar en producción |
|---|---|---|
| Argumentos y subcomandos | `std::env::args()` | **`clap`** (`#[derive(Parser)]`, ayuda `--help` automática) |
| Lectura/escritura de archivos | `std::fs`, `BufReader`, `BufWriter` | `tokio::fs` (si el proyecto es async) |
| Códigos de salida (`0` / `1`) | `fn main() -> Result<(), Box<dyn Error>>` o `ExitCode` | `anyhow::Result<()>` |
| Logs estructurados | `eprintln!` (errores siempre a `stderr`) | **`tracing`** + `tracing-subscriber` |

> ==**💡 Regla práctica:** diseña tus funciones de procesamiento aceptando los traits **`R: BufRead`** y **`W: Write`** en vez de rutas de archivo directas. Así puedes ejecutarlas sobre archivos reales en producción y sobre `Cursor`/`Vec<u8>` en tus tests unitarios en microsegundos.==
