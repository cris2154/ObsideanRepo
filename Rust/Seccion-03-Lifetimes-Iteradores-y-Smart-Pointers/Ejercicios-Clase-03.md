# 🧪 Ejercicios Prácticos · Sección 3: Lifetimes, Iteradores y Smart Pointers

Pon a prueba lo aprendido en la **Sección 3** (*lifetimes* `'a`, *closures* `Fn`/`FnMut`/`FnOnce`, iteradores perezosos, `Box<T>`, `Rc<T>` y `RefCell<T>`). Crea `cargo new ejercicios_clase3` e intenta resolver cada reto antes de abrir la solución.

> ⬅️ **Volver al índice:** [[Clase-03-Lifetimes-Iteradores-y-Smart-Pointers.md|Clase 3 · Lifetimes, Iteradores y Smart Pointers]] · 🎨 **Mapa visual:** [[Clase-03-Mapa-de-Estudio.excalidraw]]

![Ruta de ejercicios de la Sección 3](img/ejercicios-clase-03.jpg)

---

## Reto 1 · Función con *lifetime* explícito `'a` (Básico)

**Conceptos:** `'a` en funciones con múltiples referencias `&str`, retorno sin copiar.

**Enunciado:**
Crea `fn primera_no_vacia<'a>(a: &'a str, b: &'a str) -> &'a str` que:
- Devuelva `a.trim()` si no está vacío; de lo contrario devuelva `b.trim()`.
- Pruébala con `("   ", "Respaldo")` y `("  Principal ", "Respaldo")`.

<details>
<summary>💡 Ver pista</summary>

`.trim()` devuelve un `&str` con el mismo *lifetime* `'a` que la entrada original, por lo que no crea ningún `String`.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
fn primera_no_vacia<'a>(a: &'a str, b: &'a str) -> &'a str {
    let a_limpia = a.trim();
    if !a_limpia.is_empty() {
        a_limpia
    } else {
        b.trim()
    }
}

fn main() {
    let defecto = String::from("Respaldo");
    let vacio = String::from("   ");
    let principal = String::from("  Rust 2026 ");

    println!("Caso 1: '{}'", primera_no_vacia(&vacio, &defecto));
    println!("Caso 2: '{}'", primera_no_vacia(&principal, &defecto));
}
```

</details>

---

## Reto 2 · `struct` con referencia prestada `<'a>` (Básico)

**Conceptos:** `struct Vista<'a>`, bloque `impl<'a>`, elisión en métodos con `&self`.

**Enunciado:**
1. Crea `struct ConfigLinea<'a> { clave: &'a str, valor: &'a str }`.
2. Implementa `ConfigLinea::parsear<'a>(linea: &'a str) -> Option<Self>` que divida `"clave=valor"` usando `.split_once('=')` y recorte espacios sin asignar `String`.
3. Implementa `fn es_activado(&self) -> bool` que devuelva `true` si `self.valor == "true"` o `"1"`.

<details>
<summary>💡 Ver pista</summary>

En `impl<'a> ConfigLinea<'a>`, `fn parsear(linea: &'a str) -> Option<Self>` reutiliza el `'a` del bloque `impl`.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
#[derive(Debug)]
struct ConfigLinea<'a> {
    clave: &'a str,
    valor: &'a str,
}

impl<'a> ConfigLinea<'a> {
    fn parsear(linea: &'a str) -> Option<Self> {
        let (k, v) = linea.split_once('=')?;
        Some(Self {
            clave: k.trim(),
            valor: v.trim(),
        })
    }

    fn es_activado(&self) -> bool {
        matches!(self.valor, "true" | "1")
    }
}

fn main() {
    let contenido = String::from("dark_mode = true\nport = 8080");
    for linea in contenido.lines() {
        if let Some(cfg) = ConfigLinea::parsear(linea) {
            println!("{} = {} (activo={})", cfg.clave, cfg.valor, cfg.es_activado());
        }
    }
}
```

</details>

---

## Reto 3 · Transformador y contador con *closures* `Fn` y `FnMut` (Intermedio)

**Conceptos:** `Fn`, `FnMut`, genéricos con `where`, captura mutable del entorno.

**Enunciado:**
1. Crea `fn transformar_slice<F>(datos: &[i32], f: F) -> Vec<i32> where F: Fn(i32) -> i32`.
2. Crea `fn recorrer_con_contador<F>(datos: &[i32], mut f: F) where F: FnMut(i32)` que llame a `f` por cada elemento.
3. Usa la primera con un *closure* que multiplique por un `factor` externo, y la segunda para contar cuántos resultados superan `20` usando una variable `let mut mayores = 0`.

<details>
<summary>💡 Ver pista</summary>

`recorrer_con_contador` necesita `mut f: F` en el parámetro porque invocar un `FnMut` muta el estado interno capturado por el *closure*.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
fn transformar_slice<F>(datos: &[i32], f: F) -> Vec<i32>
where
    F: Fn(i32) -> i32,
{
    datos.iter().copied().map(f).collect()
}

fn recorrer_con_contador<F>(datos: &[i32], mut f: F)
where
    F: FnMut(i32),
{
    for &n in datos {
        f(n);
    }
}

fn main() {
    let base = [3, 6, 8, 12];
    let factor = 3;
    let escalados = transformar_slice(&base, |n| n * factor);

    let mut mayores_a_20 = 0;
    recorrer_con_contador(&escalados, |n| {
        if n > 20 {
            mayores_a_20 += 1;
        }
    });

    println!("Escalados: {escalados:?} | Mayores a 20: {mayores_a_20}");
}
```

</details>

---

## Reto 4 · Pipeline funcional de ventas con iteradores (Intermedio)

**Conceptos:** `.iter()`, `.filter()`, `.map()`, `.fold()`, `.max_by()`, cero bucles manuales.

**Enunciado:**
Tienes una lista de ventas `struct Venta { producto: &'static str, cantidad: u32, precio: f64, anulada: bool }`.
Sin usar bucles `for`:
1. Calcula el **ingreso total** solo de las ventas **no anuladas** (`cantidad * precio`).
2. Obtén un `Vec<&str>` con los nombres de los productos cuyo subtotal supera `100.0`.
3. Encuentra el nombre de la venta válida con mayor subtotal.

<details>
<summary>💡 Ver pista</summary>

Para comparar `f64` en `.max_by()`, usa `|a, b| a.1.total_cmp(&b.1)` (disponible en la librería estándar desde Rust 1.62, seguro con flotantes).

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
struct Venta {
    producto: &'static str,
    cantidad: u32,
    precio: f64,
    anulada: bool,
}

impl Venta {
    fn subtotal(&self) -> f64 {
        f64::from(self.cantidad) * self.precio
    }
}

fn main() {
    let ventas = [
        Venta { producto: "Teclado", cantidad: 2, precio: 85.0, anulada: false },
        Venta { producto: "Mouse", cantidad: 1, precio: 45.0, anulada: false },
        Venta { producto: "Monitor", cantidad: 1, precio: 650.0, anulada: true },
        Venta { producto: "SSD 1TB", cantidad: 2, precio: 120.0, anulada: false },
    ];

    let total: f64 = ventas
        .iter()
        .filter(|v| !v.anulada)
        .map(Venta::subtotal)
        .sum();

    let destacadas: Vec<&str> = ventas
        .iter()
        .filter(|v| !v.anulada && v.subtotal() > 100.0)
        .map(|v| v.producto)
        .collect();

    let top = ventas
        .iter()
        .filter(|v| !v.anulada)
        .max_by(|a, b| a.subtotal().total_cmp(&b.subtotal()))
        .map(|v| (v.producto, v.subtotal()));

    println!("Total válido: S/ {total:.2}");
    println!("Destacadas (>100): {destacadas:?}");
    println!("Top venta: {top:?}");
}
```

</details>

---

## Reto 5 · Árbol binario con `Box<T>` y bitácora compartida `Rc<RefCell<Vec<String>>>` (Integrador)

**Conceptos:** `Box<T>` recursivo, `Rc<T>`, `RefCell<T>`, pruebas con `#[cfg(test)]`.

**Enunciado:**
1. Crea `enum Arbol { Hoja(i32), Rama(Box<Arbol>, Box<Arbol>) }` con un método `sumar(&self) -> i32`.
2. Crea una bitácora compartida `Rc<RefCell<Vec<String>>>` y pásala clonada (`Rc::clone`) a dos funciones `registrar(log: &Rc<RefCell<Vec<String>>>, msg: &str)` que agreguen eventos al mismo vector.
3. Valida ambos comportamientos con 2 tests en `#[cfg(test)] mod tests`.

<details>
<summary>💡 Ver pista</summary>

En `registrar`, usa `log.borrow_mut().push(msg.to_string());` y suelta el préstamo mutable inmediatamente al terminar la línea.

</details>

<details>
<summary>✅ Ver solución en Rust (ejecutable con `cargo test`)</summary>

```rust
use std::cell::RefCell;
use std::rc::Rc;

pub enum Arbol {
    Hoja(i32),
    Rama(Box<Arbol>, Box<Arbol>),
}

impl Arbol {
    pub fn sumar(&self) -> i32 {
        match self {
            Arbol::Hoja(v) => *v,
            Arbol::Rama(izq, der) => izq.sumar() + der.sumar(),
        }
    }
}

pub fn registrar(log: &Rc<RefCell<Vec<String>>>, msg: &str) {
    log.borrow_mut().push(msg.to_string());
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn suma_arbol_recursivo() {
        let arbol = Arbol::Rama(
            Box::new(Arbol::Hoja(10)),
            Box::new(Arbol::Rama(Box::new(Arbol::Hoja(5)), Box::new(Arbol::Hoja(7)))),
        );
        assert_eq!(arbol.sumar(), 22);
    }

    #[test]
    fn bitacora_compartida_con_rc_refcell() {
        let log = Rc::new(RefCell::new(Vec::new()));
        let clon_a = Rc::clone(&log);
        let clon_b = Rc::clone(&log);

        registrar(&clon_a, "Inicio");
        registrar(&clon_b, "Proceso OK");

        assert_eq!(Rc::strong_count(&log), 3);
        assert_eq!(log.borrow().as_slice(), &["Inicio", "Proceso OK"]);
    }
}
```

</details>

---

## Checklist de avance (Sección 3)

- [ ] Reto 1: Función con *lifetime* explícito `'a`
- [ ] Reto 2: `struct` prestado `<'a>` sin copias
- [ ] Reto 3: Orden superior con `Fn` y `FnMut`
- [ ] Reto 4: Pipeline funcional sin bucles `for`
- [ ] Reto 5: `Box<T>` recursivo + `Rc<RefCell<T>>` con tests
