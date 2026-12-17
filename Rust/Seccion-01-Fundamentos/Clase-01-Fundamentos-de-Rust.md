# 🦀 Clase 1: Fundamentos de Rust (Sección 1)

Guía de estudio de la **primera clase** para empezar con Rust con bases sólidas: desde crear tu primer proyecto con `cargo` hasta entender cómo el compilador garantiza memoria segura sin Garbage Collector.

> 🎨 **Tablero visual en Excalidraw (importa los 4 documentos en vivo):** [[Clase-01-Mapa-de-Estudio.excalidraw]]
> 🧪 **Ejercicios prácticos (5 retos con pista y solución):** [[Ejercicios-Clase-01.md]]
> ➡️ **Siguiente clase:** [[../Seccion-02-Estructuras-y-Abstracciones/Clase-02-Estructuras-y-Abstracciones.md|Sección 2 · Estructuras y Abstracciones]]

## Ruta de la clase

![Mapa visual de la Clase 1](img/clase-01-mapa.jpg)

```mermaid
flowchart LR
    D1["01 · Entorno y Cargo"] --> D2["02 · Variables y Tipos"]
    D2 --> D3["03 · Ownership y Borrowing"]
    D3 --> D4["04 · Control y Práctica"]

    classDef c1 fill:#1e88e5,stroke:#0d47a1,color:#fff
    classDef c2 fill:#f59e0b,stroke:#b45309,color:#111
    classDef c3 fill:#ea580c,stroke:#9a3412,color:#fff
    classDef c4 fill:#2e7d32,stroke:#1b5e20,color:#fff

    class D1 c1
    class D2 c2
    class D3 c3
    class D4 c4
```

## Documentos incluidos en esta clase

1. [[Recursos-md/01-Entorno-y-Cargo.md|01 · Entorno, Toolchain y Cargo]] — instalación con `rustup`, estructura de `Cargo.toml` y comandos diarios (`cargo check`, `cargo run`, `cargo clippy`).
2. [[Recursos-md/02-Variables-Mutabilidad-y-Tipos.md|02 · Variables, Mutabilidad y Tipos]] — `let` inmutable por defecto, `let mut`, `const`, *shadowing*, escalares y compuestos.
3. [[Recursos-md/03-Ownership-y-Borrowing.md|03 · Ownership, Move y Borrowing]] — las 3 reglas de propiedad, Stack vs Heap, `Copy` vs `Move`, y préstamos `&T` / `&mut T`.
4. [[Recursos-md/04-Funciones-Control-y-Practica.md|04 · Funciones, Control de Flujo y Práctica]] — expresiones sin `;`, `if`/`loop`/`for`/`match`, `Option`/`Result` y 3 ejercicios guiados.

## Objetivos al terminar esta sesión

- [x] Crear, verificar y ejecutar un proyecto Rust usando `cargo`.
- [x] Elegir correctamente entre `let`, `let mut`, `const` y *shadowing*.
- [ ] Explicar por qué un `String` se mueve (*move*) y cuándo pasar una referencia `&str` o `&mut String`.
- [ ] Escribir funciones basadas en expresiones y resolver los 3 retos prácticos de la clase.
