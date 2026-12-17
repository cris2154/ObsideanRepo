# 🦀 Clase 13: WebAssembly (`wasm-bindgen`), React / Astro y Edge (Sección 13)

Arranca el bloque de **Web y Frontend Acelerado con Rust (Secciones 13–15)**: aprende a compilar código Rust a **WebAssembly (`.wasm`)** con **`wasm-bindgen`** para acelerar partes críticas de **React y Astro**, dominar la memoria lineal para cero cuellos de botella y desplegar funciones Rust en el **Edge (Cloudflare Workers)**.

> 🎨 **Tablero visual en Excalidraw (importa los 4 documentos en vivo):** [[Clase-13-Mapa-de-Estudio.excalidraw]]
> 🧪 **Ejercicios prácticos (5 retos con pista y solución):** [[Ejercicios-Clase-13.md]]
> ⬅️ **Clase anterior:** [[../Seccion-12-Proxies-Redes-y-Sistemas-Distribuidos/Clase-12-Proxies-Redes-y-Sistemas-Distribuidos.md|Sección 12 · Proxies y Sistemas Distribuidos]] · ➡️ **Siguiente clase:** [[../Seccion-14-Frontend-FullStack-Leptos-y-Dioxus/Clase-14-Frontend-FullStack-Leptos-y-Dioxus.md|Sección 14 · Frontend Full-Stack (Leptos y Dioxus)]]

## Ruta de la clase

![Mapa visual de la Clase 13](img/clase-13-mapa.jpg)

```mermaid
flowchart LR
    D1["01 · WASM y bindgen"] --> D2["02 · React / Astro + Workers"]
    D2 --> D3["03 · Memoria y Tamaño"]
    D3 --> D4["04 · Edge Cloudflare"]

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

1. [[Recursos-md/01-Fundamentos-WebAssembly-y-wasm-bindgen.md|01 · Fundamentos de WebAssembly y `wasm-bindgen`]] — target `wasm32-unknown-unknown`, `wasm-pack`, `#[wasm_bindgen]`, tipos `.d.ts` generados automáticamente y *serde-wasm-bindgen*.
2. [[Recursos-md/02-Acelerar-React-y-Astro-con-Rust-WASM.md|02 · Acelerar React y Astro con Rust + Web Workers]] — integración en Vite / React / Astro (islas interactivas), y cómo mover cálculo pesado a **Web Workers + WASM** para mantener 60 FPS.
3. [[Recursos-md/03-Rendimiento-Memoria-Lineal-y-Optimizacion-WASM.md|03 · Memoria Lineal, Buffers Tipados y Optimización de Tamaño]] — minimizar cruces JS↔WASM usando `&[u8]`/`&[f64]`, perfiles `opt-level = "z"` + `lto` + `wasm-opt` para bundles de decenas de KB.
4. [[Recursos-md/04-Edge-Computing-Cloudflare-Workers-en-Rust.md|04 · Edge Computing con Cloudflare Workers en Rust]] — `worker-rs` compilado a WASM en la CDN global, 0 *cold start*, caché en el borde y validación de headers/JWT antes de tocar tu origen.

## Objetivos al terminar esta sesión

- [ ] Compilar una librería Rust a WebAssembly con `wasm-pack` y consumirla con tipos TypeScript en React/Astro.
- [ ] Decidir cuándo **sí** aporta WASM (parsing, filtros masivos, imagen/audio, cálculo) y cuándo **no** (manipulación trivial del DOM).
- [ ] Minimizar el costo de frontera JS↔WASM usando *slices* binarios y reducir el peso final del `.wasm`.
- [ ] Entender cómo corre Rust en el Edge (Cloudflare Workers) con latencia de milisegundos.
