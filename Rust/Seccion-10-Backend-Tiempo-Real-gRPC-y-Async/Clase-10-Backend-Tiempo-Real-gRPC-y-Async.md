# 🦀 Clase 10: Backend Avanzado — Tiempo Real, gRPC y Async Profundo (Sección 10)

Arranca el bloque de **Backend, Cloud y Sistemas Distribuidos (Secciones 10–12)**: lleva tus servicios Axum más allá de REST con **WebSockets / SSE** en tiempo real, contratos binarios **gRPC (`tonic`)**, control de flujo *async* con ***backpressure*** y protección de tráfico con **Rate Limiting** y **Circuit Breaker**.

> 🎨 **Tablero visual en Excalidraw (importa los 4 documentos en vivo):** [[Clase-10-Mapa-de-Estudio.excalidraw]]
> 🧪 **Ejercicios prácticos (5 retos con pista y solución):** [[Ejercicios-Clase-10.md]]
> ⬅️ **Clase anterior:** [[../Seccion-09-Escritorio-Tauri-Produccion-y-Proyecto/Clase-09-Escritorio-Tauri-Produccion-y-Proyecto.md|Sección 9 · Escritorio II]] · ➡️ **Siguiente clase:** [[../Seccion-11-Eventos-NATS-Kafka-y-Observabilidad/Clase-11-Eventos-NATS-Kafka-y-Observabilidad.md|Sección 11 · Eventos (NATS/Kafka) y OpenTelemetry]]

## Ruta de la clase

![Mapa visual de la Clase 10](img/clase-10-mapa.jpg)

```mermaid
flowchart LR
    D1["01 · WebSockets y SSE"] --> D2["02 · gRPC con Tonic"]
    D2 --> D3["03 · Streams y Backpressure"]
    D3 --> D4["04 · Rate Limit y Breaker"]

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

1. [[Recursos-md/01-WebSockets-y-SSE-en-Axum.md|01 · WebSockets y SSE en Tiempo Real con Axum]] — streaming servidor→cliente (SSE), canales bidireccionales (WebSockets) y difusión a salas con `tokio::sync::broadcast`.
2. [[Recursos-md/02-gRPC-y-Protobuf-con-Tonic.md|02 · gRPC y Protocol Buffers con Tonic]] — contratos `.proto`, generación de código en `build.rs`, llamadas unarias vs streaming y cuándo elegir gRPC sobre REST.
3. [[Recursos-md/03-Async-Avanzado-Streams-y-Backpressure.md|03 · Async Avanzado: Streams, Backpressure y Cancel Safety]] — canales acotados (`mpsc::channel(cap)`), `CancellationToken`, *cancel safety* en `tokio::select!` y semáforos de concurrencia.
4. [[Recursos-md/04-OpenAPI-Rate-Limiting-y-Circuit-Breaker.md|04 · OpenAPI (utoipa), Rate Limiting y Circuit Breaker]] — documentación viva desde tus tipos, algoritmo *Token Bucket* y máquina de estados *Circuit Breaker*.

## Objetivos al terminar esta sesión

- [ ] Elegir correctamente entre REST, SSE, WebSockets y gRPC según el caso de uso.
- [ ] Definir un servicio `.proto` con `tonic` y entender los 4 modos de comunicación RPC.
- [ ] Proteger la RAM usando canales acotados (*backpressure*) y evitar bugs de *cancel safety* en `select!`.
- [ ] Implementar un *Token Bucket* y un *Circuit Breaker* probados con `cargo test`.
