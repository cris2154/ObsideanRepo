# 🧪 Ejercicios Prácticos · Sección 5: Rust en Producción y Proyecto Final

Retos integradores con enfoque de **producción y entrevista técnica** aplicando lo visto en la **Sección 5** (`BufRead`/`Write`, `PathBuf`, capas limpias con `trait`, `macro_rules!`, `Cow<'a, str>` y arquitectura modular testable). Crea `cargo new ejercicios_clase5` e intenta resolver cada reto antes de abrir la solución.

> ⬅️ **Volver al índice:** [[Clase-05-Rust-en-Produccion-y-Proyecto-Final.md|Clase 5 · Rust en Producción y Proyecto Final]] · 🎨 **Mapa visual:** [[Clase-05-Mapa-de-Estudio.excalidraw]]

![Ruta de ejercicios de la Sección 5](img/ejercicios-clase-05.jpg)

---

## Reto 1 · Mini `grep` en streaming con `BufRead` y `Write` (Básico)

**Conceptos:** `BufRead`, `Write`, `io::Result`, *case-insensitive*, pruebas en memoria con `Cursor`.

**Enunciado:**
1. Implementa `fn buscar_streaming<R: BufRead, W: Write>(lector: R, mut salida: W, patron: &str) -> io::Result<usize>` que:
   - Recorra las líneas numeradas (`1..`) sin cargar el archivo completo.
   - Compare sin distinguir mayúsculas/minúsculas.
   - Escriba `"L{num}: {linea}"` en `salida` por cada coincidencia y retorne el total encontrado.
2. Pruébalo en memoria con `Cursor::new(...)` y `Vec<u8>`.

<details>
<summary>💡 Ver pista</summary>

Calcula `let patron_min = patron.to_lowercase();` **una sola vez fuera del bucle** para no repetir asignaciones en cada línea.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
use std::io::{self, BufRead, BufReader, Cursor, Write};

fn buscar_streaming<R: BufRead, W: Write>(lector: R, mut salida: W, patron: &str) -> io::Result<usize> {
    let patron_min = patron.to_lowercase();
    let mut total = 0;

    for (idx, linea) in lector.lines().enumerate() {
        let texto = linea?;
        if texto.to_lowercase().contains(&patron_min) {
            writeln!(salida, "L{}: {texto}", idx + 1)?;
            total += 1;
        }
    }
    Ok(total)
}

fn main() -> io::Result<()> {
    let log = "INFO sistema listo\nwarn disco al 80%\nERROR fallo SQL\nerror timeout\n";
    let mut buffer = Vec::new();
    let encontrados = buscar_streaming(BufReader::new(Cursor::new(log)), &mut buffer, "ERROR")?;

    assert_eq!(encontrados, 2);
    print!("{}", String::from_utf8_lossy(&buffer));
    Ok(())
}
```

</details>

---

## Reto 2 · Sanitizador *Zero-Copy* con `Cow<'a, str>` (Básico)

**Conceptos:** `std::borrow::Cow`, evitar clones innecesarios, medición de *Borrowed* vs *Owned*.

**Enunciado:**
1. Crea `fn normalizar_slug(entrada: &str) -> Cow<'_, str>`:
   - Si la entrada ya contiene solo minúsculas ASCII, dígitos o `'-'` (sin espacios ni mayúsculas), devuelve `Cow::Borrowed(entrada)` (**cero copias**).
   - Si necesita limpieza, convierte a minúsculas y reemplaza espacios por `'-'` devolviendo `Cow::Owned(...)`.
2. Comprueba con `matches!(..., Cow::Borrowed(_))` y `matches!(..., Cow::Owned(_))`.

<details>
<summary>💡 Ver pista</summary>

Usa `entrada.bytes().all(|b| b.is_ascii_lowercase() || b.is_ascii_digit() || b == b'-')` para detectar en `O(n)` sin asignar nada si ya es un slug válido.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
use std::borrow::Cow;

fn normalizar_slug(entrada: &str) -> Cow<'_, str> {
    let ya_es_valido = entrada
        .bytes()
        .all(|b| b.is_ascii_lowercase() || b.is_ascii_digit() || b == b'-');

    if ya_es_valido {
        Cow::Borrowed(entrada)
    } else {
        let slug = entrada
            .trim()
            .to_lowercase()
            .split_whitespace()
            .collect::<Vec<_>>()
            .join("-");
        Cow::Owned(slug)
    }
}

fn main() {
    let limpio = normalizar_slug("rust-en-produccion");
    let sucio = normalizar_slug("  Rust en   Produccion ");

    assert!(matches!(limpio, Cow::Borrowed(_)));
    assert!(matches!(sucio, Cow::Owned(_)));
    assert_eq!(sucio.as_ref(), "rust-en-produccion");
    println!("Limpio: {limpio} | Sucio normalizado: {sucio}");
}
```

</details>

---

## Reto 3 · Macro declarativa `medir_paso!` y `set!` (Intermedio)

**Conceptos:** `macro_rules!`, repetición `$(...)*`, `std::time::Instant`, `HashSet`.

**Enunciado:**
1. Crea una macro `set![a, b, c]` que construya un `std::collections::HashSet` con capacidad preasignada (o inserciones limpias) aceptando coma final opcional.
2. Crea una macro `medir_paso!("etiqueta", bloque)` que ejecute la expresión, imprima los microsegundos transcurridos y devuelva el valor resultante del bloque.

<details>
<summary>💡 Ver pista</summary>

Para que una macro devuelva un valor sin colisionar nombres de variables en el llamador, envuelve su cuerpo en un bloque `{{ ... }}`.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
use std::collections::HashSet;
use std::time::Instant;

macro_rules! set {
    ( $( $elem:expr ),* $(,)? ) => {{
        let mut s = HashSet::new();
        $( s.insert($elem); )*
        s
    }};
}

macro_rules! medir_paso {
    ($nombre:expr, $expr:expr) => {{
        let inicio = Instant::now();
        let resultado = $expr;
        println!("[{}] completado en {} µs", $nombre, inicio.elapsed().as_micros());
        resultado
    }};
}

fn main() {
    let etiquetas = set!["rust", "cli", "rust", "prod"];
    assert_eq!(etiquetas.len(), 3);

    let suma = medir_paso!("sumar 1..=1000", (1_u64..=1000).sum::<u64>());
    assert_eq!(suma, 500_500);
    println!("Etiquetas únicas: {etiquetas:?} | Suma: {suma}");
}
```

</details>

---

## Reto 4 · Arquitectura por capas con `trait Repositorio` desacoplado (Intermedio)

**Conceptos:** Inyección de dependencias sin *overhead* (`<R: Repositorio>`), separación dominio/infraestructura, `Result`.

**Enunciado:**
1. Define `struct Producto { id: u32, nombre: String, stock: u32 }`.
2. Define `trait InventarioRepo` con `obtener_mut(&mut self, id: u32) -> Option<&mut Producto>`.
3. Implementa una función de servicio `fn descontar_stock<R: InventarioRepo>(repo: &mut R, id: u32, cant: u32) -> Result<u32, String>` que valide existencia y stock suficiente.
4. Crea un `RepoEnMemoria` basado en `HashMap<u32, Producto>` y prueba tanto éxito como error.

<details>
<summary>💡 Ver pista</summary>

Al depender solo de `R: InventarioRepo`, mañana podrías enchufar un adaptador PostgreSQL o archivo JSON sin cambiar una sola línea de `descontar_stock`.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
use std::collections::HashMap;

struct Producto {
    nombre: String,
    stock: u32,
}

trait InventarioRepo {
    fn obtener_mut(&mut self, id: u32) -> Option<&mut Producto>;
}

struct RepoEnMemoria(HashMap<u32, Producto>);

impl InventarioRepo for RepoEnMemoria {
    fn obtener_mut(&mut self, id: u32) -> Option<&mut Producto> {
        self.0.get_mut(&id)
    }
}

fn descontar_stock<R: InventarioRepo>(repo: &mut R, id: u32, cant: u32) -> Result<u32, String> {
    let prod = repo
        .obtener_mut(id)
        .ok_or_else(|| format!("Producto #{id} no encontrado"))?;

    if cant == 0 || cant > prod.stock {
        return Err(format!(
            "Stock insuficiente para '{}' (disponible: {}, solicitado: {cant})",
            prod.nombre, prod.stock
        ));
    }
    prod.stock -= cant;
    Ok(prod.stock)
}

fn main() {
    let mut repo = RepoEnMemoria(HashMap::from([(
        1,
        Producto { nombre: String::from("Laptop"), stock: 5 },
    )]));

    println!("Tras venta de 2 -> {:?}", descontar_stock(&mut repo, 1, 2));
    println!("Tras venta de 9 -> {:?}", descontar_stock(&mut repo, 1, 9));
}
```

</details>

---

## Reto 5 · Analizador CSV concurrente + reporte persistible + tests (Integrador Final)

**Conceptos:** `BufRead`, iteradores, `Result`, `HashMap`, errores tipados y `#[cfg(test)]`.

**Enunciado:**
Construye un mini-módulo `reporte_ventas` que procese un texto CSV (`categoria,monto`):
1. `pub fn resumir_por_categoria<R: BufRead>(lector: R) -> Result<HashMap<String, f64>, String>`:
   - Ignora la cabecera (`categoria,monto`) y líneas vacías.
   - Parsea cada monto a `f64` propagando un mensaje claro con el número de línea si falla.
   - Acumula totales por categoría en un `HashMap`.
2. `pub fn exportar_reporte<W: Write>(resumen: &HashMap<String, f64>, mut salida: W) -> io::Result<()>` ordenado alfabéticamente por categoría.
3. Incluye **2 tests unitarios** (caso válido ordenado + línea corrupta que retorna `Err`).

<details>
<summary>💡 Ver pista</summary>

Para que la salida en tests sea determinista, extrae las entradas del `HashMap` a un `Vec<(&String, &f64)>` y ordénalo con `.sort_by_key(|(cat, _)| *cat)`.

</details>

<details>
<summary>✅ Ver solución en Rust (ejecutable con `cargo test`)</summary>

```rust
use std::collections::HashMap;
use std::io::{self, BufRead, Write};

pub fn resumir_por_categoria<R: BufRead>(lector: R) -> Result<HashMap<String, f64>, String> {
    let mut totales: HashMap<String, f64> = HashMap::new();

    for (idx, linea) in lector.lines().enumerate() {
        let num_linea = idx + 1;
        let texto = linea.map_err(|e| format!("Error I/O en línea {num_linea}: {e}"))?;
        let limpia = texto.trim();
        if limpia.is_empty() || (idx == 0 && limpia.eq_ignore_ascii_case("categoria,monto")) {
            continue;
        }

        let (cat, raw_monto) = limpia
            .split_once(',')
            .ok_or_else(|| format!("Línea {num_linea} sin coma: '{limpia}'"))?;

        let monto: f64 = raw_monto
            .trim()
            .parse()
            .map_err(|_| format!("Monto inválido en línea {num_linea}: '{raw_monto}'"))?;

        *totales.entry(cat.trim().to_string()).or_insert(0.0) += monto;
    }
    Ok(totales)
}

pub fn exportar_reporte<W: Write>(resumen: &HashMap<String, f64>, mut salida: W) -> io::Result<()> {
    let mut ordenado: Vec<(&String, &f64)> = resumen.iter().collect();
    ordenado.sort_by_key(|(cat, _)| *cat);
    for (cat, total) in ordenado {
        writeln!(salida, "{cat}: {total:.2}")?;
    }
    Ok(())
}

#[cfg(test)]
mod tests {
    use super::*;
    use std::io::Cursor;

    #[test]
    fn procesa_csv_y_exporta_ordenado() {
        let csv = "categoria,monto\nLibros,40.5\nCursos,100.0\nLibros,19.5\n";
        let resumen = resumir_por_categoria(Cursor::new(csv)).unwrap();

        let mut out = Vec::new();
        exportar_reporte(&resumen, &mut out).unwrap();
        let texto = String::from_utf8(out).unwrap();

        assert_eq!(texto, "Cursos: 100.00\nLibros: 60.00\n");
    }

    #[test]
    fn reporta_linea_invalida() {
        let csv = "categoria,monto\nLibros,no_es_numero\n";
        let err = resumir_por_categoria(Cursor::new(csv)).unwrap_err();
        assert!(err.contains("línea 2"));
    }
}
```

</details>

---

## Checklist de avance (Sección 5)

- [ ] Reto 1: Mini `grep` en streaming con `BufRead` y `Write`
- [ ] Reto 2: Sanitizador *zero-copy* con `Cow<'a, str>`
- [ ] Reto 3: Macros declarativas `set!` y `medir_paso!`
- [ ] Reto 4: Servicio desacoplado con `trait Repositorio`
- [ ] Reto 5: Analizador CSV + exportación ordenada con `cargo test`
