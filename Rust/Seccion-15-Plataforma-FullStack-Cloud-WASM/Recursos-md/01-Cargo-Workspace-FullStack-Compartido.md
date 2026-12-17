# 01 · Cargo Workspace Full-Stack: Un Solo Dominio para Todo

El superpoder de adoptar Rust en **Backend, Cloud, Edge, Frontend WASM y Escritorio** es que un solo **`Cargo Workspace`** te permite escribir tus modelos, reglas de negocio y errores **una única vez** en `crates/dominio` y reutilizarlos en cada capa con verificación del compilador.

![Monorepo Cargo Workspace compartiendo dominio entre Backend, Edge, WASM y Desktop](../img/01-workspace-fullstack.jpg)

## 1. Estructura de un *Cargo Workspace* profesional

```text
plataforma_rust/
├── Cargo.toml                  # Workspace raíz + `[workspace.dependencies]`
└── crates/
    ├── dominio/                # 100% portable (sin tokio, sin sqlx, sin web-sys!)
    │   └── src/lib.rs          # Structs, Enums, Validaciones, AppError
    ├── backend-api/            # Axum + SQLx + gRPC + NATS + OpenTelemetry
    ├── edge-worker/            # Cloudflare Worker (`worker-rs`, wasm32)
    ├── web-wasm/               # Motor WASM (`wasm-bindgen`) para React/Astro o Leptos
    └── desktop-tauri/          # App Desktop Tauri v2 + SQLite local
```

## 2. `Cargo.toml` raíz con versiones centralizadas

```toml
[workspace]
members = ["crates/dominio", "crates/backend-api", "crates/edge-worker", "crates/web-wasm"]
resolver = "2"

[workspace.dependencies]
serde = { version = "1", features = ["derive"] }
thiserror = "2"
dominio = { path = "crates/dominio" }
```

> **Regla de oro de `crates/dominio`:** nunca metas `tokio`, `sqlx`, `axum` ni `web-sys` dentro de `dominio`. Al mantenerlo puro (solo `std` + `serde`), compila igual en **Linux servidor, Windows/macOS Desktop, `wasm32` navegador y Cloudflare Workers**.

## 3. Contrato único de dominio (validable en cualquier plataforma)

```rust
#[derive(Debug, Clone, PartialEq)]
pub enum Severidad {
    Info,
    Warn,
    Error,
}

#[derive(Debug, Clone, PartialEq)]
pub struct EventoTelemetria {
    pub id: String,
    pub servicio: String,
    pub severidad: Severidad,
    pub latencia_ms: u32,
}

impl EventoTelemetria {
    pub fn validar(&self) -> Result<(), &'static str> {
        if self.id.trim().is_empty() {
            return Err("id obligatorio");
        }
        if self.servicio.trim().is_empty() {
            return Err("servicio obligatorio");
        }
        if self.latencia_ms > 600_000 {
            return Err("latencia fuera de rango");
        }
        Ok(())
    }
}

fn main() {
    let ok = EventoTelemetria {
        id: "evt-1".into(),
        servicio: "pagos".into(),
        severidad: Severidad::Info,
        latencia_ms: 42,
    };
    let malo = EventoTelemetria { id: "".into(), servicio: "pagos".into(), severidad: Severidad::Warn, latencia_ms: 10 };
    assert!(ok.validar().is_ok());
    assert!(malo.validar().is_err());
    println!("Crate dominio portable verificado (severidad={:?}) ✓", Severidad::Error);
}
```

> ==**💡 Regla práctica:** usa `cargo test --workspace` en CI para validar **todos** los crates a la vez y detectar en segundos si un cambio en `dominio` rompió el backend, el worker WASM o la app desktop.==
