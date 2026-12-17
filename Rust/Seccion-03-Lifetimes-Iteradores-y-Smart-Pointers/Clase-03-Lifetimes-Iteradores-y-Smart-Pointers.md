# 🦀 Clase 3: Lifetimes, Iteradores y Smart Pointers (Sección 3)

Guía de estudio de la **tercera clase** para dominar el corazón avanzado de Rust: cómo garantizar referencias válidas con *lifetimes* (`'a`), escribir código expresivo y rápido con *closures* e iteradores perezosos, y gestionar grafos o propiedad compartida en el Heap con *Smart Pointers* (`Box`, `Rc`, `RefCell`).

> 🎨 **Tablero visual en Excalidraw (importa los 4 documentos en vivo):** [[Clase-03-Mapa-de-Estudio.excalidraw]]
> 🧪 **Ejercicios prácticos (5 retos con pista y solución):** [[Ejercicios-Clase-03.md]]
> ⬅️ **Clase anterior:** [[../Seccion-02-Estructuras-y-Abstracciones/Clase-02-Estructuras-y-Abstracciones.md|Sección 2 · Estructuras y Abstracciones]] · ➡️ **Siguiente clase:** [[../Seccion-04-Concurrencia-y-Asincronia/Clase-04-Concurrencia-y-Asincronia.md|Sección 4 · Concurrencia y Asincronía]]

## Ruta de la clase

![Mapa visual de la Clase 3](img/clase-03-mapa.jpg)

```mermaid
flowchart LR
    D1["01 · Lifetimes ('a)"] --> D2["02 · Closures y Fn"]
    D2 --> D3["03 · Iteradores Lazy"]
    D3 --> D4["04 · Smart Pointers"]

    classDef c1 fill:#1e88e5,stroke:#0d47a1,color:#fff
    classDef c2 fill:#7c3aed,stroke:#4c1d95,color:#fff
    classDef c3 fill:#2e7d32,stroke:#1b5e20,color:#fff
    classDef c4 fill:#ea580c,stroke:#9a3412,color:#fff

    class D1 c1
    class D2 c2
    class D3 c3
    class D4 c4
```

## Documentos incluidos en esta clase

1. [[Recursos-md/01-Lifetimes-y-Referencias.md|01 · Lifetimes y Referencias ('a)]] — por qué existen los *lifetimes*, reglas de elisión, anotaciones en funciones y *structs*, y `'static`.
2. [[Recursos-md/02-Closures-y-Traits-Fn.md|02 · Closures y Traits Fn, FnMut, FnOnce]] — funciones anónimas, captura del entorno (`&T`, `&mut T`, `move`) y funciones de orden superior.
3. [[Recursos-md/03-Iteradores-y-Programacion-Funcional.md|03 · Iteradores y Programación Funcional]] — *pipelines* perezosos (*lazy*), adaptadores (`.filter`, `.map`, `.enumerate`, `.zip`) y consumidores (`.collect`, `.fold`, `.sum`).
4. [[Recursos-md/04-Smart-Pointers-y-Memoria-Avanzada.md|04 · Smart Pointers y Memoria Avanzada]] — `Box<T>`, `Rc<T>`, `RefCell<T>`, patrón `Rc<RefCell<T>>`, `Deref` y `Drop`.

## Objetivos al terminar esta sesión

- [ ] Explicar cuándo el compilador necesita un *lifetime* explícito `'a` en una función o `struct`.
- [ ] Elegir correctamente entre `Fn`, `FnMut`, `FnOnce` y la palabra clave `move` en *closures*.
- [ ] Reemplazar bucles manuales con *pipelines* de iteradores (`.filter`, `.map`, `.fold`, `.collect`) sin copias extra.
- [ ] Saber cuándo usar `Box<T>`, `Rc<T>`, `RefCell<T>` y su combinación `Rc<RefCell<T>>`.
