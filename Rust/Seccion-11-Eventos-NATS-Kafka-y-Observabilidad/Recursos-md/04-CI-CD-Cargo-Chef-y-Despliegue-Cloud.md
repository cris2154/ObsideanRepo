# 04 · CI/CD con `cargo-chef`, Migraciones y Despliegue Cloud

Compilar Rust desde cero en Docker tarda varios minutos cada vez que cambias 1 línea en `src/`. **`cargo-chef`** resuelve esto separando la compilación de dependencias (cacheada por Docker) de la compilación de tu código (segundos).

![Pipeline Docker con cargo-chef, migraciones expand-contract y Cloud](../img/04-cicd-cargochef-cloud.jpg)

## 1. `Dockerfile` profesional con `cargo-chef` (builds 10× más rápidos)

```dockerfile
FROM lukemathwalker/cargo-chef:latest-rust-1.85-slim AS chef
WORKDIR /app

# Etapa 1: analiza Cargo.toml + Cargo.lock y genera recipe.json
FROM chef AS planner
COPY . .
RUN cargo chef prepare --recipe-path recipe.json

# Etapa 2: compila SOLO dependencias (esta capa queda cacheada mientras no cambie Cargo.lock!)
FROM chef AS builder
COPY --from=planner /app/recipe.json recipe.json
RUN cargo chef cook --release --recipe-path recipe.json

# Ahora compila tu código en segundos reutilizando el cache anterior
COPY . .
RUN cargo build --release --bin mi_servicio

# Etapa 3: runtime mínimo (~15 MB, usuario no-root)
FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y ca-certificates && rm -rf /var/lib/apt/lists/*
RUN useradd -m appuser
USER appuser
COPY --from=builder /app/target/release/mi_servicio /usr/local/bin/app
CMD ["/usr/local/bin/app"]
```

## 2. Migraciones *Zero-Downtime* (Patrón *Expand → Migrate → Contract*)

Durante un despliegue *rolling update*, conviven durante unos segundos la versión **vieja (v1)** y la **nueva (v2)** contra la misma PostgreSQL. Si borras o renombras una columna de golpe, rompes v1 en vivo:

| Fase | Cambio en PostgreSQL | Compatibilidad |
|---|---|---|
| **1. Expand** | Agrega la columna nueva (nullable o con default) | v1 y v2 funcionan sin errores |
| **2. Migrate** | v2 escribe en ambas / rellena datos históricos (*backfill*) | Cero pérdida de datos |
| **3. Contract** | Cuando 100% de réplicas corren v2, borras la columna vieja | Limpieza segura sin caídas |

## 3. Verificador de compatibilidad de migraciones en CI (Rust puro)

Un script rápido de CI puede bloquear automáticamente SQL destructivo antes de pasar a producción:

```rust
fn detectar_sql_peligroso(sql: &str) -> Vec<&'static str> {
    let up = sql.to_uppercase();
    let mut alertas = Vec::new();
    if up.contains("DROP COLUMN") {
        alertas.push("DROP COLUMN puede romper réplicas v1 durante rolling update");
    }
    if up.contains("RENAME COLUMN") {
        alertas.push("RENAME COLUMN requiere patrón Expand-Migrate-Contract");
    }
    if up.contains("TRUNCATE") {
        alertas.push("TRUNCATE borra datos masivamente en migración");
    }
    alertas
}

fn main() {
    let segura = "ALTER TABLE usuarios ADD COLUMN telefono TEXT;";
    let peligrosa = "ALTER TABLE usuarios RENAME COLUMN nombre TO nombre_completo;";
    assert!(detectar_sql_peligroso(segura).is_empty());
    assert_eq!(detectar_sql_peligroso(peligrosa).len(), 1);
    println!("Validador de migraciones zero-downtime verificado ✓");
}
```

> ==**💡 Regla práctica:** combina `cargo-chef` en Docker + `cargo clippy -- -D warnings` + `cargo test` + `cargo audit` en tu pipeline GitHub Actions. En la nube (Kubernetes, Azure Container Apps o Fly.io), tus servicios Rust escalan en milisegundos con una fracción de la RAM de Java o Node.==
