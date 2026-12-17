# 01 · Lifetimes y Referencias (`'a`)

Un **lifetime** (`'a`) no cambia cuánto vive un valor en memoria: solo **describe al compilador la relación entre los tiempos de vida de varias referencias** para garantizar que jamás devuelvas una referencia colgante (*dangling reference*).

![Lifetimes y referencias siempre válidas](../img/01-lifetimes-y-referencias.jpg)

## 1. ¿Cuándo necesitas escribir `'a`?

Cuando una función recibe **dos o más referencias** y devuelve una referencia, Rust no puede adivinar cuál de las entradas respalda la salida. Ahí anotas `'a`:

```rust
// La referencia devuelta vivirá al menos tanto como el MENOR alcance entre `x` e `y`
fn mas_largo<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() >= y.len() { x } else { y }
}

fn main() {
    let externo = String::from("Rust moderno y seguro");
    {
        let interno = String::from("Cargo");
        let ganador = mas_largo(externo.as_str(), interno.as_str());
        println!("Más largo: '{ganador}'"); // Válido mientras `interno` siga vivo
    }
}
```

## 2. Lifetimes en `struct` (cuando un struct guarda referencias)

Si un `struct` almacena una referencia (`&str`, `&[T]`), debe llevar `<'a>` para garantizar que la instancia del `struct` **no sobreviva** al dato prestado:

```rust
struct Extracto<'a> {
    primera_frase: &'a str,
}

impl<'a> Extracto<'a> {
    fn longitud(&self) -> usize {
        self.primera_frase.len()
    }

    fn anunciar(&self, prefijo: &str) -> &str {
        println!("{prefijo}: {}", self.primera_frase);
        self.primera_frase // El compilador infiere el lifetime de `&self`
    }
}

fn main() {
    let texto = String::from("Rust elimina punteros nulos. También evita data races.");
    let frase = texto.split('.').next().unwrap_or("");
    let vista = Extracto { primera_frase: frase };

    let salida = vista.anunciar("Destacado");
    println!("Largo={} | '{salida}'", vista.longitud());
}
```

## 3. Reglas de elisión y `'static`

En ~90% de las funciones NO escribes `'a` porque el compilador aplica **3 reglas automáticas de elisión**:

| Regla | Qué hace el compilador | Ejemplo sin escribir `'a` |
|---|---|---|
| 1. Cada parámetro referencia tiene su propio lifetime | `fn f(x: &str, y: &str)` → `fn f<'a, 'b>(...)` | Automático |
| 2. Si hay exactamente 1 referencia de entrada | Su lifetime se asigna a la salida | `fn primera(s: &str) -> &str` |
| 3. Si es un método con `&self` o `&mut self` | El lifetime de `self` se asigna a la salida | `fn nombre(&self) -> &str` |

- **`'static`** significa que la referencia puede vivir durante **toda la ejecución del programa** (por ejemplo, todos los literales `let s: &'static str = "hola";`). No lo uses para "silenciar" errores del compilador si en realidad solo necesitas devolver un `String` propio.

> ==**💡 Regla práctica:** si un *lifetime* se vuelve complicado en un `struct`, pregúntate: *"¿Este struct necesita prestar datos (`&'a str`) o debería ser dueño de ellos (`String`)?"*. Ser dueño simplifica enormemente el diseño cuando el costo de clonar es despreciable.==
