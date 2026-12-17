# 🦀 Clase 2: Estructuras y Abstracciones en Rust (Sección 2)

Guía de estudio de la **segunda clase** para construir programas reales y bien organizados en Rust: desde modelar tu dominio con `struct` y `enum`, propagar errores sin excepciones con `?`, manejar colecciones y *slices* sin copias innecesarias, hasta diseñar código reutilizable con *traits*, genéricos, módulos y tests unitarios.

> 🎨 **Tablero visual en Excalidraw (importa los 4 documentos en vivo):** [[Clase-02-Mapa-de-Estudio.excalidraw]]
> 🧪 **Ejercicios prácticos (5 retos con pista y solución):** [[Ejercicios-Clase-02.md]]
> ⬅️ **Clase anterior:** [[../Seccion-01-Fundamentos/Clase-01-Fundamentos-de-Rust.md|Sección 1 · Fundamentos de Rust]] · ➡️ **Siguiente clase:** [[../Seccion-03-Lifetimes-Iteradores-y-Smart-Pointers/Clase-03-Lifetimes-Iteradores-y-Smart-Pointers.md|Sección 3 · Lifetimes, Iteradores y Smart Pointers]]

## Ruta de la clase

![Mapa visual de la Clase 2](img/clase-02-mapa.jpg)

```mermaid
flowchart LR
    D1["01 · Structs y Métodos"] --> D2["02 · Enums y Errores (?)"]
    D2 --> D3["03 · Colecciones y Slices"]
    D3 --> D4["04 · Traits, Módulos y Tests"]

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

1. [[Recursos-md/01-Structs-y-Metodos.md|01 · Structs, bloques impl y Métodos]] — modelado de datos, `#[derive(Debug)]`, funciones asociadas (`::nuevo`) y receptores `&self`, `&mut self` y `self`.
2. [[Recursos-md/02-Enums-Pattern-Matching-y-Errores.md|02 · Enums con Datos, Pattern Matching y Errores]] — variantes con payload, `match` exhaustivo, `if let` / `let ... else`, `Result<T, E>` y propagación con `?`.
3. [[Recursos-md/03-Colecciones-y-Slices.md|03 · Colecciones en Heap y Slices]] — `Vec<T>`, `String`, `HashMap<K, V>` (`entry()`), UTF-8 y vistas prestadas `&[T]` y `&str` sin copiar memoria.
4. [[Recursos-md/04-Traits-Genericos-Modulos-y-Tests.md|04 · Traits, Genéricos, Módulos y Práctica]] — contratos con `trait`, genéricos `<T: Trait>`, visibilidad con `mod`/`pub`, `#[cfg(test)]` y 3 retos prácticos.

## Objetivos al terminar esta sesión

- [ ] Diseñar `struct` y bloques `impl` eligiendo bien entre `&self`, `&mut self` y `self`.
- [ ] Modelar estados con `enum` y propagar errores de forma segura con `Result<T, E>` y el operador `?`.
- [ ] Usar `Vec<T>`, `String`, `HashMap<K, V>` y escribir funciones que acepten *slices* (`&[T]`, `&str`).
- [ ] Definir un `trait`, aplicarlo en una función genérica, dividir código en módulos y validarlo con `cargo test`.
