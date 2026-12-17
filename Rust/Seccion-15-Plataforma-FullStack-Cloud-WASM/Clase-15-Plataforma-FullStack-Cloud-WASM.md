# 🦀 Clase 15: Plataforma Full-Stack Cloud + WASM (Proyecto Final · Sección 15)

El gran cierre de tu **ruta maestra de 15 secciones en Rust**: un **Cargo Workspace unificado** donde un único crate `dominio` alimenta a la vez tu **Backend Cloud** (Axum + WebSockets + gRPC + NATS + OpenTelemetry), tu **Edge Worker**, tu **Motor WebAssembly** en React/Astro o Leptos y tu **App de Escritorio Tauri** — cero duplicación de contratos y tipado de extremo a extremo.

> 🎨 **Tablero visual en Excalidraw (importa los 4 documentos en vivo):** [[Clase-15-Mapa-de-Estudio.excalidraw]]
> 🧪 **Ejercicios prácticos (5 retos finales con pista y solución):** [[Ejercicios-Clase-15.md]]
> ⬅️ **Clase anterior:** [[../Seccion-14-Frontend-FullStack-Leptos-y-Dioxus/Clase-14-Frontend-FullStack-Leptos-y-Dioxus.md|Sección 14 · Frontend Full-Stack (Leptos y Dioxus)]] · 🗺️ [[../Ruta-Completa-de-Rust.md|Ruta Completa de Rust (1–15)]]

## Ruta de la clase

![Mapa visual de la Clase 15](img/clase-15-mapa.jpg)

```mermaid
flowchart LR
    D1["01 · Monorepo Workspace"] --> D2["02 · Motor WASM Real-Time"]
    D2 --> D3["03 · Integración End-to-End"]
    D3 --> D4["04 · Proyecto Final 1–15"]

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

1. [[Recursos-md/01-Cargo-Workspace-FullStack-Compartido.md|01 · Cargo Workspace Full-Stack: Un Solo Dominio para Todo]] — monorepo `dominio` + `backend` + `web-wasm` + `edge` + `desktop`, `[workspace.dependencies]` y *feature flags* limpias.
2. [[Recursos-md/02-Motor-WASM-de-Analisis-en-Tiempo-Real.md|02 · Motor WASM de Búsqueda Fuzzy y Agregación en Vivo]] — núcleo de alto rendimiento compilable a `x86_64` y `wasm32` para dashboards de telemetría instantáneos en el navegador.
3. [[Recursos-md/03-Integracion-Backend-Cloud-WebSockets-y-UI.md|03 · Integración End-to-End: Edge → Axum → NATS → UI WASM]] — flujo real de un evento desde el navegador hasta PostgreSQL, difusión en vivo por WebSocket/SSE y trazas OpenTelemetry.
4. [[Recursos-md/04-Proyecto-Integrador-Final-Plataforma-Rust.md|04 · Proyecto Integrador Final: Plataforma de Monitoreo Cloud + WASM]] — código completo ejecutable y probado con `cargo test` integrando dominio compartido, ingesta idempotente, agregador en vivo, buscador fuzzy y alertas.

## Objetivos al terminar esta sesión

- [ ] Diseñar un *Cargo Workspace* multi-crate compartiendo tipos y validaciones entre Backend, Edge, WASM y Desktop.
- [ ] Construir un motor de búsqueda *fuzzy* y agregación de métricas compilable tanto en nativo como en `wasm32`.
- [ ] Trazar la arquitectura completa Edge → Gateway/Axum → NATS/PostgreSQL → UI React/Leptos + WebSockets.
- [ ] Ejecutar y aprobar el Proyecto Integrador Final y los 5 retos de cierre de la Sección 15.
