# 02 · Ecosistema de Crates, Serde y Arquitectura Limpia

Rust tiene una librería estándar intencionalmente pequeña y estable, complementada por un ecosistema muy maduro en **crates.io**. Conocer el *stack* estándar y cómo dividir tu proyecto en capas o *workspaces* te ahorra meses de prueba y error.

![Ecosistema de crates y arquitectura por capas en Rust](../img/02-ecosistema-crates-arquitectura.jpg)

## 1. El stack estándar de Rust en producción

| Capa | Crate referente | Para qué sirve |
|---|---|---|
| Serialización | **`serde`** + `serde_json` / `toml` | Convertir `struct`/`enum` a JSON, YAML, TOML o binario con `#[derive(Serialize, Deserialize)]` |
| Runtime Async | **`tokio`** | Tareas asíncronas, temporizadores, TCP/UDP, canales async |
| Backend Web / API | **`axum`** (o `actix-web`) | Rutas tipadas, extractores JSON, middlewares (`tower`) |
| Cliente HTTP | **`reqwest`** | Consumir APIs REST externas con TLS y JSON integrado |
| Base de Datos | **`sqlx`** (o `diesel`) | Consultas SQL verificadas en compilación (PostgreSQL, SQLite, MySQL) |
| CLI y Logs | **`clap`** + **`tracing`** | Subcomandos con `--help` automático y trazas estructuradas |

## 2. Patrón real con `serde` + `Cargo.toml` (*features* y *workspaces*)

```toml
# Cargo.toml raíz (Workspace para proyectos medianos/grandes)
[workspace]
members = ["crates/dominio", "crates/api", "crates/cli"]
resolver = "2"

# Ejemplo de features: activa solo lo que necesitas para compilar más rápido
[dependencies]
serde = { version = "1", features = ["derive"] }
serde_json = "1"
```

```rust,ignore
use serde::{Deserialize, Serialize};

#[derive(Debug, Serialize, Deserialize)]
struct Tarea {
    id: u64,
    titulo: String,
    #[serde(default)]
    completada: bool,
}

fn main() -> Result<(), serde_json::Error> {
    let tarea = Tarea { id: 1, titulo: "Aprender Serde".into(), completada: false };
    let json = serde_json::to_string_pretty(&tarea)?;
    let reconstruida: Tarea = serde_json::from_str(&json)?;
    println!("{json}\nReconstruida: {reconstruida:?}");
    Ok(())
}
```

## 3. Arquitectura limpia por capas (sin dependencias circulares)

Separar tu negocio de la infraestructura usando **traits** te permite cambiar PostgreSQL por memoria en tests sin tocar la lógica central:

```rust
pub struct Usuario {
    pub id: u32,
    pub nombre: String,
}

// Puerto (contrato de dominio, sin depender de SQL ni disco)
pub trait RepositorioUsuarios {
    fn guardar(&mut self, u: Usuario);
    fn buscar(&self, id: u32) -> Option<&Usuario>;
}

// Adaptador en memoria (ideal para pruebas y prototipos)
pub struct RepoMemoria(Vec<Usuario>);

impl RepositorioUsuarios for RepoMemoria {
    fn guardar(&mut self, u: Usuario) {
        self.0.push(u);
    }
    fn buscar(&self, id: u32) -> Option<&Usuario> {
        self.0.iter().find(|u| u.id == id)
    }
}

// Caso de uso genérico sobre el trait (cero costo en runtime)
pub fn registrar_y_consultar<R: RepositorioUsuarios>(repo: &mut R, id: u32, nombre: &str) -> String {
    repo.guardar(Usuario { id, nombre: nombre.to_string() });
    repo.buscar(id)
        .map(|u| format!("Usuario #{}: {}", u.id, u.nombre))
        .unwrap_or_else(|| String::from("No encontrado"))
}

fn main() {
    let mut repo = RepoMemoria(Vec::new());
    println!("{}", registrar_y_consultar(&mut repo, 7, "Camila"));
}
```

> ==**💡 Regla práctica:** activa únicamente las *features* de cada crate que realmente uses (`default-features = false` cuando aplique) y pon `src/lib.rs` con toda la lógica reutilizable dejando `src/main.rs` lo más delgado posible (solo arranque y parseo de entrada).==
