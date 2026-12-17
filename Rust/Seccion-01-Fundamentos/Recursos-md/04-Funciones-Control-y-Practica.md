# 04 · Funciones, Control de Flujo y Práctica

Rust es un lenguaje **orientado a expresiones**: casi todos los bloques (`if`, `loop`, `match`, `{ ... }`) evalúan y devuelven un valor.

![Funciones, Control de Flujo, Option y Result](../img/04-funciones-control-flujo.jpg)

## 1. Funciones: Sentencias vs Expresiones

- Los parámetros y el tipo de retorno (`-> Tipo`) **siempre llevan tipo explícito**.
- La **última línea sin punto y coma (`;`)** es el valor de retorno. Si pones `;`, se convierte en sentencia y devuelve `()` (unit).

```rust
fn doble(n: i32) -> i32 {
    n * 2 // Sin ';': retorna el resultado
}

fn clasificar(nota: u8) -> &'static str {
    match nota {
        18..=20 => "Sobresaliente",
        14..=17 => "Aprobado",
        11..=13 => "Regular",
        _ => "Repasar", // '_' cubre todos los demás casos (exhaustivo)
    }
}
```

## 2. Control de flujo idiomático

```rust
fn main() {
    // 1. `if` como expresión (ambas ramas devuelven el mismo tipo)
    let activo = true;
    let estado = if activo { "ON" } else { "OFF" };

    // 2. `for` con rangos (la forma más segura y usada en Rust)
    let mut suma = 0;
    for n in 1..=5 {
        suma += n; // 1 + 2 + 3 + 4 + 5 = 15
    }

    // 3. `Option<T>`: en Rust NO existe `null`
    let numeros = [10, 20, 30];
    match numeros.get(1) {
        Some(valor) => println!("Encontrado: {valor} | estado={estado} | suma={suma}"),
        None => println!("Índice fuera de rango"),
    }
}
```

## 3. Errores sin excepciones: `Option` y `Result`

| Tipo | Variantes | Para qué sirve |
|---|---|---|
| `Option<T>` | `Some(T)` / `None` | Un valor que puede existir o estar ausente (reemplaza a `null`) |
| `Result<T, E>` | `Ok(T)` / `Err(E)` | Una operación que puede fallar (leer archivo, parsear texto, red) |

## 4. Mini-Práctica de la Clase 1 (en tu proyecto Cargo)

Crea un proyecto `cargo new practica_clase1` y resuelve estos 3 retos en `src/main.rs`:

1. **Conversor de temperatura (`f64`):**
   - Crea `fn celsius_a_fahrenheit(c: f64) -> f64` retornando con expresión sin `;`.
   - Prueba con `0.0`, `25.0` y `100.0`.
2. **Contador de palabras con Borrowing (`&str`):**
   - Crea `fn contar_palabras(texto: &str) -> usize` usando `texto.split_whitespace().count()`.
   - Pasa un `String` dos veces prestado (`&frase`) sin provocar error de *move*.
3. **División segura con `Option<f64>`:**
   - Crea `fn dividir(a: f64, b: f64) -> Option<f64>`: devuelve `None` si `b == 0.0`, o `Some(a / b)`.
   - Imprime el resultado usando `match`.

> ==**💡 Regla práctica:** cuando resuelvas los retos, ejecuta `cargo test` y `cargo clippy`. Si `clippy` te sugiere simplificar un `if` o usar `&str` en vez de `&String`, hazle caso: así adquieres estilo Rust idiomático desde el día 1.==
