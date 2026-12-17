# 🧪 Ejercicios Prácticos · Sección 13: WebAssembly, React/Astro y Edge

Pon a prueba los patrones de rendimiento en **WebAssembly y Edge** de la **Sección 13** (núcleos *zero-dependency* listos para `#[wasm_bindgen]`, búsqueda masiva en texto, manipulación de buffers RGBA in-place, compresión RLE y enrutamiento en Edge). Todas las soluciones compilan en **Rust puro** con `cargo test`.

> ⬅️ **Volver al índice:** [[Clase-13-WebAssembly-y-Aceleracion-Web.md|Clase 13 · WebAssembly y Aceleración Web]] · 🎨 **Mapa visual:** [[Clase-13-Mapa-de-Estudio.excalidraw]]

![Ruta de ejercicios de la Sección 13](img/ejercicios-clase-13.jpg)

---

## Reto 1 · Buscador con puntaje de relevancia para tablas en React (Básico)

**Conceptos:** Filtrado + ordenamiento rápido en Rust (evita bloquear JS al filtrar miles de filas).

**Enunciado:**
Implementa `fn buscar_rankeado<'a>(items: &[&'a str], q: &str) -> Vec<&'a str>`:
- Prioridad 2: empieza por `q` (*case-insensitive*).
- Prioridad 1: contiene `q`.
- Prioridad 0: no coincide (se descarta).
- Devuelve las coincidencias ordenadas de mayor a menor prioridad.

<details>
<summary>💡 Ver pista</summary>

Normaliza `q` una sola vez a minúsculas y asigna una tupla `(prioridad, item)` antes de ordenar con `.sort_by(|a, b| b.0.cmp(&a.0))`.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
fn buscar_rankeado<'a>(items: &[&'a str], q: &str) -> Vec<&'a str> {
    let needle = q.trim().to_lowercase();
    if needle.is_empty() {
        return Vec::new();
    }
    let mut resultados: Vec<(u8, &'a str)> = items
        .iter()
        .filter_map(|&item| {
            let low = item.to_lowercase();
            if low.starts_with(&needle) {
                Some((2, item))
            } else if low.contains(&needle) {
                Some((1, item))
            } else {
                None
            }
        })
        .collect();

    resultados.sort_by(|a, b| b.0.cmp(&a.0));
    resultados.into_iter().map(|(_, s)| s).collect()
}

fn main() {
    let catalogo = ["Curso de Rust", "Rust en WebAssembly", "Astro con Rust", "Python básico"];
    let r = buscar_rankeado(&catalogo, "rust");
    assert_eq!(r[0], "Rust en WebAssembly"); // Empieza por "rust" -> primero
    assert_eq!(r.len(), 3);
    println!("Buscador rankeado para React/WASM -> {r:?} ✓");
}
```

</details>

---

## Reto 2 · Invertir colores sobre buffer RGBA en sitio (`&mut [u8]`) (Básico)

**Conceptos:** Procesamiento por lotes en memoria lineal WASM sin asignar nuevo `Vec`.

**Enunciado:**
Implementa `fn invertir_rgba(pixeles: &mut [u8])` que reemplace R, G y B por `255 - valor` en cada bloque de 4 bytes dejando intacto el canal Alpha (`px[3]`).

<details>
<summary>💡 Ver pista</summary>

`chunks_exact_mut(4)` permite al compilador eliminar comprobaciones de índice y vectorizar el bucle en WASM SIMD.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
fn invertir_rgba(pixeles: &mut [u8]) {
    for px in pixeles.chunks_exact_mut(4) {
        px[0] = 255 - px[0];
        px[1] = 255 - px[1];
        px[2] = 255 - px[2];
    }
}

fn main() {
    let mut buf = [255_u8, 100, 0, 200, 10, 20, 30, 50];
    invertir_rgba(&mut buf);
    assert_eq!(buf, [0, 155, 255, 200, 245, 235, 225, 50]);
    println!("Filtro RGBA in-place verificado ✓");
}
```

</details>

---

## Reto 3 · Compresor/Descompresor RLE binario (`&[u8]`) (Intermedio)

**Conceptos:** `Vec::with_capacity`, manipulación de bytes para reducir transferencia de datos entre Web Worker y servidor.

**Enunciado:**
Implementa `fn comprimir_rle(datos: &[u8]) -> Vec<u8>` que codifique secuencias repetidas como pares `(conteo_u8, byte)` (partiendo bloques si exceden `255`), y `fn descomprimir_rle(cod: &[u8]) -> Vec<u8>`.

<details>
<summary>💡 Ver pista</summary>

Recorre los bytes acumulando `(actual, cuenta)` y emite `[cuenta, actual]` cuando cambie el byte o `cuenta == 255`.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
fn comprimir_rle(datos: &[u8]) -> Vec<u8> {
    let mut out = Vec::new();
    let mut iter = datos.iter().copied();
    let Some(mut actual) = iter.next() else {
        return out;
    };
    let mut cuenta: u8 = 1;

    for b in iter {
        if b == actual && cuenta < u8::MAX {
            cuenta += 1;
        } else {
            out.push(cuenta);
            out.push(actual);
            actual = b;
            cuenta = 1;
        }
    }
    out.push(cuenta);
    out.push(actual);
    out
}

fn descomprimir_rle(cod: &[u8]) -> Vec<u8> {
    let mut out = Vec::new();
    for par in cod.chunks_exact(2) {
        for _ in 0..par[0] {
            out.push(par[1]);
        }
    }
    out
}

fn main() {
    let original = b"AAAAABBBCCCCCCCCCC";
    let comp = comprimir_rle(original);
    assert!(comp.len() < original.len());
    assert_eq!(descomprimir_rle(&comp), original);
    println!("RLE {} bytes -> {} bytes (round-trip OK) ✓", original.len(), comp.len());
}
```

</details>

---

## Reto 4 · Calculador de caché Edge con TTL (`Cache-Control`) (Intermedio)

**Conceptos:** TTL en Cloudflare Workers, `HIT` vs `STALE` vs `MISS`.

**Enunciado:**
Crea `struct EntradaCache { cuerpo: String, expira_en: u64 }` y `fn consultar_cache<'a>(mapa: &'a HashMap<String, EntradaCache>, clave: &str, ahora: u64) -> &'a str` que devuelva el cuerpo si existe y `ahora < expira_en`, `"STALE"` si expiró, o `"MISS"` si no existe.

<details>
<summary>💡 Ver pista</summary>

Un `match mapa.get(clave)` con *guard* `Some(e) if ahora < e.expira_en => e.cuerpo.as_str()` resuelve los 3 casos limpiamente.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
use std::collections::HashMap;

struct EntradaCache {
    cuerpo: String,
    expira_en: u64,
}

fn consultar_cache<'a>(
    mapa: &'a HashMap<String, EntradaCache>,
    clave: &str,
    ahora: u64,
) -> &'a str {
    match mapa.get(clave) {
        Some(e) if ahora < e.expira_en => e.cuerpo.as_str(),
        Some(_) => "STALE",
        None => "MISS",
    }
}

fn main() {
    let mapa = HashMap::from([(
        "/api/precios".to_string(),
        EntradaCache { cuerpo: "{\"usd\":3.75}".into(), expira_en: 1000 },
    )]);
    assert_eq!(consultar_cache(&mapa, "/api/precios", 500), "{\"usd\":3.75}");
    assert_eq!(consultar_cache(&mapa, "/api/precios", 1500), "STALE");
    assert_eq!(consultar_cache(&mapa, "/otro", 500), "MISS");
    println!("Caché Edge TTL verificado ✓");
}
```

</details>

---

## Reto 5 · Analizador de métricas de tabla numérica por columnas + Tests (Integrador)

**Conceptos:** Procesar matrices planas (`&[f64]` + `num_cols`, formato ideal para `Float64Array` de JS→WASM) + `#[cfg(test)]`.

**Enunciado:**
Para evitar pasar un `Vec<Vec<f64>>` (lento en la frontera JS↔WASM), JS envía un solo `Float64Array` plano de `filas * cols`. Implementa `pub fn suma_por_columna(matriz: &[f64], cols: usize) -> Result<Vec<f64>, &'static str>` que valide `cols > 0 && matriz.len() % cols == 0` y sume cada columna. Valida con 2 tests.

<details>
<summary>💡 Ver pista</summary>

Usa `matriz.chunks_exact(cols)` para iterar fila por fila sin divisiones ni índices manuales peligrosos.

</details>

<details>
<summary>✅ Ver solución en Rust (ejecutable con `cargo test`)</summary>

```rust
pub fn suma_por_columna(matriz: &[f64], cols: usize) -> Result<Vec<f64>, &'static str> {
    if cols == 0 || matriz.len() % cols != 0 {
        return Err("Dimensiones inválidas para la matriz plana");
    }
    let mut totales = vec![0.0; cols];
    for fila in matriz.chunks_exact(cols) {
        for (c, &valor) in fila.iter().enumerate() {
            totales[c] += valor;
        }
    }
    Ok(totales)
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn suma_columnas_de_buffer_plano() {
        // 2 filas x 3 columnas: [1, 2, 3] y [4, 5, 6]
        let datos = [1.0, 2.0, 3.0, 4.0, 5.0, 6.0];
        assert_eq!(suma_por_columna(&datos, 3), Ok(vec![5.0, 7.0, 9.0]));
    }

    #[test]
    fn rechaza_dimensiones_incompatibles() {
        assert!(suma_por_columna(&[1.0, 2.0, 3.0], 2).is_err());
        assert!(suma_por_columna(&[1.0], 0).is_err());
    }
}
```

</details>

---

## Checklist de avance (Sección 13)

- [ ] Reto 1: Buscador rankeado listo para Web Worker
- [ ] Reto 2: Filtro RGBA in-place (`&mut [u8]`)
- [ ] Reto 3: Compresor RLE binario sin dependencias
- [ ] Reto 4: Caché Edge con estado `HIT`/`STALE`/`MISS`
- [ ] Reto 5: Matriz plana `Float64Array` con `cargo test`
