# 04 · Errores Profesionales y Pirámide de Testing

En proyectos reales necesitas dos cosas que escalen bien: **errores tipados** que se propaguen con `?` sin perder contexto, y una **estrategia de tests** (unitarios, integración y *doc-tests*) ejecutada con un solo `cargo test`.

![Errores profesionales y niveles de testing en Rust](../img/04-errores-personalizados-testing.jpg)

## 1. Crear tu propio `enum AppError` con `Display`, `Error` y `From`

Cuando implementas `From<ErrorOrigen>` para tu `AppError`, el operador `?` **convierte automáticamente** errores de `std::io`, `ParseIntError`, etc. a tu tipo unificado:

```rust
use std::fmt;
use std::num::ParseIntError;

#[derive(Debug, PartialEq)]
pub enum AppError {
    FormatoInvalido(String),
    NumeroInvalido(ParseIntError),
}

impl fmt::Display for AppError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            AppError::FormatoInvalido(msg) => write!(f, "Formato inválido: {msg}"),
            AppError::NumeroInvalido(e) => write!(f, "No es un entero válido: {e}"),
        }
    }
}

impl std::error::Error for AppError {}

impl From<ParseIntError> for AppError {
    fn from(err: ParseIntError) -> Self {
        AppError::NumeroInvalido(err)
    }
}

pub fn parsear_puerto(linea: &str) -> Result<u16, AppError> {
    let (_, raw) = linea
        .split_once('=')
        .ok_or_else(|| AppError::FormatoInvalido(linea.to_string()))?;

    let puerto: u16 = raw.trim().parse()?; // Convierte ParseIntError -> AppError vía From
    if puerto == 0 {
        return Err(AppError::FormatoInvalido(String::from("El puerto no puede ser 0")));
    }
    Ok(puerto)
}

fn main() {
    for caso in ["PORT=5432", "PORT=abc", "PORT=0", "SIN_IGUAL"] {
        match parsear_puerto(caso) {
            Ok(p) => println!("OK  '{caso}' -> {p}"),
            Err(e) => println!("ERR '{caso}' -> {e}"),
        }
    }
}
```

### En proyectos con dependencias externas: `thiserror` vs `anyhow`

| Crate | Para qué proyecto conviene | Ventaja clave |
|---|---|---|
| **`thiserror`** | **Librerías y módulos de dominio** | Genera `Display`, `Error` y `From` con `#[derive(Error)]` y `#[from]` (cero boilerplate) |
| **`anyhow`** | **Binarios, CLIs y servidores web** | `anyhow::Result<T>` acepta cualquier error y permite `.context("al leer config")` |

## 2. Los 3 niveles de pruebas con `cargo test`

```text
mi_app/
├── src/
│   ├── lib.rs         # Doc-tests (///) + tests unitarios (#[cfg(test)] mod tests)
│   └── main.rs
└── tests/
    └── flujo_api.rs   # Tests de integración (solo acceden a la API `pub`)
```

```rust
/// Suma dos montos en centavos evitando errores de coma flotante.
///
/// ```
/// assert_eq!(sumar_centavos(150, 250), 400);
/// ```
pub fn sumar_centavos(a: u64, b: u64) -> u64 {
    a + b
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn suma_basica() {
        assert_eq!(sumar_centavos(150, 250), 400);
    }

    #[test]
    fn suma_con_cero() {
        assert_eq!(sumar_centavos(0, 99), 99);
    }
}
```

> ==**💡 Regla práctica:** usa `cargo test -- --nocapture` cuando quieras ver los `println!` de tus pruebas, y usa *doc-tests* (`///`) en tus funciones públicas importantes: así tu documentación queda garantizada por el compilador.==
