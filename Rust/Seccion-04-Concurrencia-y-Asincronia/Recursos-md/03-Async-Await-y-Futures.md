# 03 · `async / await`, `Future` y Tokio

Mientras los hilos del SO (`std::thread`) brillan para cálculo intensivo de **CPU**, **`async / await`** brilla para **I/O concurrente** (miles de peticiones HTTP, consultas SQL o sockets simultáneos) usando muy pocos hilos mediante **concurrencia cooperativa**.

![Async/Await y Futures: concurrencia cooperativa](../img/03-async-await-tokio.jpg)

## 1. Qué es realmente una `async fn`

Una `async fn` **no se ejecuta al llamarla**: devuelve una máquina de estados perezosa que implementa `std::future::Future`. Solo avanza cuando un *executor* (como **Tokio**) la sondea (*poll*) hasta completar cada `.await`.

```rust
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};

// Un Future mínimo en librería estándar (sin crates externos)
struct ValorListo(i32);

impl Future for ValorListo {
    type Output = i32;

    fn poll(self: Pin<&mut Self>, _cx: &mut Context<'_>) -> Poll<Self::Output> {
        Poll::Ready(self.0) // Indica al executor que el resultado ya está disponible
    }
}

fn main() {
    // En producción Tokio hace el `poll`; aquí solo verificamos que compila como Future
    let _fut: ValorListo = ValorListo(42);
    println!("Future creado (perezoso hasta que un runtime haga .await)");
}
```

## 2. Patrón real en producción con `tokio`

En un proyecto Cargo real agregas `tokio = { version = "1", features = ["full"] }` en `Cargo.toml`:

```rust,ignore
use std::time::Duration;
use tokio::time::sleep;

async fn consultar_api(nombre: &str, ms: u64) -> String {
    sleep(Duration::from_millis(ms)).await; // Cede control al runtime sin bloquear el hilo
    format!("Respuesta de {nombre} ({ms} ms)")
}

#[tokio::main]
async fn main() {
    // `tokio::join!` corre ambas tareas de forma concurrente (~200 ms total, no 350 ms)
    let (a, b) = tokio::join!(
        consultar_api("Usuarios", 200),
        consultar_api("Pedidos", 150),
    );
    println!("{a}\n{b}");

    // `tokio::spawn` lanza una tarea independiente en segundo plano
    let tarea = tokio::spawn(async { consultar_api("Auditoria", 100).await });
    println!("{}", tarea.await.unwrap());
}
```

### ¿Hilos del SO (`std::thread`) o `async` (`tokio`)?

| Criterio | Hilos del SO (`std::thread`) | `async / await` (`tokio`) |
|---|---|---|
| Mejor para | Cómputo pesado de CPU (compresión, cálculo, parsing masivo) | I/O concurrente (APIs REST, PostgreSQL, WebSockets, microservicios) |
| Costo por tarea | ~MB de Stack + cambio de contexto del kernel | Cientos de bytes (máquina de estados en memoria) |
| Peligro principal | Demasiados hilos saturan memoria/CPU | **Nunca bloquees el hilo async** con `std::thread::sleep` o I/O síncrono pesado |
| Combinación ideal | Usa `tokio::task::spawn_blocking` para trabajo CPU dentro de un servicio async |

> ==**💡 Regla práctica:** dentro de una `async fn`, nunca llames a funciones bloqueantes largas (`std::thread::sleep`, cálculos intensivos o `std::fs` pesado); usa las versiones asíncronas (`tokio::time::sleep`, `tokio::fs`) o muévelas a `tokio::task::spawn_blocking`.==
