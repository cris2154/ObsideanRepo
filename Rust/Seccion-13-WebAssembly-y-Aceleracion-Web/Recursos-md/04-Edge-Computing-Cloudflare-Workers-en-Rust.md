# 04 · Edge Computing: Cloudflare Workers en Rust

WebAssembly no solo vive en el navegador: también corre en el **borde de internet (Edge)** —más de 300 nodos globales de Cloudflare Workers o Fermyon Spin— donde tu código Rust arranca en **< 1 ms** (sin *cold start* de contenedores) justo al lado del usuario.

![Rust WASM en el Edge: Cloudflare Workers, caché y origen](../img/04-edge-cloudflare-workers.jpg)

## 1. Qué conviene ejecutar en el Edge vs tu Backend origen (Axum + PostgreSQL)

| En el Edge (Rust WASM Worker) | En tu Backend Origen (Axum + SQLx) |
|---|---|
| Validar tokens JWT / API Keys y bloquear tráfico malo antes del origen | Transacciones complejas en PostgreSQL |
| Reescribir URLs, geo-enrutamiento, *A/B testing* y cabeceras de seguridad | Procesamiento pesado con colas NATS/Kafka |
| Respuestas cacheadas (KV / Cache API) a < 20 ms desde cualquier país | Tareas largas de varios minutos |

## 2. Ejemplo real con `worker` (Cloudflare Workers en Rust)

```rust,ignore
use worker::*;

#[event(fetch)]
async fn fetch(req: Request, _env: Env, _ctx: Context) -> Result<Response> {
    let pais = req.cf().and_then(|c| c.country()).unwrap_or_else(|| "GLOBAL".into());
    match req.path().as_str() {
        "/edge/ping" => Response::ok(format!("Pong desde Rust Edge ({pais})")),
        _ => Response::error("Ruta no encontrada en Edge", 404),
    }
}
```

## 3. Reglas de caché y geo-enrutamiento en el borde (Rust puro testable)

```rust
#[derive(Debug, PartialEq)]
enum DecisionEdge {
    ServirCache,
    Redirigir(&'static str),
    PasarAOrigen { region: &'static str },
}

fn evaluar_en_borde(metodo: &str, ruta: &str, pais: &str, en_cache: bool) -> DecisionEdge {
    if ruta == "/vieja-docs" {
        return DecisionEdge::Redirigir("/docs");
    }
    if metodo == "GET" && en_cache {
        return DecisionEdge::ServirCache;
    }
    let region = match pais {
        "PE" | "CL" | "CO" | "AR" | "BR" => "sa-east-1",
        "ES" | "FR" | "DE" => "eu-west-1",
        _ => "us-east-1",
    };
    DecisionEdge::PasarAOrigen { region }
}

fn main() {
    assert_eq!(evaluar_en_borde("GET", "/vieja-docs", "PE", false), DecisionEdge::Redirigir("/docs"));
    assert_eq!(evaluar_en_borde("GET", "/catalogo", "PE", true), DecisionEdge::ServirCache);
    assert_eq!(
        evaluar_en_borde("POST", "/pedidos", "PE", true),
        DecisionEdge::PasarAOrigen { region: "sa-east-1" }
    );
    println!("Lógica de Edge Worker verificada ✓");
}
```

> ==**💡 Regla práctica:** recuerda que en un Worker Edge tienes CPU limitada por petición (p. ej. 10–50 ms de tiempo CPU) y no hay hilos del SO; es perfecto para **enrutamiento, autenticación en borde, caché y transformación ligera de respuestas**.==
