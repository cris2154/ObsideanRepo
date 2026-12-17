# 🧪 Ejercicios Prácticos · Sección 2: Estructuras y Abstracciones

Pon a prueba lo aprendido en la **Sección 2** (`struct`, `impl`, `&self`/`&mut self`/`self`, `enum` con datos, `Result<T, E>` + `?`, `Vec`, `String`, `HashMap`, *slices*, `trait`, genéricos, módulos y `cargo test`). Crea `cargo new ejercicios_clase2` e intenta resolver cada reto antes de mirar la solución.

> ⬅️ **Volver al índice:** [[Clase-02-Estructuras-y-Abstracciones.md|Clase 2 · Estructuras y Abstracciones]] · 🎨 **Mapa visual:** [[Clase-02-Mapa-de-Estudio.excalidraw]]

![Ruta de ejercicios de la Sección 2](img/ejercicios-clase-02.jpg)

---

## Reto 1 · Cuenta bancaria con `struct`, `impl` y `Result` (Básico)

**Conceptos:** `struct`, `impl`, `&self`, `&mut self`, `self`, `Result<T, E>`.

**Enunciado:**
1. Crea `struct Cuenta { titular: String, saldo: f64 }` con `#[derive(Debug)]`.
2. Implementa:
   - `Cuenta::nueva(titular: &str, saldo_inicial: f64) -> Self`
   - `saldo(&self) -> f64`
   - `depositar(&mut self, monto: f64) -> Result<(), String>` (rechaza `monto <= 0.0`)
   - `retirar(&mut self, monto: f64) -> Result<f64, String>` (rechaza `monto <= 0.0` o `monto > self.saldo`, devuelve el nuevo saldo)
   - `cerrar(self) -> (String, f64)` (consume la cuenta y devuelve titular y saldo final)

<details>
<summary>💡 Ver pista</summary>

En `retirar`, valida primero los errores con `return Err(...)` y al final resta el monto y devuelve `Ok(self.saldo)`.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
#[derive(Debug)]
struct Cuenta {
    titular: String,
    saldo: f64,
}

impl Cuenta {
    fn nueva(titular: &str, saldo_inicial: f64) -> Self {
        Self {
            titular: String::from(titular),
            saldo: saldo_inicial.max(0.0),
        }
    }

    fn saldo(&self) -> f64 {
        self.saldo
    }

    fn depositar(&mut self, monto: f64) -> Result<(), String> {
        if monto <= 0.0 {
            return Err(String::from("El depósito debe ser mayor a 0"));
        }
        self.saldo += monto;
        Ok(())
    }

    fn retirar(&mut self, monto: f64) -> Result<f64, String> {
        if monto <= 0.0 {
            return Err(String::from("El retiro debe ser mayor a 0"));
        }
        if monto > self.saldo {
            return Err(format!("Fondos insuficientes (saldo: {:.2})", self.saldo));
        }
        self.saldo -= monto;
        Ok(self.saldo)
    }

    fn cerrar(self) -> (String, f64) {
        (self.titular, self.saldo)
    }
}

fn main() {
    let mut c = Cuenta::nueva("Lucía", 150.0);
    c.depositar(50.0).expect("depósito válido");
    println!("Saldo actual: {:.2}", c.saldo());

    match c.retirar(300.0) {
        Ok(nuevo) => println!("Nuevo saldo: {nuevo:.2}"),
        Err(e) => println!("Operación rechazada: {e}"),
    }

    let (titular, saldo_final) = c.cerrar();
    println!("Cuenta cerrada -> {titular}: S/ {saldo_final:.2}");
}
```

</details>

---

## Reto 2 · Parser de comandos con `enum`, `match` y operador `?` (Básico)

**Conceptos:** `enum` con datos, `match` exhaustivo, `Result<T, E>`, operador `?`.

**Enunciado:**
1. Define `enum Comando { Agregar(String), Completar(usize), Salir }`.
2. Crea `fn parsear_comando(linea: &str) -> Result<Comando, String>` que acepte:
   - `"salir"` → `Ok(Comando::Salir)`
   - `"agregar <texto>"` → `Ok(Comando::Agregar(texto))` (si falta texto, `Err`)
   - `"completar <id>"` → parsea `<id>` a `usize` usando `?` con `.map_err(...)`
   - cualquier otro formato → `Err`
3. Prueba con `"agregar Estudiar Rust"`, `"completar 2"`, `"completar abc"` y `"salir"`.

<details>
<summary>💡 Ver pista</summary>

Usa `linea.trim().split_once(' ')` o `match` sobre la primera palabra y el resto para separar el comando de su argumento de forma limpia.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
#[derive(Debug)]
enum Comando {
    Agregar(String),
    Completar(usize),
    Salir,
}

fn parsear_comando(linea: &str) -> Result<Comando, String> {
    let limpia = linea.trim();
    if limpia == "salir" {
        return Ok(Comando::Salir);
    }

    let (accion, arg) = limpia
        .split_once(' ')
        .ok_or_else(|| format!("Comando incompleto o desconocido: '{limpia}'"))?;

    match accion {
        "agregar" if !arg.trim().is_empty() => Ok(Comando::Agregar(arg.trim().to_string())),
        "completar" => {
            let id: usize = arg
                .trim()
                .parse()
                .map_err(|_| format!("ID inválido: '{arg}'"))?;
            Ok(Comando::Completar(id))
        }
        _ => Err(format!("Acción no reconocida: '{accion}'")),
    }
}

fn main() {
    for entrada in ["agregar Estudiar Rust", "completar 2", "completar abc", "salir"] {
        match parsear_comando(entrada) {
            Ok(Comando::Agregar(texto)) => println!("OK  -> Agregar tarea: '{texto}'"),
            Ok(Comando::Completar(id)) => println!("OK  -> Completar tarea #{id}"),
            Ok(Comando::Salir) => println!("OK  -> Salir"),
            Err(err) => println!("ERR -> {err}"),
        }
    }
}
```

</details>

---

## Reto 3 · Estadísticas sobre *slices* `&[i32]` sin copiar memoria (Intermedio)

**Conceptos:** `Vec<i32>`, *slices* `&[i32]`, `Option`, préstamo sin asignaciones extra.

**Enunciado:**
1. Crea `fn resumen_slice(datos: &[i32]) -> Option<(i32, i32, f64)>` que devuelva `Some((min, max, promedio))` o `None` si el *slice* está vacío.
2. En `main()`, crea un `Vec<i32>` con 6 valores y llama a `resumen_slice` sobre:
   - El vector completo (`&datos`)
   - La primera mitad (`&datos[..3]`)
   - Un array fijo (`&[10, 20, 30]`)
   - Un *slice* vacío (`&[]`)

<details>
<summary>💡 Ver pista</summary>

Si la firma recibe `&[i32]`, acepta tanto `&Vec<i32>` como `&[i32; N]` y rangos `&datos[a..b]` sin cambiar una sola línea.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
fn resumen_slice(datos: &[i32]) -> Option<(i32, i32, f64)> {
    let primero = *datos.first()?;
    let mut min = primero;
    let mut max = primero;
    let mut suma: i64 = 0;

    for &n in datos {
        if n < min {
            min = n;
        }
        if n > max {
            max = n;
        }
        suma += i64::from(n);
    }

    let promedio = suma as f64 / datos.len() as f64;
    Some((min, max, promedio))
}

fn main() {
    let datos = vec![12, 18, 15, 20, 11, 17];
    let fijo = [10, 20, 30];

    println!("Completo: {:?}", resumen_slice(&datos));
    println!("Primera mitad: {:?}", resumen_slice(&datos[..3]));
    println!("Array fijo: {:?}", resumen_slice(&fijo));
    println!("Vacío: {:?}", resumen_slice(&[]));
}
```

</details>

---

## Reto 4 · Índice de frecuencias con `HashMap` y `.entry()` (Intermedio)

**Conceptos:** `HashMap<String, usize>`, `.entry().or_insert()`, `&str`, normalización de texto.

**Enunciado:**
1. Crea `fn contar_palabras(texto: &str) -> HashMap<String, usize>` que:
   - Separe por espacios, limpie signos simples (`,`, `.`, `!`, `?`) y pase a minúsculas.
   - Ignore cadenas vacías y cuente con `.entry(...).or_insert(0)`.
2. Crea `fn palabra_mas_frecuente(mapa: &HashMap<String, usize>) -> Option<(&str, usize)>` que devuelva la palabra con mayor conteo.

<details>
<summary>💡 Ver pista</summary>

Usa `.trim_matches(|c: char| !c.is_alphanumeric())` para limpiar puntuación sin complicarte con regex.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
use std::collections::HashMap;

fn contar_palabras(texto: &str) -> HashMap<String, usize> {
    let mut mapa = HashMap::new();
    for raw in texto.split_whitespace() {
        let limpia = raw
            .trim_matches(|c: char| !c.is_alphanumeric())
            .to_lowercase();
        if !limpia.is_empty() {
            *mapa.entry(limpia).or_insert(0) += 1;
        }
    }
    mapa
}

fn palabra_mas_frecuente(mapa: &HashMap<String, usize>) -> Option<(&str, usize)> {
    mapa.iter()
        .max_by_key(|(_, &count)| count)
        .map(|(k, &v)| (k.as_str(), v))
}

fn main() {
    let texto = "Rust es rápido, Rust es seguro; ¡aprender Rust vale la pena!";
    let conteo = contar_palabras(texto);
    println!("Conteo: {conteo:?}");
    println!("Top palabra: {:?}", palabra_mas_frecuente(&conteo));
}
```

</details>

---

## Reto 5 · Catálogo polimórfico con `trait`, genéricos, `mod` y `cargo test` (Integrador)

**Conceptos:** `trait`, genéricos `<T: Trait>`, `mod` + `pub`, `#[cfg(test)]`, `assert_eq!`.

**Enunciado:**
1. Dentro de un módulo `mod catalogo`:
   - Define `pub trait Etiquetable { fn etiqueta(&self) -> String; fn precio(&self) -> f64; }`.
   - Crea dos *structs* públicos: `Libro { pub titulo: String, pub precio: f64 }` y `Curso { pub nombre: String, pub horas: u16, pub precio: f64 }`.
   - Implementa `Etiquetable` en ambos.
   - Crea una función genérica `pub fn total_lote<T: Etiquetable>(items: &[T]) -> f64`.
2. Escribe al menos **2 tests unitarios** en `#[cfg(test)] mod tests` validando `etiqueta()` y `total_lote()`.

<details>
<summary>💡 Ver pista</summary>

Si los campos del `struct` son `pub`, puedes instanciarlos desde fuera del módulo; si prefieres encapsularlos, agrega constructores `pub fn nuevo(...)`.

</details>

<details>
<summary>✅ Ver solución en Rust (ejecutable con `cargo test`)</summary>

```rust
pub mod catalogo {
    pub trait Etiquetable {
        fn etiqueta(&self) -> String;
        fn precio(&self) -> f64;
    }

    pub struct Libro {
        pub titulo: String,
        pub precio: f64,
    }

    pub struct Curso {
        pub nombre: String,
        pub horas: u16,
        pub precio: f64,
    }

    impl Etiquetable for Libro {
        fn etiqueta(&self) -> String {
            format!("[Libro] {}", self.titulo)
        }
        fn precio(&self) -> f64 {
            self.precio
        }
    }

    impl Etiquetable for Curso {
        fn etiqueta(&self) -> String {
            format!("[Curso {}h] {}", self.horas, self.nombre)
        }
        fn precio(&self) -> f64 {
            self.precio
        }
    }

    pub fn total_lote<T: Etiquetable>(items: &[T]) -> f64 {
        items.iter().map(Etiquetable::precio).sum()
    }
}

#[cfg(test)]
mod tests {
    use super::catalogo::{total_lote, Curso, Etiquetable, Libro};

    #[test]
    fn formatea_etiquetas() {
        let l = Libro { titulo: String::from("The Rust Book"), precio: 0.0 };
        let c = Curso { nombre: String::from("Rust Práctico"), horas: 12, precio: 49.5 };
        assert_eq!(l.etiqueta(), "[Libro] The Rust Book");
        assert_eq!(c.etiqueta(), "[Curso 12h] Rust Práctico");
    }

    #[test]
    fn suma_total_de_slice_generico() {
        let cursos = [
            Curso { nombre: String::from("Base"), horas: 6, precio: 30.0 },
            Curso { nombre: String::from("Avanzado"), horas: 10, precio: 50.0 },
        ];
        assert_eq!(total_lote(&cursos), 80.0);
    }
}
```

</details>

---

## Checklist de avance (Sección 2)

- [ ] Reto 1: Cuenta bancaria con `impl` y `Result`
- [ ] Reto 2: Parser de comandos con `enum`, `match` y `?`
- [ ] Reto 3: Estadísticas sobre `&[i32]` sin copiar
- [ ] Reto 4: Frecuencias con `HashMap` y `.entry()`
- [ ] Reto 5: Módulo `catalogo` con `trait`, genéricos y tests
