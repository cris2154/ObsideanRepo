# 03 · Macros, `unsafe` y Rendimiento *Zero-Copy*

Cuando dominas lo esencial de Rust, tres herramientas elevan tu código al siguiente nivel: **macros** para eliminar repetición en compilación, **optimizaciones *zero-copy*** para evitar asignaciones innecesarias, y entender los límites exactos de **`unsafe`**.

![Macros, Unsafe y Rendimiento Zero-Copy en Rust](../img/03-macros-unsafe-rendimiento.jpg)

## 1. Macros declarativas (`macro_rules!`)

A diferencia de las funciones, las macros se expanden a código Rust **antes de la verificación de tipos** y aceptan número variable de argumentos (como `vec![]` o `println!`):

```rust
use std::collections::HashMap;

// Crea un HashMap literal al estilo `vec![...]`
macro_rules! mapa {
    ( $( $clave:expr => $valor:expr ),* $(,)? ) => {{
        let mut m = HashMap::new();
        $( m.insert($clave, $valor); )*
        m
    }};
}

fn main() {
    let puertos = mapa! {
        "http" => 80,
        "https" => 443,
        "postgres" => 5432,
    };
    println!("Puertos: {puertos:?}");
}
```

## 2. Rendimiento *Zero-Copy*: `Cow<'a, str>` y `with_capacity`

`Cow<'a, str>` (*Clone on Write*) evita clonar un `String` en el caso común (cuando el texto no necesita cambios) y **solo asigna en Heap si realmente hay que modificarlo**:

```rust
use std::borrow::Cow;

fn limpiar_espacios_internos(texto: &str) -> Cow<'_, str> {
    if !texto.contains("  ") {
        Cow::Borrowed(texto) // 0 asignaciones en Heap
    } else {
        let limpio = texto.split_whitespace().collect::<Vec<_>>().join(" ");
        Cow::Owned(limpio)   // Solo asigna cuando hace falta
    }
}

fn main() {
    let a = limpiar_espacios_internos("Rust rápido");
    let b = limpiar_espacios_internos("Rust   muy    rápido");

    println!("a (prestado={}): '{a}'", matches!(a, Cow::Borrowed(_)));
    println!("b (propio={}):   '{b}'", matches!(b, Cow::Owned(_)));

    // Preasignar capacidad evita realocaciones sucesivas en el Heap
    let mut buffer = Vec::with_capacity(100);
    for i in 0..100 {
        buffer.push(i);
    }
    println!("Len={} | Cap={}", buffer.len(), buffer.capacity());
}
```

## 3. ¿Cuándo existe `unsafe` (y cómo encapsularlo)?

`unsafe` **no desactiva el Borrow Checker**: solo habilita 5 operaciones de bajo nivel (desreferenciar punteros crudos `*const T`/`*mut T`, llamar funciones C vía FFI, acceder a `static mut`, traits `unsafe`, y `union`).

| Regla de oro para `unsafe` | Detalle |
|---|---|
| 1. Evítalo por defecto | 99% del código de negocio en Rust es 100% *safe* |
| 2. Mide antes de optimizar | Compila siempre con `cargo build --release` antes de asumir lentitud |
| 3. Encapsúlalo | Si usas FFI o punteros crudos, rodéalo de una API pública segura y documenta el bloque con `// SAFETY: ...` |

> ==**💡 Regla práctica:** nunca evalúes rendimiento en modo `debug` (`cargo run`), porque el modo debug incluye comprobaciones extra y desactiva optimizaciones LLVM. Usa **`cargo run --release`** y prefiere iteradores, `&str`, `Cow` y `Vec::with_capacity` antes de pensar en `unsafe`.==
