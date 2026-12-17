# 04 · Smart Pointers y Memoria Avanzada

Un **Smart Pointer** es un `struct` que actúa como referencia (`Deref`) y limpia sus recursos automáticamente al salir de ámbito (`Drop`), pero aporta capacidades extra sobre la propiedad de los datos en el **Heap**.

![Smart Pointers en Rust: Box, Rc y RefCell](../img/04-smart-pointers-memoria.jpg)

## 1. `Box<T>`: dueño único en el Heap (tipos recursivos y `dyn Trait`)

Rust necesita conocer el tamaño de cada tipo en compilación. Un tipo recursivo tendría tamaño infinito a menos que rompas la indirección con `Box<T>` (un puntero de tamaño fijo):

```rust
#[derive(Debug)]
enum Lista {
    Nodo(i32, Box<Lista>),
    Vacia,
}

fn sumar_lista(lista: &Lista) -> i32 {
    match lista {
        Lista::Nodo(valor, siguiente) => valor + sumar_lista(siguiente),
        Lista::Vacia => 0,
    }
}

fn main() {
    let lista = Lista::Nodo(
        10,
        Box::new(Lista::Nodo(20, Box::new(Lista::Nodo(30, Box::new(Lista::Vacia))))),
    );
    println!("Suma de lista recursiva = {}", sumar_lista(&lista));
}
```

## 2. `Rc<T>`: propiedad compartida en un solo hilo (*Reference Counted*)

Cuando **varias estructuras necesitan ser dueñas** del mismo dato inmutable (sin clonar el contenido), `Rc::clone(&x)` solo incrementa un contador entero (baratísimo) y libera la memoria cuando el contador llega a `0`:

```rust
use std::rc::Rc;

fn main() {
    let config = Rc::new(String::from("modo=produccion"));
    let modulo_a = Rc::clone(&config);
    let modulo_b = Rc::clone(&config);

    println!("Dueños activos: {}", Rc::strong_count(&config)); // 3
    println!("A: {modulo_a} | B: {modulo_b}");
    drop(modulo_b);
    println!("Tras soltar B, dueños activos: {}", Rc::strong_count(&config)); // 2
}
```

## 3. `RefCell<T>` y el patrón `Rc<RefCell<T>>` (mutabilidad interior)

`RefCell<T>` mueve la verificación del *Borrow Checker* de tiempo de compilación a **tiempo de ejecución** (`.borrow()` / `.borrow_mut()`). Combinado con `Rc<T>`, permite que múltiples dueños modifiquen un mismo estado en un solo hilo:

```rust
use std::cell::RefCell;
use std::rc::Rc;

fn main() {
    let saldo_compartido = Rc::new(RefCell::new(100.0_f64));
    let cajero_a = Rc::clone(&saldo_compartido);
    let cajero_b = Rc::clone(&saldo_compartido);

    *cajero_a.borrow_mut() += 50.0;
    *cajero_b.borrow_mut() -= 20.0;

    println!("Saldo final compartido: {:.2}", saldo_compartido.borrow());
}
```

### Guía rápida de elección (1 hilo)

| Smart Pointer | Dueños | Mutabilidad | Chequeo de *borrow* | Cuándo usarlo |
|---|---|---|---|---|
| `Box<T>` | 1 | Inmutable o mutable | Compilación | Tipos recursivos, datos grandes en Heap, `Box<dyn Trait>` |
| `Rc<T>` | N (1 hilo) | Solo lectura | Compilación | Grafos, árboles, configuración compartida en 1 hilo |
| `RefCell<T>` | 1 | Mutabilidad interior | **Runtime** (`panic!` si violas regla) | Mocks en tests, mutar detrás de `&self` |
| `Rc<RefCell<T>>` | N (1 hilo) | Compartida y mutable | **Runtime** | Estado compartido mutable en un solo hilo |

> ==**💡 Regla práctica:** usa `Box<T>` primero cuando necesites Heap simple. Recurre a `Rc<RefCell<T>>` solo cuando el modelo de dominio realmente exija múltiples dueños mutables en un solo hilo (para múltiples hilos usarás `Arc<Mutex<T>>` en la **Sección 4**).==
