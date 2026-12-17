# 01 · Entorno, Toolchain y Cargo

Rust se apoya en ==🔵tres herramientas oficiales== que vienen juntas al instalarlo: ==🔵**`rustup`** (gestor de versiones), **`rustc`** (compilador) y **`cargo`** (gestor de proyectos, dependencias y compilación).==

![Entorno, Toolchain y Cargo en Rust](../img/01-entorno-y-cargo.jpg)

## 1. Instalación y verificación rápida

```bash
# Instalar rustup + rustc + cargo (Linux / macOS)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Comprobar que todo quedó listo
rustc --version
cargo --version
rustup show
```

## 2. Crear tu primer proyecto con Cargo

```bash
cargo new hola_rust
cd hola_rust
cargo run
```

Estructura generada automáticamente:

```text
hola_rust/
├── Cargo.toml      # Metadatos del proyecto y dependencias (crates)
├── Cargo.lock      # Versiones exactas bloqueadas (reproducibilidad)
└── src/
    └── main.rs     # Punto de entrada: fn main()
```

```rust
// src/main.rs
fn main() {
    println!("¡Hola desde Rust!");
}
```

## 3. Comandos diarios de Cargo

| Comando | Qué hace | Cuándo usarlo |
|---|---|---|
| `cargo check` | Valida sintaxis, tipos y *ownership* **sin generar binario** | Todo el tiempo mientras escribes código (muy rápido) |
| `cargo run` | Compila en modo debug y ejecuta el binario | Probar cambios rápidamente |
| `cargo build --release` | Compila con optimizaciones máximas (`target/release/`) | Medir rendimiento real o desplegar |
| `cargo test` | Ejecuta todas las pruebas unitarias y de integración | Validar tus ejercicios y funciones |
| `cargo fmt` | Formatea el código al estándar oficial de Rust | Antes de hacer commit |
| `cargo clippy` | Analizador estático (linter) con consejos idiomáticos | Aprender mejores prácticas de Rust |

## Flujo recomendado de trabajo

```mermaid
flowchart LR
    E["Editar src/main.rs"] --> C["cargo check"]
    C -->|"Error de tipos/borrow"| E
    C -->|"OK"| R["cargo run / cargo test"]
    R --> L["cargo clippy && cargo fmt"]

    classDef edit fill:#1e88e5,stroke:#0d47a1,color:#fff
    classDef check fill:#f59e0b,stroke:#b45309,color:#111
    classDef ok fill:#2e7d32,stroke:#1b5e20,color:#fff

    class E edit
    class C check
    class R,L ok
```

> ==**💡 Regla práctica de Clase 1:** acostúmbrate a correr `cargo check` y `cargo clippy`. En Rust los mensajes de error del compilador son tu mejor profesor: te indican la línea exacta, el motivo y casi siempre cómo corregirlo.==
