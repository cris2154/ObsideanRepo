# 03 · Async Avanzado: Streams, *Backpressure* y *Cancel Safety*

En producción, un servicio *async* rara vez falla por falta de CPU: falla por **quedarse sin RAM** cuando un productor rápido desborda a un consumidor lento, o por **cancelar un futuro a medias** dentro de `tokio::select!`.

![Backpressure con canales acotados, Semáforos y Cancel Safety](../img/03-async-streams-backpressure.jpg)

## 1. *Backpressure*: canales acotados (`bounded`) vs ilimitados (`unbounded`)

- **`unbounded_channel()`**: si el consumidor se frena, la cola crece hasta consumir toda la RAM y provocar un **OOM Kill**.
- **`mpsc::channel(capacidad)`**: cuando el buffer se llena, `tx.send(...).await` **espera** automáticamente hasta que el consumidor libere un hueco (*backpressure*).

```rust,ignore
use std::sync::Arc;
use tokio::sync::{mpsc, Semaphore};

async fn pipeline_con_backpressure() {
    // Buffer fijo de 64 elementos: memoria 100% predecible
    let (tx, mut rx) = mpsc::channel::<String>(64);
    // Máximo 8 tareas concurrentes contra un servicio externo
    let limite = Arc::new(Semaphore::new(8));

    tokio::spawn(async move {
        for i in 0..1000 {
            if tx.send(format!("evento-{i}")).await.is_err() {
                break;
            }
        }
    });

    while let Some(item) = rx.recv().await {
        let permit = Arc::clone(&limite).acquire_owned().await.unwrap();
        tokio::spawn(async move {
            let _permit = permit; // Al soltarse, libera 1 cupo del semáforo
            println!("Procesando {item}");
        });
    }
}
```

## 2. *Cancel Safety* en `tokio::select!`

Cuando `tokio::select!` elige una rama, **descarta (hace `drop`) inmediatamente a los futuros de las demás ramas**.
- **Seguro al cancelar:** `rx.recv()`, `TcpListener::accept()`, `CancellationToken::cancelled()`.
- **Peligroso al cancelar:** funciones que avanzaron parcialmente (ej. `BufRead::read_line` o escribir medio paquete en un socket).

## 3. Modelo de cola acotada con *backpressure* en Rust puro

```rust
use std::collections::VecDeque;

struct ColaAcotada<T> {
    capacidad: usize,
    buffer: VecDeque<T>,
}

impl<T> ColaAcotada<T> {
    fn nueva(capacidad: usize) -> Self {
        Self { capacidad, buffer: VecDeque::with_capacity(capacidad) }
    }

    fn intentar_enviar(&mut self, item: T) -> Result<(), T> {
        if self.buffer.len() >= self.capacidad {
            return Err(item); // Señal de backpressure: cola llena
        }
        self.buffer.push_back(item);
        Ok(())
    }

    fn recibir(&mut self) -> Option<T> {
        self.buffer.pop_front()
    }
}

fn main() {
    let mut cola = ColaAcotada::nueva(2);
    assert!(cola.intentar_enviar("e1").is_ok());
    assert!(cola.intentar_enviar("e2").is_ok());
    assert_eq!(cola.intentar_enviar("e3"), Err("e3")); // Rechazado por backpressure
    assert_eq!(cola.recibir(), Some("e1"));
    assert!(cola.intentar_enviar("e3").is_ok());
    println!("Backpressure con cola acotada verificado ✓");
}
```

> ==**💡 Regla práctica:** usa **siempre** canales acotados (`mpsc::channel(N)`) y un `Semaphore` cuando lances tareas en bucle con `tokio::spawn`. Concurrencia sin límites es la forma más rápida de tumbar tu propia base de datos.==
