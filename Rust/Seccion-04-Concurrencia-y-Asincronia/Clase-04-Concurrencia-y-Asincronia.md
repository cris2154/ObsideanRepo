# 🦀 Clase 4: Concurrencia, Asincronía y Errores Profesionales (Sección 4)

Guía de estudio de la **cuarta clase** para escribir programas concurrentes sin *data races* (**Fearless Concurrency**): hilos del sistema con `std::thread` y canales `mpsc`, estado compartido seguro con `Arc<Mutex<T>>`, concurrencia cooperativa con `async / await` (Tokio), y arquitectura profesional de errores y tests.

> 🎨 **Tablero visual en Excalidraw (importa los 4 documentos en vivo):** [[Clase-04-Mapa-de-Estudio.excalidraw]]
> 🧪 **Ejercicios prácticos (5 retos con pista y solución):** [[Ejercicios-Clase-04.md]]
> ⬅️ **Clase anterior:** [[../Seccion-03-Lifetimes-Iteradores-y-Smart-Pointers/Clase-03-Lifetimes-Iteradores-y-Smart-Pointers.md|Sección 3 · Lifetimes, Iteradores y Smart Pointers]] · ➡️ **Siguiente clase:** [[../Seccion-05-Rust-en-Produccion-y-Proyecto-Final/Clase-05-Rust-en-Produccion-y-Proyecto-Final.md|Sección 5 · Rust en Producción y Proyecto Final]]

## Ruta de la clase

![Mapa visual de la Clase 4](img/clase-04-mapa.jpg)

```mermaid
flowchart LR
    D1["01 · Hilos y Canales mpsc"] --> D2["02 · Arc, Mutex y Send/Sync"]
    D2 --> D3["03 · Async / Await y Tokio"]
    D3 --> D4["04 · Errores y Testing Pro"]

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

1. [[Recursos-md/01-Hilos-y-Paso-de-Mensajes.md|01 · Hilos y Paso de Mensajes (mpsc)]] — `std::thread::spawn`, `move` closures, `JoinHandle` y canales múltiples-productores / un-consumidor.
2. [[Recursos-md/02-Estado-Compartido-Mutex-y-Arc.md|02 · Estado Compartido: Arc, Mutex, Send y Sync]] — exclusión mutua con `Mutex<T>`, `RwLock<T>`, conteo atómico `Arc<T>` y las garantías en compilación `Send`/`Sync`.
3. [[Recursos-md/03-Async-Await-y-Futures.md|03 · Async / Await, Futures y Tokio]] — concurrencia cooperativa para I/O, `Future`, `async fn`, `.await`, `tokio::spawn`, `tokio::join!` y `tokio::select!`.
4. [[Recursos-md/04-Errores-Profesionales-y-Testing-Integracion.md|04 · Errores Tipados y Pirámide de Testing]] — `enum AppError` con `Display`/`Error`/`From`, `thiserror` vs `anyhow`, tests en `tests/` y *doc-tests*.

## Objetivos al terminar esta sesión

- [ ] Lanzar hilos con `thread::spawn(move || ...)` y coordinar resultados mediante canales `mpsc`.
- [ ] Compartir estado mutable entre hilos con `Arc<Mutex<T>>` y explicar la diferencia con `Rc<RefCell<T>>`.
- [ ] Distinguir cuándo usar hilos del SO (CPU) frente a `async/await` con Tokio (I/O concurrente).
- [ ] Construir un `enum` de error propio con `Display`, `Error` y `From` para usar `?` limpiamente entre capas.
