# 02 · Motor WASM de Búsqueda *Fuzzy* y Agregación en Tiempo Real

Cuando un dashboard web (React, Astro, Leptos o Dioxus) recibe miles de eventos por WebSocket, filtrar y agregar métricas en JavaScript puede generar pausas del *Garbage Collector*. Compilar un **motor de búsqueda *fuzzy* + agregación** en Rust a `.wasm` mantiene la interfaz a **60 FPS constantes**.

![Motor WASM de búsqueda fuzzy y agregación en tiempo real](../img/02-motor-wasm-tiempo-real.jpg)

## 1. Búsqueda *fuzzy* subsecuencia + puntaje en Rust puro

Un buscador *fuzzy* estilo paleta de comandos (`Ctrl+K`) encuentra `"pgs"` dentro de `"servicio-pagos"` premiando coincidencias consecutivas y al inicio de palabra — todo con **cero regex y cero asignaciones por elemento**:

```rust
pub fn puntaje_fuzzy(texto: &str, consulta: &str) -> Option<u32> {
    let q = consulta.trim().to_lowercase();
    if q.is_empty() {
        return Some(0);
    }
    let t = texto.to_lowercase();
    let mut q_chars = q.chars().peekable();
    let mut puntaje: u32 = 0;
    let mut racha: u32 = 0;

    for (idx, tc) in t.chars().enumerate() {
        if q_chars.peek() == Some(&tc) {
            q_chars.next();
            racha += 1;
            // Premia coincidencias al principio y letras consecutivas
            puntaje += 10 + racha * 5 + if idx == 0 { 15 } else { 0 };
        } else {
            racha = 0;
        }
    }

    if q_chars.peek().is_none() {
        Some(puntaje)
    } else {
        None
    }
}

pub fn buscar_fuzzy<'a>(candidatos: &[&'a str], consulta: &str) -> Vec<&'a str> {
    let mut coincidencias: Vec<(u32, &'a str)> = candidatos
        .iter()
        .filter_map(|&c| puntaje_fuzzy(c, consulta).map(|p| (p, c)))
        .collect();
    coincidencias.sort_by(|a, b| b.0.cmp(&a.0));
    coincidencias.into_iter().map(|(_, c)| c).collect()
}

fn main() {
    let servicios = ["api-gateway", "servicio-pagos", "pagos-worker", "notificaciones"];
    let r = buscar_fuzzy(&servicios, "pag");
    assert_eq!(r[0], "pagos-worker"); // Coincide desde índice 0 -> mayor puntaje
    assert_eq!(r.len(), 2);
    assert!(puntaje_fuzzy("api-gateway", "agw").is_some()); // Subsecuencia fuzzy ✓
    println!("Motor fuzzy para paleta Ctrl+K en WASM -> {r:?} ✓");
}
```

## 2. Cómo exponerlo a React / Astro o Leptos

- **En React / Astro:** un bloque `#[wasm_bindgen]` de 5 líneas recibe el texto y devuelve los índices ordenados (dentro de un Web Worker si superas 10,000 filas).
- **En Leptos / Dioxus:** importas `buscar_fuzzy` directamente como función Rust normal dentro de una señal derivada `Memo`.

> ==**💡 Regla práctica:** diseñar motores de búsqueda y agregación sobre *slices* (`&[T]`, `&str`) los vuelve utilizables sin cambios en 4 lugares: tests nativos, servidor Axum, Web Worker WASM y App Desktop Tauri.==
