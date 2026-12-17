# 02 · Variables, Mutabilidad, Shadowing y Tipos

En Rust, **todas las variables son inmutables por defecto**. Si algo va a cambiar de valor, debes declararlo de forma explícita con `mut`. Eso evita bugs silenciosos y facilita razonar sobre concurrencia.

![Variables, Mutabilidad, Shadowing y Tipos](../img/02-variables-mutabilidad-tipos.jpg)

## 1. `let`, `let mut`, `const` y Shadowing

```rust
const MAX_INTENTOS: u32 = 3; // Constante: siempre lleva tipo explícito

fn main() {
    let nombre = "Rust";        // Inmutable (no se puede reasignar)
    let mut contador = 0;       // Mutable explícitamente
    contador += 1;

    // Shadowing: creas una NUEVA variable con el mismo nombre
    // Incluso puedes cambiar su tipo manteniendo la inmutabilidad
    let entrada = "42";
    let entrada: i32 = entrada.parse().expect("Debe ser un número");

    println!("{nombre} | contador={contador} | entrada={entrada} | max={MAX_INTENTOS}");
}
```

### Comparativa rápida

| Forma                     | ¿Puede cambiar valor? | ¿Puede cambiar tipo? | ¿Cuándo conviene?                                     |
| ------------------------- | --------------------- | -------------------- | ----------------------------------------------------- |
| `let x = ...`             | No                    | No                   | Valor por defecto en 90% de los casos                 |
| `let mut x = ...`         | Sí                    | No                   | Contadores, acumuladores, estado que muta             |
| `let x = ...` (shadowing) | Crea nueva variable   | **Sí**               | Transformar un valor paso a paso (ej. `&str` → `i32`) |
| `const X: T = ...`        | Nunca                 | No                   | Valores fijos conocidos en compilación                |

## 2. Tipos de datos principales

### Tipos escalares (un solo valor)

| Categoría         | Tipos comunes                                | Ejemplo                    |
| ----------------- | -------------------------------------------- | -------------------------- |
| Enteros con signo | `i8`, `i16`, `i32` (default), `i64`, `isize` | `let temp: i32 = -12;`     |
| Enteros sin signo | `u8`, `u16`, `u32`, `u64`, `usize` (índices) | `let edad: u8 = 25;`       |
| Flotantes         | `f32`, `f64` (default)                       | `let precio: f64 = 19.95;` |
| Booleano          | `bool`                                       | `let activo: bool = true;` |
| Carácter Unicode  | `char` (4 bytes, comillas simples)           | `let icono: char = '🦀';`  |

### Tipos compuestos (varios valores)

```rust
// Tupla: longitud fija, tipos distintos
let usuario: (&str, u8, bool) = ("Ana", 28, true);
let (nombre, edad, _) = usuario; // Destructuring
let primero = usuario.0;         // Acceso por índice

// Array: longitud fija en Stack, MISMO tipo
let notas: [i32; 4] = [15, 18, 20, 17];
let ceros = [0; 5]; // [0, 0, 0, 0, 0]
```

> ==**💡 Regla práctica:** Rust infiere casi todos los tipos automáticamente, pero **nunca hace conversiones implícitas peligrosas** (por ejemplo, no puedes sumar `i32` con `f64` sin convertir explícitamente). Si necesitas cambiar de texto a número, usa `.parse()` + *shadowing*.==
