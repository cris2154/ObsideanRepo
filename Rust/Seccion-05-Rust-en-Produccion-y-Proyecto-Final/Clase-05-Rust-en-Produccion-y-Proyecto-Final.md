# 🦀 Clase 5: Rust en Producción y Proyecto Final (Sección 5)

Guía de estudio de la **quinta y última clase** para llevar Rust al mundo real: lectura/escritura eficiente de archivos y CLI, arquitectura de proyectos con *crates* y *workspaces*, macros declarativas, `unsafe` con criterio, optimización *zero-copy* y un proyecto integrador completo de punta a punta.

> 🎨 **Tablero visual en Excalidraw (importa los 4 documentos en vivo):** [[Clase-05-Mapa-de-Estudio.excalidraw]]
> 🧪 **Ejercicios prácticos (5 retos integradores con solución):** [[Ejercicios-Clase-05.md]]
> ⬅️ **Clase anterior:** [[../Seccion-04-Concurrencia-y-Asincronia/Clase-04-Concurrencia-y-Asincronia.md|Sección 4 · Concurrencia y Asincronía]] · ➡️ **Siguiente clase:** [[../Seccion-06-Microservicios-Fundamentos-Axum/Clase-06-Microservicios-Fundamentos-Axum.md|Sección 6 · Microservicios I (Axum)]]

## Ruta de la clase

![Mapa visual de la Clase 5](img/clase-05-mapa.jpg)

```mermaid
flowchart LR
    D1["01 · I/O, Archivos y CLI"] --> D2["02 · Crates y Arquitectura"]
    D2 --> D3["03 · Macros, Unsafe y Perf"]
    D3 --> D4["04 · Proyecto Integrador"]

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

1. [[Recursos-md/01-IO-Archivos-y-CLI-Profesional.md|01 · I/O, Archivos, Entorno y CLI]] — `std::fs`, `BufReader`/`BufWriter` (streaming sin cargar todo en RAM), `Path`/`PathBuf`, `std::env` y argumentos CLI.
2. [[Recursos-md/02-Serializacion-APIs-y-Ecosistema-Crates.md|02 · Ecosistema de Crates, Serde y Arquitectura]] — `Cargo.toml` avanzado (*features*, *workspaces*), patrón `serde`/`serde_json`, `axum`/`reqwest` y separación en capas limpias.
3. [[Recursos-md/03-Macros-Unsafe-y-Rendimiento.md|03 · Macros, Unsafe y Rendimiento Zero-Copy]] — `macro_rules!`, cuándo (no) usar `unsafe`, `Cow<'a, str>`, preasignación (`with_capacity`) y compilación `--release`.
4. [[Recursos-md/04-Proyecto-Integrador-Gestor-CLI.md|04 · Proyecto Integrador: Gestor de Tareas CLI]] — diseño modular paso a paso (`domain`, `storage`, `cli`) combinando *ownership*, errores tipados, iteradores, archivos y `cargo test`.

## Objetivos al terminar esta sesión

- [ ] Leer y escribir archivos grandes línea por línea con `BufReader` / `BufWriter` y manejar argumentos/variables de entorno.
- [ ] Organizar un proyecto Rust en *workspace* o capas limpias (`domain`, `service`, `infra`) con *crates* estándar del ecosistema (`serde`, `clap`, `tokio`).
- [ ] Escribir una macro declarativa simple (`macro_rules!`) y aplicar técnicas *zero-copy* como `Cow<'a, str>` y `with_capacity`.
- [ ] Construir, probar y compilar en `--release` un proyecto CLI completo integrando las 5 secciones.
