# 🧪 Ejercicios Prácticos · Sección 1: Fundamentos de Rust

Pon a prueba todo lo visto en la **Sección 1** (`cargo`, variables, mutabilidad, *shadowing*, *ownership*, *borrowing*, funciones como expresiones, `match` y `Option<T>`). Intenta resolver cada reto en tu propio proyecto (`cargo new ejercicios_clase1`) **antes** de desplegar las pistas o soluciones.

> ⬅️ **Volver al índice:** [[Clase-01-Fundamentos-de-Rust.md|Clase 1 · Fundamentos de Rust]] · 🎨 **Mapa visual:** [[Clase-01-Mapa-de-Estudio.excalidraw]]

![Ruta de ejercicios de la Sección 1](img/ejercicios-clase-01.jpg)

---

## Reto 1 · Conversor de temperatura con constantes y expresiones (Básico)

**Conceptos:** `const`, `f64`, funciones orientadas a expresiones (sin `;`), `println!`.

**Enunciado:**
1. Declara dos constantes `f64`: `FACTOR_C_A_F` (`9.0 / 5.0`) y `OFFSET_F` (`32.0`).
2. Crea `fn celsius_a_fahrenheit(c: f64) -> f64` retornando el cálculo como expresión (sin `return` ni `;`).
3. Crea `fn describir_clima(c: f64) -> &'static str` usando `if / else if / else` como expresión:
   - `< 10.0` → `"Frío"`
   - `<= 25.0` → `"Templado"`
   - `> 25.0` → `"Caluroso"`
4. Imprime los resultados para `0.0`, `22.5` y `32.0`.

<details>
<summary>💡 Ver pista</summary>

En Rust, `if / else` devuelve un valor si todas sus ramas terminan en una expresión del mismo tipo (`&'static str`) y no llevan `;`.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
const FACTOR_C_A_F: f64 = 9.0 / 5.0;
const OFFSET_F: f64 = 32.0;

fn celsius_a_fahrenheit(c: f64) -> f64 {
    c * FACTOR_C_A_F + OFFSET_F
}

fn describir_clima(c: f64) -> &'static str {
    if c < 10.0 {
        "Frío"
    } else if c <= 25.0 {
        "Templado"
    } else {
        "Caluroso"
    }
}

fn main() {
    for c in [0.0, 22.5, 32.0] {
        let f = celsius_a_fahrenheit(c);
        let clima = describir_clima(c);
        println!("{c:.1} °C = {f:.1} °F ({clima})");
    }
}
```

</details>

---

## Reto 2 · Limpieza y conversión de datos con *Shadowing* (Básico)

**Conceptos:** `let` inmutable, *shadowing* cambiando de tipo, tuplas, `.trim()`, `.parse()`.

**Enunciado:**
Recibes el texto crudo `"  42  "` y el precio `" 19.50 "`.
1. Usa **shadowing** (sin usar `let mut`) para limpiar espacios y convertir:
   - `cantidad` de `&str` a `u32`.
   - `precio` de `&str` a `f64`.
2. Calcula el total (`cantidad as f64 * precio`) y guárdalo junto a la cantidad en una tupla `(u32, f64)`.
3. Desestructura la tupla en `let (unidades, total) = ...` e imprímela.

<details>
<summary>💡 Ver pista</summary>

Recuerda que Rust no multiplica `u32` por `f64` implícitamente: convierte explícitamente con `f64::from(cantidad)` o `cantidad as f64`.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
fn main() {
    let cantidad = "  42  ";
    let cantidad: u32 = cantidad.trim().parse().expect("Cantidad inválida");

    let precio = " 19.50 ";
    let precio: f64 = precio.trim().parse().expect("Precio inválido");

    let resumen: (u32, f64) = (cantidad, f64::from(cantidad) * precio);
    let (unidades, total) = resumen;

    println!("Unidades: {unidades} | Total: S/ {total:.2}");
}
```

</details>

---

## Reto 3 · Evitar errores de *Move* usando *Borrowing* `&str` (Intermedio)

**Conceptos:** Ownership, *Move* en `String`, préstamos inmutables `&str`, múltiples lectores simultáneos.

**Enunciado:**
1. Crea `fn contar_palabras(texto: &str) -> usize` que cuente cuántas palabras separadas por espacios hay.
2. Crea `fn longitud_sin_espacios(texto: &str) -> usize` que cuente los caracteres ignorando espacios (`texto.chars().filter(|c| !c.is_whitespace()).count()`).
3. En `main()`, crea un `String` llamado `frase`, llama a **ambas** funciones prestándolo (`&frase`) y al final imprime `frase` completa demostrando que nunca perdiste su propiedad.

<details>
<summary>💡 Ver pista</summary>

Un `&String` se convierte automáticamente (*deref coercion*) en `&str`. Así puedes prestar `&frase` tantas veces como quieras sin usar `.clone()`.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
fn contar_palabras(texto: &str) -> usize {
    texto.split_whitespace().count()
}

fn longitud_sin_espacios(texto: &str) -> usize {
    texto.chars().filter(|c| !c.is_whitespace()).count()
}

fn main() {
    let frase = String::from("Rust protege tu memoria sin Garbage Collector");
    let palabras = contar_palabras(&frase);
    let letras = longitud_sin_espacios(&frase);

    println!("Frase: '{frase}'");
    println!("Palabras: {palabras} | Caracteres sin espacios: {letras}");
}
```

</details>

---

## Reto 4 · Normalizar texto en sitio con `&mut String` (Intermedio)

**Conceptos:** `let mut`, préstamo mutable exclusivo `&mut String`, regla del *Borrow Checker*.

**Enunciado:**
1. Crea `fn formatear_titulo(texto: &mut String)` que:
   - Reemplace su contenido por una versión sin espacios sobrantes al inicio/fin y en mayúsculas (`*texto = texto.trim().to_uppercase();`).
   - Agregue `" [RUST]"` al final usando `.push_str(...)`.
2. En `main()`, crea `let mut titulo = String::from("   clase 1 fundamentos  ");`, lee su longitud inicial con un préstamo inmutable, luego muta el título con `formatear_titulo(&mut titulo)` y muestra el antes y el después.

<details>
<summary>💡 Ver pista</summary>

Asegúrate de terminar de usar la referencia inmutable (`&titulo`) **antes** de pedir la referencia mutable (`&mut titulo`) para respetar la regla del *Borrow Checker*.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
fn formatear_titulo(texto: &mut String) {
    *texto = texto.trim().to_uppercase();
    texto.push_str(" [RUST]");
}

fn main() {
    let mut titulo = String::from("   clase 1 fundamentos  ");
    let largo_inicial = titulo.len(); // Préstamo inmutable termina aquí

    formatear_titulo(&mut titulo);    // Préstamo mutable exclusivo
    println!("Antes: {largo_inicial} bytes | Después: '{titulo}'");
}
```

</details>

---

## Reto 5 · Calculadora segura con `match`, rangos y `Option<f64>` (Integrador)

**Conceptos:** `match`, `Option<T>` (`Some` / `None`), funciones, arrays, bucles `for`.

**Enunciado:**
1. Crea `fn operar(op: char, a: f64, b: f64) -> Option<f64>` que soporte:
   - `'+'`, `'-'`, `'*'` → `Some(...)`
   - `'/'` → `None` si `b == 0.0`, de lo contrario `Some(a / b)`
   - cualquier otro carácter → `None`
2. Crea un array de pruebas `[('+', 10.0, 5.0), ('/', 9.0, 3.0), ('/', 8.0, 0.0), ('%', 4.0, 2.0)]`.
3. Recórrelo con `for (op, a, b) in pruebas` e imprime el resultado con `match` diferenciando éxito de operación inválida.

<details>
<summary>💡 Ver pista</summary>

Puedes usar un *match guard* en la rama de división: `'/' if b != 0.0 => Some(a / b),` y dejar que `_ => None` cubra tanto la división por cero como operadores desconocidos.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
fn operar(op: char, a: f64, b: f64) -> Option<f64> {
    match op {
        '+' => Some(a + b),
        '-' => Some(a - b),
        '*' => Some(a * b),
        '/' if b != 0.0 => Some(a / b),
        _ => None,
    }
}

fn main() {
    let pruebas = [
        ('+', 10.0, 5.0),
        ('/', 9.0, 3.0),
        ('/', 8.0, 0.0),
        ('%', 4.0, 2.0),
    ];

    for (op, a, b) in pruebas {
        match operar(op, a, b) {
            Some(res) => println!("{a} {op} {b} = {res:.2}"),
            None => println!("{a} {op} {b} -> operación inválida o división por cero"),
        }
    }
}
```

</details>

---

## Checklist de avance (Sección 1)

- [ ] Reto 1: Conversor con `const` y expresiones
- [ ] Reto 2: *Shadowing* y desestructuración de tuplas
- [ ] Reto 3: Múltiples préstamos `&str` sin *move*
- [ ] Reto 4: Mutación controlada con `&mut String`
- [ ] Reto 5: Calculadora segura con `match` y `Option<f64>`
