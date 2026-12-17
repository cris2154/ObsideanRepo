# 🦀 Ruta Completa de Estudio de Rust (Secciones 1 a 15)

Mapa maestro de todo tu temario completo de Rust en Obsidian: **15 secciones**, **60 recursos técnicos**, **75 ejercicios con solución verificada**, **15 mapas interactivos en Excalidraw** y **90 diagramas minimalistas estilo pizarra sobre fondo negro**.

```mermaid
flowchart TD
    B1["Bloque 1 · Núcleo de Rust (1–5)"] --> B2["Bloque 2 · Microservicios (6–7)"]
    B1 --> B3["Bloque 3 · Escritorio Tauri v2 (8–9)"]
    B2 --> B4["Bloque 4 · Cloud y Sistemas Distribuidos (10–12)"]
    B4 --> B5["Bloque 5 · Web, WASM y Frontend Full-Stack (13–15)"]
    B3 -.-> B5

    classDef core fill:#1e88e5,stroke:#0d47a1,color:#fff
    classDef micro fill:#7c3aed,stroke:#4c1d95,color:#fff
    classDef desk fill:#2e7d32,stroke:#1b5e20,color:#fff
    classDef cloud fill:#ea580c,stroke:#9a3412,color:#fff
    classDef web fill:#0891b2,stroke:#155e75,color:#fff

    class B1 core
    class B2 micro
    class B3 desk
    class B4 cloud
    class B5 web
```

---

### Bloque 1 · Núcleo de Rust (Secciones 1–5)

| Sección | Índice | Mapa Excalidraw | Ejercicios (5 retos) |
|---|---|---|---|
| **01 · Fundamentos** | [[Seccion-01-Fundamentos/Clase-01-Fundamentos-de-Rust.md\|Clase 1]] | [[Seccion-01-Fundamentos/Clase-01-Mapa-de-Estudio.excalidraw\|Mapa 1]] | [[Seccion-01-Fundamentos/Ejercicios-Clase-01.md\|Ejercicios 1]] |
| **02 · Estructuras y Abstracciones** | [[Seccion-02-Estructuras-y-Abstracciones/Clase-02-Estructuras-y-Abstracciones.md\|Clase 2]] | [[Seccion-02-Estructuras-y-Abstracciones/Clase-02-Mapa-de-Estudio.excalidraw\|Mapa 2]] | [[Seccion-02-Estructuras-y-Abstracciones/Ejercicios-Clase-02.md\|Ejercicios 2]] |
| **03 · Lifetimes, Iteradores y Smart Pointers** | [[Seccion-03-Lifetimes-Iteradores-y-Smart-Pointers/Clase-03-Lifetimes-Iteradores-y-Smart-Pointers.md\|Clase 3]] | [[Seccion-03-Lifetimes-Iteradores-y-Smart-Pointers/Clase-03-Mapa-de-Estudio.excalidraw\|Mapa 3]] | [[Seccion-03-Lifetimes-Iteradores-y-Smart-Pointers/Ejercicios-Clase-03.md\|Ejercicios 3]] |
| **04 · Concurrencia y Asincronía** | [[Seccion-04-Concurrencia-y-Asincronia/Clase-04-Concurrencia-y-Asincronia.md\|Clase 4]] | [[Seccion-04-Concurrencia-y-Asincronia/Clase-04-Mapa-de-Estudio.excalidraw\|Mapa 4]] | [[Seccion-04-Concurrencia-y-Asincronia/Ejercicios-Clase-04.md\|Ejercicios 4]] |
| **05 · Producción y Proyecto CLI** | [[Seccion-05-Rust-en-Produccion-y-Proyecto-Final/Clase-05-Rust-en-Produccion-y-Proyecto-Final.md\|Clase 5]] | [[Seccion-05-Rust-en-Produccion-y-Proyecto-Final/Clase-05-Mapa-de-Estudio.excalidraw\|Mapa 5]] | [[Seccion-05-Rust-en-Produccion-y-Proyecto-Final/Ejercicios-Clase-05.md\|Ejercicios 5]] |

### Bloque 2 · Microservicios en Rust (Secciones 6–7)

| Sección | Índice | Mapa Excalidraw | Ejercicios (5 retos) |
|---|---|---|---|
| **06 · Microservicios I (Axum, DTOs, Capas)** | [[Seccion-06-Microservicios-Fundamentos-Axum/Clase-06-Microservicios-Fundamentos-Axum.md\|Clase 6]] | [[Seccion-06-Microservicios-Fundamentos-Axum/Clase-06-Mapa-de-Estudio.excalidraw\|Mapa 6]] | [[Seccion-06-Microservicios-Fundamentos-Axum/Ejercicios-Clase-06.md\|Ejercicios 6]] |
| **07 · Microservicios II (SQLx, JWT, Docker)** | [[Seccion-07-Microservicios-Produccion-SQLx-y-Docker/Clase-07-Microservicios-Produccion-SQLx-y-Docker.md\|Clase 7]] | [[Seccion-07-Microservicios-Produccion-SQLx-y-Docker/Clase-07-Mapa-de-Estudio.excalidraw\|Mapa 7]] | [[Seccion-07-Microservicios-Produccion-SQLx-y-Docker/Ejercicios-Clase-07.md\|Ejercicios 7]] |

### Bloque 3 · Aplicaciones de Escritorio en Rust (Secciones 8–9)

| Sección | Índice | Mapa Excalidraw | Ejercicios (5 retos) |
|---|---|---|---|
| **08 · Escritorio I (Tauri v2, IPC, Estado)** | [[Seccion-08-Escritorio-Tauri-Fundamentos/Clase-08-Escritorio-Tauri-Fundamentos.md\|Clase 8]] | [[Seccion-08-Escritorio-Tauri-Fundamentos/Clase-08-Mapa-de-Estudio.excalidraw\|Mapa 8]] | [[Seccion-08-Escritorio-Tauri-Fundamentos/Ejercicios-Clase-08.md\|Ejercicios 8]] |
| **09 · Escritorio II (SQLite, Packaging, Proyecto)** | [[Seccion-09-Escritorio-Tauri-Produccion-y-Proyecto/Clase-09-Escritorio-Tauri-Produccion-y-Proyecto.md\|Clase 9]] | [[Seccion-09-Escritorio-Tauri-Produccion-y-Proyecto/Clase-09-Mapa-de-Estudio.excalidraw\|Mapa 9]] | [[Seccion-09-Escritorio-Tauri-Produccion-y-Proyecto/Ejercicios-Clase-09.md\|Ejercicios 9]] |

### Bloque 4 · Backend, Cloud y Sistemas Distribuidos (Secciones 10–12)

| Sección | Índice | Mapa Excalidraw | Ejercicios (5 retos) |
|---|---|---|---|
| **10 · Tiempo Real, gRPC y Async Profundo** | [[Seccion-10-Backend-Tiempo-Real-gRPC-y-Async/Clase-10-Backend-Tiempo-Real-gRPC-y-Async.md\|Clase 10]] | [[Seccion-10-Backend-Tiempo-Real-gRPC-y-Async/Clase-10-Mapa-de-Estudio.excalidraw\|Mapa 10]] | [[Seccion-10-Backend-Tiempo-Real-gRPC-y-Async/Ejercicios-Clase-10.md\|Ejercicios 10]] |
| **11 · Eventos (NATS/Kafka), Sagas y OpenTelemetry** | [[Seccion-11-Eventos-NATS-Kafka-y-Observabilidad/Clase-11-Eventos-NATS-Kafka-y-Observabilidad.md\|Clase 11]] | [[Seccion-11-Eventos-NATS-Kafka-y-Observabilidad/Clase-11-Mapa-de-Estudio.excalidraw\|Mapa 11]] | [[Seccion-11-Eventos-NATS-Kafka-y-Observabilidad/Ejercicios-Clase-11.md\|Ejercicios 11]] |
| **12 · Proxies (Pingora), Sharding y Consenso Raft** | [[Seccion-12-Proxies-Redes-y-Sistemas-Distribuidos/Clase-12-Proxies-Redes-y-Sistemas-Distribuidos.md\|Clase 12]] | [[Seccion-12-Proxies-Redes-y-Sistemas-Distribuidos/Clase-12-Mapa-de-Estudio.excalidraw\|Mapa 12]] | [[Seccion-12-Proxies-Redes-y-Sistemas-Distribuidos/Ejercicios-Clase-12.md\|Ejercicios 12]] |

### Bloque 5 · Web y Frontend Acelerado con Rust (Secciones 13–15)

| Sección | Índice | Mapa Excalidraw | Ejercicios (5 retos) |
|---|---|---|---|
| **13 · WebAssembly (`wasm-bindgen`), React/Astro y Edge** | [[Seccion-13-WebAssembly-y-Aceleracion-Web/Clase-13-WebAssembly-y-Aceleracion-Web.md\|Clase 13]] | [[Seccion-13-WebAssembly-y-Aceleracion-Web/Clase-13-Mapa-de-Estudio.excalidraw\|Mapa 13]] | [[Seccion-13-WebAssembly-y-Aceleracion-Web/Ejercicios-Clase-13.md\|Ejercicios 13]] |
| **14 · Frontend Full-Stack (Leptos y Dioxus)** | [[Seccion-14-Frontend-FullStack-Leptos-y-Dioxus/Clase-14-Frontend-FullStack-Leptos-y-Dioxus.md\|Clase 14]] | [[Seccion-14-Frontend-FullStack-Leptos-y-Dioxus/Clase-14-Mapa-de-Estudio.excalidraw\|Mapa 14]] | [[Seccion-14-Frontend-FullStack-Leptos-y-Dioxus/Ejercicios-Clase-14.md\|Ejercicios 14]] |
| **15 · Plataforma Full-Stack Cloud + WASM (Final)** | [[Seccion-15-Plataforma-FullStack-Cloud-WASM/Clase-15-Plataforma-FullStack-Cloud-WASM.md\|Clase 15]] | [[Seccion-15-Plataforma-FullStack-Cloud-WASM/Clase-15-Mapa-de-Estudio.excalidraw\|Mapa 15]] | [[Seccion-15-Plataforma-FullStack-Cloud-WASM/Ejercicios-Clase-15.md\|Ejercicios 15]] |
