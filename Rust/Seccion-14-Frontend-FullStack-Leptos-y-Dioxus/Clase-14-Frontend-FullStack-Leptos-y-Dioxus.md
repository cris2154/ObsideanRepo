# 🦀 Clase 14: Frontend Full-Stack en Rust — Leptos y Dioxus (Sección 14)

Construye **interfaces web completas 100% en Rust** sin duplicar tipos entre frontend y backend: domina la **reactividad de grano fino con Leptos** (señales sin Virtual DOM), el enfoque multiplataforma estilo React con **Dioxus**, **SSR + Hydration + `#[server]` functions** y validación compartida cliente/servidor.

> 🎨 **Tablero visual en Excalidraw (importa los 4 documentos en vivo):** [[Clase-14-Mapa-de-Estudio.excalidraw]]
> 🧪 **Ejercicios prácticos (5 retos con pista y solución):** [[Ejercicios-Clase-14.md]]
> ⬅️ **Clase anterior:** [[../Seccion-13-WebAssembly-y-Aceleracion-Web/Clase-13-WebAssembly-y-Aceleracion-Web.md|Sección 13 · WebAssembly y Aceleración Web]] · ➡️ **Siguiente clase:** [[../Seccion-15-Plataforma-FullStack-Cloud-WASM/Clase-15-Plataforma-FullStack-Cloud-WASM.md|Sección 15 · Plataforma Full-Stack Cloud + WASM]]

## Ruta de la clase

![Mapa visual de la Clase 14](img/clase-14-mapa.jpg)

```mermaid
flowchart LR
    D1["01 · Leptos y Señales"] --> D2["02 · Dioxus Multiplataforma"]
    D2 --> D3["03 · SSR y Server Fn"]
    D3 --> D4["04 · Estado y Tests Web"]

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

1. [[Recursos-md/01-Reactividad-Fina-en-Rust-con-Leptos.md|01 · Reactividad de Grano Fino con Leptos]] — adiós Virtual DOM: `signal`, `Memo`, `Effect`, macro `view!` tipada y actualizaciones quirúrgicas del DOM.
2. [[Recursos-md/02-Interfaces-Multiplataforma-con-Dioxus.md|02 · Interfaces Multiplataforma con Dioxus]] — sintaxis `rsx!` estilo React (`use_signal`, `use_resource`), 1 base de código para Web/Desktop/Mobile y comparativa **Leptos vs Dioxus vs React+WASM**.
3. [[Recursos-md/03-SSR-Hydration-y-Server-Functions.md|03 · SSR, Hydration y Server Functions (`#[server]`)]] — HTML inicial desde Axum, hidratación WASM y llamadas RPC automáticas sin escribir rutas REST a mano.
4. [[Recursos-md/04-Estado-Formularios-y-Testing-Web-en-Rust.md|04 · Estado, Validación Compartida y Testing Web]] — validar formularios con el **mismo código Rust** en navegador y servidor, *context* global y pruebas con `wasm-bindgen-test`.

## Objetivos al terminar esta sesión

- [ ] Explicar cómo funcionan las señales reactivas sin Virtual DOM en **Leptos**.
- [ ] Comparar objetivamente **React/Astro + WASM**, **Leptos** y **Dioxus** para elegir la herramienta correcta en cada proyecto.
- [ ] Entender el flujo de **SSR + Hydration** y cómo una `#[server]` function elimina duplicación de endpoints y DTOs.
- [ ] Escribir validadores de formularios y lógica reactiva 100% compartida entre cliente y servidor.
