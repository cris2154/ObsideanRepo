# 02 · Estado Compartido: `Arc`, `Mutex`, `Send` y `Sync`

Cuando varios hilos deben leer y modificar **un mismo dato en memoria**, Rust combina dos piezas seguras: **`Arc<T>`** (dueño compartido atómico entre hilos) y **`Mutex<T>`** (acceso exclusivo con desbloqueo automático al salir de ámbito).

![Estado compartido seguro: Arc, Mutex y Send/Sync](../img/02-arc-mutex-send-sync.jpg)

## 1. Compartir estado mutable con `Arc<Mutex<T>>`

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let contador = Arc::new(Mutex::new(0_u32));
    let mut handles = Vec::new();

    for _ in 0..5 {
        let contador_clon = Arc::clone(&contador);
        let handle = thread::spawn(move || {
            for _ in 0..100 {
                // `guard` bloquea el Mutex; al terminar esta iteración, Drop lo libera
                let mut guard = contador_clon.lock().expect("Mutex envenenado");
                *guard += 1;
            }
        });
        handles.push(handle);
    }

    for h in handles {
        h.join().expect("Error en hilo");
    }

    println!("Resultado final seguro: {}", *contador.lock().unwrap()); // Siempre 500
}
```

## 2. `RwLock<T>` para muchas lecturas y pocas escrituras

Si tu estado compartido se **lee 95% del tiempo** y se escribe rara vez (por ejemplo, una caché de configuración), `RwLock<T>` permite múltiples lectores simultáneos (`.read()`) o un escritor exclusivo (`.write()`):

```rust
use std::sync::{Arc, RwLock};
use std::thread;

fn main() {
    let cache = Arc::new(RwLock::new(String::from("v1")));

    // Escritura exclusiva
    {
        let mut w = cache.write().unwrap();
        *w = String::from("v2");
    }

    // Múltiples lectores concurrentes
    let mut lectores = Vec::new();
    for id in 1..=3 {
        let c = Arc::clone(&cache);
        lectores.push(thread::spawn(move || {
            let r = c.read().unwrap();
            println!("Lector {id} ve: {r}");
        }));
    }

    for h in lectores {
        h.join().unwrap();
    }
}
```

## 3. Los dos traits marcadores del compilador: `Send` y `Sync`

| Concepto | Significado | Ejemplo que **SÍ** cumple | Ejemplo que **NO** cumple |
|---|---|---|---|
| `Send` | El valor puede **moverse** a otro hilo con seguridad | `String`, `Vec<T>`, `Arc<T>` | `Rc<T>` (su contador no es atómico) |
| `Sync` | Una referencia `&T` puede **compartirse** entre hilos | `i32`, `Mutex<T>`, `RwLock<T>` | `RefCell<T>`, `Cell<T>` |

> ==**💡 Regla práctica:** mantén los bloques `.lock()` **lo más cortos posible** (nunca hagas llamadas de red o disco mientras sostienes un `MutexGuard`). Si necesitas liberar el candado antes del fin del bloque, llama a `drop(guard)`.==
