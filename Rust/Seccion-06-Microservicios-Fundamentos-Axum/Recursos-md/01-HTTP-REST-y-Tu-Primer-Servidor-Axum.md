# 01 · HTTP, REST y tu Primer Servidor con Axum

Todo lo que aprendiste en las **Secciones 1–5** encaja aquí de inmediato: tu `struct` se serializa a JSON con **Serde**, tus funciones `async fn` atienden peticiones sobre **Tokio**, y tus tipos garantizan en compilación que cada ruta devuelva una respuesta válida.

![Anatomía de una petición HTTP en Axum](../img/01-http-rest-axum.jpg)

## 1. Dependencias mínimas en `Cargo.toml`

```toml
[dependencies]
axum = "0.8"
tokio = { version = "1", features = ["full"] }
serde = { version = "1", features = ["derive"] }
```

## 2. Tu primer servidor REST con extractores tipados

En **Axum**, los argumentos de un *handler* se llaman **extractores** (`Path`, `Query`, `Json`, `State`). Si un cliente envía un parámetro mal formado, Axum rechaza automáticamente con `400 Bad Request` antes de entrar a tu función:

```rust,ignore
use axum::{
    extract::{Path, Query},
    http::StatusCode,
    routing::{get, post},
    Json, Router,
};
use serde::{Deserialize, Serialize};

#[derive(Deserialize)]
struct FiltroPaginacion {
    #[serde(default = "limite_default")]
    limite: usize,
}
fn limite_default() -> usize { 20 }

#[derive(Deserialize)]
struct CrearProductoDto {
    nombre: String,
    precio: f64,
}

#[derive(Serialize)]
struct ProductoRespuesta {
    id: u64,
    nombre: String,
    precio: f64,
}

async fn salud() -> &'static str {
    "OK"
}

async fn obtener_producto(
    Path(id): Path<u64>,
    Query(pag): Query<FiltroPaginacion>,
) -> Json<ProductoRespuesta> {
    Json(ProductoRespuesta {
        id,
        nombre: format!("Producto #{id} (limite={})", pag.limite),
        precio: 99.90,
    })
}

async fn crear_producto(
    Json(dto): Json<CrearProductoDto>,
) -> (StatusCode, Json<ProductoRespuesta>) {
    let creado = ProductoRespuesta { id: 1, nombre: dto.nombre, precio: dto.precio };
    (StatusCode::CREATED, Json(creado))
}

#[tokio::main]
async fn main() {
    let app = Router::new()
        .route("/health", get(salud))
        .route("/productos", post(crear_producto))
        .route("/productos/{id}", get(obtener_producto));

    let listener = tokio::net::TcpListener::bind("0.0.0.0:3000").await.unwrap();
    println!("Escuchando en http://localhost:3000");
    axum::serve(listener, app).await.unwrap();
}
```

## 3. Puente con lo visto en Secciones 1–5

| Lo que ya sabes (Secciones 1–5) | Cómo se usa en un microservicio Axum |
|---|---|
| `struct` + `#[derive(...)]` (S2) | Contratos JSON de entrada (`Deserialize`) y salida (`Serialize`) |
| `Result<T, E>` + `?` (S2 y S4) | Los handlers devuelven `Result<Json<T>, AppError>` |
| `Arc<RwLock<T>>` / `Arc<Mutex<T>>` (S4) | Estado compartido del servidor inyectado con `State<AppState>` |
| `async fn` + Tokio (S4) | Atiende miles de peticiones HTTP concurrentes sin bloquear hilos |
| Capas con `trait` (S5) | Handlers delgados que delegan la lógica a servicios puros |

### Regla de orden de extractores en Axum

> El extractor que consume el **cuerpo (*body*)** de la petición (`Json<T>`, `String`, `Bytes`) debe ir **siempre como el último parámetro** del handler, porque el cuerpo solo puede leerse una vez (regla de *ownership* en acción).

> ==**💡 Regla práctica:** usa `axum = "0.8"` (sintaxis de rutas con llaves `"/productos/{id}"`). Mantén cada handler de máximo 10–15 líneas: extrae datos, llama a tu capa de servicio y devuelve el resultado.==
