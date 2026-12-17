# 🦀 Clase 6: Microservicios I — Fundamentos HTTP con Axum (Sección 6)

Da el salto desde lo aprendido en las **Secciones 1–5** (`struct`, `enum`, `Result`, `Arc<RwLock>`, `async/await` y capas con `trait`) hacia tu primer **microservicio REST en Rust** usando **Axum + Tokio + Serde + Tower**.

> 🎨 **Tablero visual en Excalidraw (importa los 4 documentos en vivo):** [[Clase-06-Mapa-de-Estudio.excalidraw]]
> 🧪 **Ejercicios prácticos (5 retos con pista y solución):** [[Ejercicios-Clase-06.md]]
> ⬅️ **Clase anterior:** [[../Seccion-05-Rust-en-Produccion-y-Proyecto-Final/Clase-05-Rust-en-Produccion-y-Proyecto-Final.md|Sección 5 · Rust en Producción]] · ➡️ **Siguiente clase:** [[../Seccion-07-Microservicios-Produccion-SQLx-y-Docker/Clase-07-Microservicios-Produccion-SQLx-y-Docker.md|Sección 7 · Microservicios II (SQLx, JWT y Docker)]]

## Ruta de la clase

![Mapa visual de la Clase 6](img/clase-06-mapa.jpg)

```mermaid
flowchart LR
    D1["01 · HTTP y Axum"] --> D2["02 · DTOs y AppError"]
    D2 --> D3["03 · State y Capas"]
    D3 --> D4["04 · Tower y Tests"]

    classDef c1 fill:#1e88e5,stroke:#0d47a1,color:#fff
    classDef c2 fill:#7c3aed,stroke:#4c1d95,color:#fff
    classDef c3 fill:#ea580c,stroke:#9a3412,color:#fff
    classDef c4 fill:#2e7d32,stroke:#1b5e20,color:#fff

    class D1 c1
    class D2 c2
    class D3 c3
    class D4 c4
```

## Documentos incluidos en esta clase

1. [[Recursos-md/01-HTTP-REST-y-Tu-Primer-Servidor-Axum.md|01 · HTTP, REST y tu Primer Servidor Axum]] — puente directo desde Secciones 1–5, `Router`, `TcpListener`, extractores `Path`/`Query`/`Json` y códigos `StatusCode`.
2. [[Recursos-md/02-DTOs-Validacion-y-Errores-HTTP.md|02 · DTOs con Serde, Validación y Errores HTTP]] — separar DTOs del dominio, validar entradas y convertir tu `AppError` (Sección 4) en respuestas JSON uniformes vía `IntoResponse`.
3. [[Recursos-md/03-Estado-Compartido-Extractores-y-Capas.md|03 · Estado Compartido (`State<AppState>`) y Capas]] — aplicar `Arc<RwLock<...>>` y `trait Repositorio` (Secciones 4–5) en una arquitectura `handlers → services → repos`.
4. [[Recursos-md/04-Middlewares-Tower-CORS-y-Tests-HTTP.md|04 · Middlewares Tower, CORS y Tests HTTP en Memoria]] — `TraceLayer`, `CorsLayer`, `TimeoutLayer` y pruebas rápidas de endpoints con `oneshot` sin abrir puertos.

## Objetivos al terminar esta sesión

- [ ] Levantar un servicio HTTP con `axum::Router`, rutas REST y extractores tipados (`Path`, `Query`, `Json`).
- [ ] Mapear un `enum AppError` a respuestas JSON consistentes con `IntoResponse` y `StatusCode`.
- [ ] Inyectar dependencias compartidas con `State<AppState>` manteniendo el dominio desacoplado de HTTP.
- [ ] Agregar middlewares `tower-http` (CORS, timeouts, trazas) y testear endpoints en memoria con `cargo test`.
