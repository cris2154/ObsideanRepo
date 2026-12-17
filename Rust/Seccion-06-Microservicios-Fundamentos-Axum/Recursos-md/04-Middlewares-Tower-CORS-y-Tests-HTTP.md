# 04 · Middlewares Tower, CORS y Tests HTTP en Memoria

Axum no inventa un sistema propio de middlewares: usa directamente el ecosistema **Tower** (`tower` y `tower-http`). Cada capa (*layer*) envuelve tu `Router` como una cebolla: registra logs, valida CORS, aplica *timeouts* y limita el tamaño del cuerpo.

![Pipeline de middlewares Tower y pruebas oneshot en Axum](../img/04-middlewares-tower-tests.jpg)

## 1. Pila recomendada de middlewares con `tower-http`

```toml
[dependencies]
tower = "0.5"
tower-http = { version = "0.6", features = ["trace", "cors", "timeout", "limit"] }
```

```rust,ignore
use std::time::Duration;
use axum::{http::{HeaderValue, Method}, Router};
use tower_http::{
    cors::CorsLayer,
    limit::RequestBodyLimitLayer,
    timeout::TimeoutLayer,
    trace::TraceLayer,
};

pub fn aplicar_middlewares(router: Router) -> Router {
    let cors = CorsLayer::new()
        .allow_origin("https://app.midominio.com".parse::<HeaderValue>().unwrap())
        .allow_methods([Method::GET, Method::POST, Method::PUT, Method::DELETE]);

    // Se aplican de abajo hacia arriba: la última capa es la primera en recibir la petición
    router
        .layer(RequestBodyLimitLayer::new(1024 * 1024)) // Máx. 1 MB por request
        .layer(TimeoutLayer::new(Duration::from_secs(15)))
        .layer(cors)
        .layer(TraceLayer::new_for_http())
}
```

## 2. Testear endpoints sin levantar ningún puerto (`tower::ServiceExt::oneshot`)

En Rust no necesitas levantar un servidor real ni usar `curl` para probar rutas HTTP: `oneshot` envía una `Request` en memoria directamente contra tu `Router` y te devuelve la `Response` en microsegundos:

```rust,ignore
#[cfg(test)]
mod tests {
    use super::*;
    use axum::{body::Body, http::{Request, StatusCode}};
    use tower::ServiceExt; // Provee `.oneshot(...)`

    #[tokio::test]
    async fn health_responde_200_ok() {
        let app = crear_router(AppState::en_memoria());

        let respuesta = app
            .oneshot(Request::builder().uri("/health").body(Body::empty()).unwrap())
            .await
            .unwrap();

        assert_eq!(respuesta.status(), StatusCode::OK);
    }
}
```

## 3. Patrón de cadena de middlewares en Rust puro (para entender cómo funciona Tower)

Todo middleware es simplemente una función que envuelve un servicio interno antes y después de atender la petición:

```rust
#[derive(Debug)]
struct Peticion {
    ruta: &'static str,
    tamano_bytes: usize,
}

#[derive(Debug, PartialEq)]
struct Respuesta {
    status: u16,
    cuerpo: &'static str,
}

fn con_limite_cuerpo<F>(max_bytes: usize, siguiente: F) -> impl Fn(&Peticion) -> Respuesta
where
    F: Fn(&Peticion) -> Respuesta,
{
    move |req| {
        if req.tamano_bytes > max_bytes {
            return Respuesta { status: 413, cuerpo: "Payload demasiado grande" };
        }
        siguiente(req)
    }
}

fn main() {
    let handler = |req: &Peticion| match req.ruta {
        "/health" => Respuesta { status: 200, cuerpo: "OK" },
        _ => Respuesta { status: 404, cuerpo: "No encontrado" },
    };

    let app = con_limite_cuerpo(1024, handler);
    assert_eq!(app(&Peticion { ruta: "/health", tamano_bytes: 0 }).status, 200);
    assert_eq!(app(&Peticion { ruta: "/health", tamano_bytes: 5000 }).status, 413);
    println!("Middleware verificado ✓");
}
```

> ==**💡 Regla práctica:** pon siempre `RequestBodyLimitLayer` y `TimeoutLayer` en cualquier API expuesta a internet, y nunca uses `CorsLayer::permissive()` en producción junto a credenciales/cookies.==
