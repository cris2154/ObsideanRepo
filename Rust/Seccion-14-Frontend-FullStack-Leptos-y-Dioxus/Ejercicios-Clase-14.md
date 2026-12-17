# 🧪 Ejercicios Prácticos · Sección 14: Frontend Full-Stack (Leptos y Dioxus)

Practica los fundamentos de **interfaces web reactivas en Rust** de la **Sección 14** (señales con *memo* derivado, escape HTML seguro contra XSS, enrutador tipado con *query params*, validación isomórfica de formularios y *store* reactivo con tests). Todas las soluciones compilan en **Rust puro**.

> ⬅️ **Volver al índice:** [[Clase-14-Frontend-FullStack-Leptos-y-Dioxus.md|Clase 14 · Frontend Full-Stack (Leptos y Dioxus)]] · 🎨 **Mapa visual:** [[Clase-14-Mapa-de-Estudio.excalidraw]]

![Ruta de ejercicios de la Sección 14](img/ejercicios-clase-14.jpg)

---

## Reto 1 · Escape HTML seguro contra XSS (Básico)

**Conceptos:** Seguridad en SSR (`render_html`), reemplazo de los 5 caracteres peligrosos (`&`, `<`, `>`, `"`, `'`).

**Enunciado:**
Implementa `fn escapar_html(texto: &str) -> String` que convierta `&` → `&amp;`, `<` → `&lt;`, `>` → `&gt;`, `"` → `&quot;` y `'` → `&#39;` en una sola pasada con `String::with_capacity(texto.len())`.

<details>
<summary>💡 Ver pista</summary>

Itera sobre `texto.chars()` y haz `match c` empujando `&str` o `char` en el buffer — evita encadenar 5 `.replace()` que harían 5 asignaciones en el Heap.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
fn escapar_html(texto: &str) -> String {
    let mut out = String::with_capacity(texto.len());
    for c in texto.chars() {
        match c {
            '&' => out.push_str("&amp;"),
            '<' => out.push_str("&lt;"),
            '>' => out.push_str("&gt;"),
            '"' => out.push_str("&quot;"),
            '\'' => out.push_str("&#39;"),
            otro => out.push(otro),
        }
    }
    out
}

fn main() {
    let malicioso = "<script>alert(\"x\")</script>";
    let seguro = escapar_html(malicioso);
    assert_eq!(seguro, "&lt;script&gt;alert(&quot;x&quot;)&lt;/script&gt;");
    println!("Escape HTML SSR verificado -> {seguro} ✓");
}
```

</details>

---

## Reto 2 · *Memo* reactivo que evita recálculos innecesarios (Básico)

**Conceptos:** `PartialEq` para no disparar recálculos si la señal recibe el mismo valor.

**Enunciado:**
Crea `struct Memo<T> { entrada: T, cache: usize, recalculos: u32 }` para medir la longitud de un `String`: implementa `actualizar(&mut self, nuevo: String) -> usize` que solo incremente `recalculos` cuando `nuevo != self.entrada`.

<details>
<summary>💡 Ver pista</summary>

Así optimizan Leptos y Dioxus el DOM: si `nuevo == self.entrada`, retornan inmediatamente `self.cache` sin tocar nada.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
struct MemoLongitud {
    entrada: String,
    cache: usize,
    recalculos: u32,
}

impl MemoLongitud {
    fn nuevo(inicial: &str) -> Self {
        Self { entrada: inicial.to_string(), cache: inicial.chars().count(), recalculos: 1 }
    }

    fn actualizar(&mut self, nuevo: &str) -> usize {
        if nuevo != self.entrada {
            self.entrada = nuevo.to_string();
            self.cache = self.entrada.chars().count();
            self.recalculos += 1;
        }
        self.cache
    }
}

fn main() {
    let mut m = MemoLongitud::nuevo("Leptos");
    assert_eq!(m.actualizar("Leptos"), 6);
    assert_eq!(m.recalculos, 1); // Mismo valor -> 0 recálculos extra
    assert_eq!(m.actualizar("Dioxus 🦀"), 8);
    assert_eq!(m.recalculos, 2);
    println!("Memo reactivo verificado ✓");
}
```

</details>

---

## Reto 3 · Parser de *Query String* URL (`?q=rust&page=2`) (Intermedio)

**Conceptos:** Estado sincronizado con la URL (navegación en Leptos/Dioxus), *slices* sin copias innecesarias.

**Enunciado:**
Implementa `fn parsear_query(url: &str) -> HashMap<&str, &str>` que extraiga la parte posterior a `'?'` y parsee cada par `clave=valor` separado por `'&'`.

<details>
<summary>💡 Ver pista</summary>

Usa `url.split_once('?')` seguido de `.split('&')` y `.filter_map(|par| par.split_once('='))` — devuelve referencias directas dentro de `url` (cero asignaciones de `String`!).

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
use std::collections::HashMap;

fn parsear_query(url: &str) -> HashMap<&str, &str> {
    let Some((_, qs)) = url.split_once('?') else {
        return HashMap::new();
    };
    qs.split('&')
        .filter_map(|par| par.split_once('='))
        .filter(|(k, _)| !k.is_empty())
        .collect()
}

fn main() {
    let params = parsear_query("/buscar?q=wasm&page=3&orden=asc");
    assert_eq!(params.get("q"), Some(&"wasm"));
    assert_eq!(params.get("page"), Some(&"3"));
    assert!(parsear_query("/sin-query").is_empty());
    println!("Parser de query params zero-copy -> {params:?} ✓");
}
```

</details>

---

## Reto 4 · Carrito reactivo con totales derivados y descuentos (Intermedio)

**Conceptos:** Estado de UI inmutable/controlado, dinero en centavos (`i64`), cupón de descuento tipado.

**Enunciado:**
1. Crea `struct ItemCarrito { sku: String, precio_centavos: i64, cantidad: u32 }`.
2. Crea `struct Carrito { items: Vec<ItemCarrito>, descuento_pct: u8 }` con `agregar(sku, precio, cant)` (si ya existe el `sku`, suma la cantidad) y `total_centavos(&self) -> i64`.

<details>
<summary>💡 Ver pista</summary>

Usa `self.items.iter_mut().find(|i| i.sku == sku)` para incrementar cantidad sin duplicar filas en la UI.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
struct ItemCarrito {
    sku: String,
    precio_centavos: i64,
    cantidad: u32,
}

#[derive(Default)]
struct Carrito {
    items: Vec<ItemCarrito>,
    descuento_pct: u8,
}

impl Carrito {
    fn agregar(&mut self, sku: &str, precio_centavos: i64, cantidad: u32) {
        if let Some(existente) = self.items.iter_mut().find(|i| i.sku == sku) {
            existente.cantidad += cantidad;
        } else {
            self.items.push(ItemCarrito { sku: sku.to_string(), precio_centavos, cantidad });
        }
    }

    fn aplicar_descuento(&mut self, pct: u8) {
        self.descuento_pct = pct.min(100);
    }

    fn total_centavos(&self) -> i64 {
        let bruto: i64 = self
            .items
            .iter()
            .map(|i| i.precio_centavos * i64::from(i.cantidad))
            .sum();
        bruto * i64::from(100 - self.descuento_pct) / 100
    }
}

fn main() {
    let mut cart = Carrito::default();
    cart.agregar("RUST-BOOK", 2000, 1);
    cart.agregar("RUST-BOOK", 2000, 1);
    cart.aplicar_descuento(10);
    assert_eq!(cart.items.len(), 1);
    assert_eq!(cart.total_centavos(), 3600);
    println!("Carrito reactivo verificado (total={} centavos) ✓", cart.total_centavos());
}
```

</details>

---

## Reto 5 · Formulario isomórfico con estado `Cargando / Listo / Error` + Tests (Integrador)

**Conceptos:** `enum EstadoRecurso<T, E>` (como `Resource` en Leptos/Dioxus), validación por campo + `#[cfg(test)]`.

**Enunciado:**
1. Crea `pub enum EstadoRecurso<T, E> { Inicial, Cargando, Listo(T), Fallido(E) }`.
2. Crea `pub struct FormularioContacto { pub nombre: String, pub mensaje: String }` y `pub fn enviar_simulado(f: &FormularioContacto) -> EstadoRecurso<String, Vec<&'static str>>`:
   - Si `nombre.trim().is_empty()` o `mensaje.trim().len() < 10`, devuelve `EstadoRecurso::Fallido(...)` con todos los errores acumulados.
   - Si pasa, devuelve `EstadoRecurso::Listo(format!("Enviado por {}", f.nombre.trim()))`.
3. Valida con 2 tests en `#[cfg(test)] mod tests`.

<details>
<summary>💡 Ver pista</summary>

Acumular **todos** los errores de campo en un `Vec` (en lugar de parar en el primero) ofrece mucha mejor UX al resaltar todos los inputs inválidos de una vez.

</details>

<details>
<summary>✅ Ver solución en Rust (ejecutable con `cargo test`)</summary>

```rust
#[derive(Debug, PartialEq)]
pub enum EstadoRecurso<T, E> {
    Inicial,
    Cargando,
    Listo(T),
    Fallido(E),
}

pub struct FormularioContacto {
    pub nombre: String,
    pub mensaje: String,
}

pub fn enviar_simulado(f: &FormularioContacto) -> EstadoRecurso<String, Vec<&'static str>> {
    let mut errores = Vec::new();
    if f.nombre.trim().is_empty() {
        errores.push("El nombre es obligatorio");
    }
    if f.mensaje.trim().len() < 10 {
        errores.push("El mensaje debe tener al menos 10 caracteres");
    }
    if errores.is_empty() {
        EstadoRecurso::Listo(format!("Enviado por {}", f.nombre.trim()))
    } else {
        EstadoRecurso::Fallido(errores)
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn acumula_todos_los_errores_del_formulario() {
        let malo = FormularioContacto { nombre: " ".into(), mensaje: "hola".into() };
        let res = enviar_simulado(&malo);
        assert_eq!(
            res,
            EstadoRecurso::Fallido(vec![
                "El nombre es obligatorio",
                "El mensaje debe tener al menos 10 caracteres",
            ])
        );
    }

    #[test]
    fn transicion_valida_a_listo() {
        let inicial: EstadoRecurso<String, Vec<&str>> = EstadoRecurso::Inicial;
        let cargando: EstadoRecurso<String, Vec<&str>> = EstadoRecurso::Cargando;
        assert_ne!(inicial, cargando);

        let ok = FormularioContacto {
            nombre: "  Lucía ".into(),
            mensaje: "Quiero aprender Leptos y WASM".into(),
        };
        assert_eq!(enviar_simulado(&ok), EstadoRecurso::Listo("Enviado por Lucía".into()));
    }
}
```

</details>

---

## Checklist de avance (Sección 14)

- [ ] Reto 1: Escape HTML seguro contra XSS en 1 pasada
- [ ] Reto 2: *Memo* reactivo sin recálculos redundantes
- [ ] Reto 3: Parser *zero-copy* de *query params*
- [ ] Reto 4: Carrito con totales derivados en centavos
- [ ] Reto 5: `EstadoRecurso` y validación isomórfica con `cargo test`
