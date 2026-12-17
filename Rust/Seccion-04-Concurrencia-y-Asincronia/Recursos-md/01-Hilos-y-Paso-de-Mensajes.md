# 01 · Hilos y Paso de Mensajes (`mpsc`)

En Rust la concurrencia está protegida por el mismo sistema de *ownership*: **si mueves un valor a otro hilo o lo envías por un canal, el hilo emisor ya no puede tocarlo**, eliminando condiciones de carrera (*data races*) en tiempo de compilación.

![Hilos y canales mpsc en Rust](../img/01-hilos-y-canales-mpsc.jpg)

## 1. Crear hilos con `thread::spawn`, `move` y `JoinHandle`

```rust
use std::thread;

fn main() {
    let numeros = vec![10, 20, 30, 40];

    // `move` transfiere la propiedad de `numeros` al nuevo hilo
    let handle = thread::spawn(move || {
        let suma: i32 = numeros.iter().sum();
        suma
    });

    // `join()` espera a que el hilo termine y devuelve Result<T, _>
    let resultado = handle.join().expect("El hilo falló");
    println!("Suma calculada en hilo secundario: {resultado}");
}
```

## 2. Canales `mpsc` (*Multiple Producer, Single Consumer*)

Puedes clonar el transmisor (`tx.clone()`) para que varios hilos envíen resultados hacia un único receptor (`rx`):

```rust
use std::sync::mpsc;
use std::thread;

fn main() {
    let (tx, rx) = mpsc::channel();

    for worker_id in 1..=3 {
        let tx_clon = tx.clone();
        thread::spawn(move || {
            let mensaje = format!("Worker #{worker_id} completó su lote");
            tx_clon.send(mensaje).expect("Canal cerrado");
        });
    }

    // Importante: soltar el `tx` original para que el bucle `for msg in rx` sepa cuándo cerrar
    drop(tx);

    for recibido in rx {
        println!("Recibido -> {recibido}");
    }
}
```

### Hilos con préstamo de pila (`thread::scope`)

Si solo necesitas que varios hilos lean datos locales del *Stack* y terminen antes de seguir, `thread::scope` (estándar desde Rust 1.63) evita clonar o usar `Arc`:

```rust
use std::thread;

fn main() {
    let datos = [2, 4, 6, 8, 10, 12];
    let (izq, der) = datos.split_at(datos.len() / 2);

    let total = thread::scope(|s| {
        let h1 = s.spawn(|| izq.iter().sum::<i32>());
        let h2 = s.spawn(|| der.iter().sum::<i32>());
        h1.join().unwrap() + h2.join().unwrap()
    });

    println!("Total con thread::scope: {total}");
}
```

> ==**💡 Regla práctica:** cuando un canal `mpsc` queda esperando indefinidamente al iterar sobre `rx`, revisa que hayas hecho `drop(tx)` del transmisor original tras clonar para los workers. El canal solo se cierra cuando **todos** los `Sender` salen de ámbito.==
