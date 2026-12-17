# 04 · Observabilidad, Graceful Shutdown y Docker Multi-Stage

Un microservicio en Rust brilla en producción por dos motivos: consume **~10–25 MB de RAM** en reposo y compila a un **único binario nativo** que cabe en una imagen Docker de ~15–20 MB sin JVM ni `node_modules`.

![Observabilidad con tracing, graceful shutdown y Docker multi-stage](../img/04-observabilidad-docker.jpg)

## 1. Logs estructurados (`tracing`) + Apagado ordenado (*Graceful Shutdown*)

En producción reemplazas `println!` por **`tracing`** (formato JSON con `request_id`, latencia y niveles `INFO`/`WARN`/`ERROR`), y escuchas `Ctrl+C` / `SIGTERM` para terminar las peticiones en vuelo antes de cerrar el proceso:

```rust,ignore
use tokio::signal;
use tracing::info;

async fn senal_apagado() {
    let ctrl_c = async {
        signal::ctrl_c().await.expect("Error al instalar handler Ctrl+C");
    };

    #[cfg(unix)]
    let terminate = async {
        signal::unix::signal(signal::unix::SignalKind::terminate())
            .expect("Error al instalar handler SIGTERM")
            .recv()
            .await;
    };

    #[cfg(not(unix))]
    let terminate = std::future::pending::<()>();

    tokio::select! {
        _ = ctrl_c => {},
        _ = terminate => {},
    }
    info!("Señal de apagado recibida: drenando conexiones activas...");
}

// En main():
// axum::serve(listener, app).with_graceful_shutdown(senal_apagado()).await?;
```

## 2. `/health` (*Liveness*) vs `/ready` (*Readiness*)

| Endpoint | Qué comprueba | Qué hace Kubernetes / Docker si falla |
|---|---|---|
| `GET /health` | Que el proceso está vivo y responde HTTP | Reinicia el contenedor |
| `GET /ready` | Que PostgreSQL (`SELECT 1`) y dependencias críticas están listas | Deja de enviarle tráfico nuevo sin matarlo |

## 3. `Dockerfile` *multi-stage* profesional (imagen final ~15–20 MB)

```dockerfile
# Etapa 1: compilación en release
FROM rust:1.85-slim AS builder
WORKDIR /app
COPY Cargo.toml Cargo.lock ./
COPY src ./src
RUN cargo build --release

# Etapa 2: runtime mínimo sin compilador ni código fuente
FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y ca-certificates && rm -rf /var/lib/apt/lists/*
RUN useradd -m appuser
USER appuser
COPY --from=builder /app/target/release/mi_microservicio /usr/local/bin/app
EXPOSE 3000
CMD ["/usr/local/bin/app"]
```

## 4. Validación de configuración al arranque (*Fail Fast*)

Nunca descubras 3 horas después que faltaba `DATABASE_URL`: valida todas las variables de entorno al inicio en `Config::cargar()`:

```rust
use std::collections::HashMap;

#[derive(Debug, PartialEq)]
struct AppConfig {
    puerto: u16,
    database_url: String,
    jwt_secret: String,
}

impl AppConfig {
    fn desde_mapa(env: &HashMap<&str, &str>) -> Result<Self, String> {
        let puerto: u16 = env
            .get("PORT")
            .copied()
            .unwrap_or("3000")
            .parse()
            .map_err(|_| String::from("PORT debe ser un u16 válido"))?;

        let database_url = env
            .get("DATABASE_URL")
            .filter(|v| !v.trim().is_empty())
            .ok_or_else(|| String::from("Falta DATABASE_URL"))?
            .to_string();

        let jwt_secret = env
            .get("JWT_SECRET")
            .filter(|v| v.len() >= 16)
            .ok_or_else(|| String::from("JWT_SECRET debe tener al menos 16 caracteres"))?
            .to_string();

        Ok(Self { puerto, database_url, jwt_secret })
    }
}

fn main() {
    let vars = HashMap::from([
        ("PORT", "8080"),
        ("DATABASE_URL", "postgres://user:pass@db:5432/app"),
        ("JWT_SECRET", "secreto_super_largo_2026"),
    ]);
    let cfg = AppConfig::desde_mapa(&vars).unwrap();
    assert_eq!(cfg.puerto, 8080);
    println!("Configuración validada al arranque -> puerto {} ✓", cfg.puerto);
}
```

> ==**💡 Regla práctica:** ejecuta tu contenedor siempre con un usuario **no-root** (`USER appuser`), usa `RUST_LOG=info,mi_app=debug` para controlar el nivel de logs sin recompilar y valida todas las variables críticas antes de abrir el puerto HTTP.==
