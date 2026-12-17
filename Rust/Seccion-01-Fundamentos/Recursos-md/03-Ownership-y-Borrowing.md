# 03 · Ownership, Move y Borrowing

**Ownership** es la idea central de Rust: el compilador decide exactamente cuándo se libera la memoria en tiempo de compilación, **sin Garbage Collector** y sin `free()` manual.

![Ownership, Move y Borrowing en Rust](../img/03-ownership-move-borrowing.jpg)

## 1. Las 3 reglas de oro de Ownership

1. Cada valor en Rust tiene un único **dueño (*owner*)**.
2. Solo puede existir **un dueño a la vez**.
3. Cuando el dueño sale de su alcance (*scope* `}`), el valor se libera automáticamente (`drop`).

## 2. Stack (`Copy`) vs Heap (`Move`)

- Tipos simples de tamaño fijo (`i32`, `f64`, `bool`, `char`) viven en el **Stack** y se **copian** (`Copy`).
- Tipos dinámicos como `String` o `Vec<T>` guardan sus datos en el **Heap** y al asignarlos se **mueven** (*Move*).

```rust
fn main() {
    // COPY (Stack): ambos siguen siendo válidos
    let a = 10;
    let b = a;
    println!("a={a}, b={b}");

    // MOVE (Heap): la propiedad pasa de s1 a s2
    let s1 = String::from("Rust");
    let s2 = s1;
    // println!("{s1}"); // ❌ Error E0382: borrow of moved value `s1`
    println!("s2={s2}");

    // Si realmente quieres duplicar en Heap, hazlo explícito:
    let s3 = s2.clone();
    println!("s2={s2}, s3={s3}");
}
```

## 3. Borrowing (Préstamos con `&` y `&mut`)

En lugar de mover la propiedad, puedes **prestar** una referencia:

```rust
fn medir(texto: &String) -> usize {
    texto.len() // Solo lee, no toma propiedad
}

fn agregar_exclamacion(texto: &mut String) {
    texto.push('!'); // Modifica el valor prestado
}

fn main() {
    let mut saludo = String::from("Hola Rust");
    let largo = medir(&saludo);          // Préstamo inmutable (&)
    agregar_exclamacion(&mut saludo);    // Préstamo mutable (&mut)
    println!("{saludo} (antes medía {largo})");
}
```

### Regla del Borrow Checker

En un mismo ámbito puedes tener **una de estas dos opciones, nunca ambas a la vez**:
- **Infinitas referencias inmutables (`&T`)** (solo lectura), **O**
- **Una única referencia mutable (`&mut T`)** (escritura exclusiva).

```mermaid
flowchart TD
    V["Valor en Heap (ej. String)"] --> Q{"¿Cómo lo pasas?"}
    Q -->|"Por valor (s)"| M["Move: transfiere dueño (origen inválido)"]
    Q -->|"Referencia (&s)"| R["Borrow inmutable: N lectores simultáneos"]
    Q -->|"Referencia (&mut s)"| W["Borrow mutable: 1 solo escritor exclusivo"]

    classDef val fill:#1e293b,stroke:#0f172a,color:#fff
    classDef move fill:#ea580c,stroke:#9a3412,color:#fff
    classDef read fill:#1e88e5,stroke:#0d47a1,color:#fff
    classDef write fill:#2e7d32,stroke:#1b5e20,color:#fff

    class V val
    class M move
    class R read
    class W write
```

> ==**💡 Truco mental para no pelearte con el compilador:** al diseñar funciones, empieza siempre pidiendo **`&str` / `&T`** (préstamo de lectura). Pide **`&mut T`** solo si vas a modificarlo, y pide propiedad (**`String` / `T`**) solo si la función necesita quedarse con el dato o consumirlo.==
