# 🧪 Ejercicios Prácticos · Sección 15: Plataforma Full-Stack Cloud + WASM

Últimos **5 retos integradores** reuniendo todo el viaje de las **Secciones 1–15**: contratos de dominio compartidos, búsqueda *fuzzy* para UI WASM, ventana deslizante de alertas en tiempo real, sincronización *offline → cloud* con resolución de conflictos y mini-plataforma completa con `cargo test`.

> ⬅️ **Volver al índice:** [[Clase-15-Plataforma-FullStack-Cloud-WASM.md|Clase 15 · Plataforma Cloud + WASM]] · 🎨 **Mapa visual:** [[Clase-15-Mapa-de-Estudio.excalidraw]]

![Ruta de ejercicios de la Sección 15](img/ejercicios-clase-15.jpg)

---

## Reto 1 · Validador compartido de comandos para Backend + WASM (Básico)

**Conceptos:** Crate `dominio` puro, `enum AccionDominio`, validación determinista sin dependencias.

**Enunciado:**
Crea `struct CrearAlerta { servicio: String, umbral_ms: u32 }` y `fn validar_alerta(a: &CrearAlerta) -> Result<(), &'static str>` exigiendo nombre de servicio sin espacios (solo ASCII alfanumérico o `'-'`) y `umbral_ms` en `10..=60_000`.

<details>
<summary>💡 Ver pista</summary>

Usa `a.servicio.bytes().all(|b| b.is_ascii_alphanumeric() || b == b'-')` para validar nombres seguros tanto en URLs como en métricas Prometheus.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
struct CrearAlerta {
    servicio: String,
    umbral_ms: u32,
}

fn validar_alerta(a: &CrearAlerta) -> Result<(), &'static str> {
    if a.servicio.is_empty()
        || !a.servicio.bytes().all(|b| b.is_ascii_alphanumeric() || b == b'-')
    {
        return Err("Nombre de servicio inválido");
    }
    if !(10..=60_000).contains(&a.umbral_ms) {
        return Err("Umbral fuera de 10..=60000 ms");
    }
    Ok(())
}

fn main() {
    assert!(validar_alerta(&CrearAlerta { servicio: "pagos-v2".into(), umbral_ms: 250 }).is_ok());
    assert!(validar_alerta(&CrearAlerta { servicio: "mal nombre".into(), umbral_ms: 250 }).is_err());
    assert!(validar_alerta(&CrearAlerta { servicio: "pagos".into(), umbral_ms: 5 }).is_err());
    println!("Validador compartido de dominio verificado ✓");
}
```

</details>

---

## Reto 2 · Ventana deslizante (*Ring Buffer*) para gráficas en vivo WASM (Básico)

**Conceptos:** `VecDeque<f64>` con tamaño fijo (memoria constante O(1) para gráficas de telemetría en vivo).

**Enunciado:**
Crea `struct VentanaMetricas { capacidad: usize, puntos: VecDeque<f64> }` con `empujar(&mut self, v: f64)` (descarta el más antiguo al superar `capacidad`) y `promedio(&self) -> f64`.

<details>
<summary>💡 Ver pista</summary>

Si `self.puntos.len() == self.capacidad`, llama a `self.puntos.pop_front()` antes de `self.puntos.push_back(v)`.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
use std::collections::VecDeque;

struct VentanaMetricas {
    capacidad: usize,
    puntos: VecDeque<f64>,
}

impl VentanaMetricas {
    fn nueva(capacidad: usize) -> Self {
        let cap = capacidad.max(1);
        Self { capacidad: cap, puntos: VecDeque::with_capacity(cap) }
    }

    fn empujar(&mut self, v: f64) {
        if self.puntos.len() == self.capacidad {
            self.puntos.pop_front();
        }
        self.puntos.push_back(v);
    }

    fn promedio(&self) -> f64 {
        if self.puntos.is_empty() {
            return 0.0;
        }
        self.puntos.iter().sum::<f64>() / self.puntos.len() as f64
    }
}

fn main() {
    let mut win = VentanaMetricas::nueva(3);
    for v in [10.0, 20.0, 30.0, 40.0] {
        win.empujar(v); // Quedan [20, 30, 40]
    }
    assert_eq!(win.puntos.len(), 3);
    assert_eq!(win.promedio(), 30.0);
    println!("Ventana deslizante O(1) verificada -> promedio={} ✓", win.promedio());
}
```

</details>

---

## Reto 3 · Resolución de conflictos *Offline → Cloud* (Last-Write-Wins) (Intermedio)

**Conceptos:** Sincronización entre App Desktop/WASM offline y Backend Cloud usando versión/timestamp lógico.

**Enunciado:**
Crea `struct RegistroSync { id: u64, texto: String, version_ts: u64 }` e implementa `fn fusionar(local: RegistroSync, remoto: RegistroSync) -> RegistroSync` que conserve la versión con mayor `version_ts` (en caso de empate, gana `remoto` como fuente autoritativa).

<details>
<summary>💡 Ver pista</summary>

Al tomar ambos valores **por propiedad** (`RegistroSync` en vez de `&RegistroSync`), devuelves el ganador con **cero clones** en el Heap!

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
#[derive(Debug, PartialEq)]
struct RegistroSync {
    id: u64,
    texto: String,
    version_ts: u64,
}

fn fusionar(local: RegistroSync, remoto: RegistroSync) -> RegistroSync {
    if local.version_ts > remoto.version_ts {
        local
    } else {
        remoto
    }
}

fn main() {
    let l1 = RegistroSync { id: 1, texto: "Editado offline".into(), version_ts: 200 };
    let r1 = RegistroSync { id: 1, texto: "Viejo en nube".into(), version_ts: 150 };
    assert_eq!(fusionar(l1, r1).texto, "Editado offline");

    let l2 = RegistroSync { id: 2, texto: "Empate local".into(), version_ts: 300 };
    let r2 = RegistroSync { id: 2, texto: "Empate nube".into(), version_ts: 300 };
    assert_eq!(fusionar(l2, r2).texto, "Empate nube");
    println!("Fusión Last-Write-Wins sin clones verificada ✓");
}
```

</details>

---

## Reto 4 · Compactador de trazas JSONL por `trace_id` (Intermedio)

**Conceptos:** Agrupar *spans* llegados en desorden desde varios microservicios por `trace_id` y calcular la duración total de la traza.

**Enunciado:**
Dado un slice de `struct Span { trace_id: &'static str, inicio_ms: u64, fin_ms: u64 }`, implementa `fn duracion_trazas(spans: &[Span]) -> HashMap<&'static str, u64>` que calcule `max(fin_ms) - min(inicio_ms)` para cada `trace_id`.

<details>
<summary>💡 Ver pista</summary>

Guarda `(min_inicio, max_fin)` por cada `trace_id` en un mapa intermedio y actualiza con `.min()` / `.max()` en una sola pasada `O(n)`.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
use std::collections::HashMap;

struct Span {
    trace_id: &'static str,
    inicio_ms: u64,
    fin_ms: u64,
}

fn duracion_trazas(spans: &[Span]) -> HashMap<&'static str, u64> {
    let mut rangos: HashMap<&'static str, (u64, u64)> = HashMap::new();
    for s in spans {
        rangos
            .entry(s.trace_id)
            .and_modify(|(min_i, max_f)| {
                *min_i = (*min_i).min(s.inicio_ms);
                *max_f = (*max_f).max(s.fin_ms);
            })
            .or_insert((s.inicio_ms, s.fin_ms));
    }
    rangos.into_iter().map(|(k, (i, f))| (k, f.saturating_sub(i))).collect()
}

fn main() {
    let spans = [
        Span { trace_id: "t1", inicio_ms: 100, fin_ms: 180 }, // Edge
        Span { trace_id: "t1", inicio_ms: 115, fin_ms: 250 }, // Axum + SQLx
        Span { trace_id: "t2", inicio_ms: 500, fin_ms: 540 },
    ];
    let dur = duracion_trazas(&spans);
    assert_eq!(dur["t1"], 150);
    assert_eq!(dur["t2"], 40);
    println!("Compactador de trazas distribuido verificado -> {dur:?} ✓");
}
```

</details>

---

## Reto 5 · Motor Full-Stack de Alertas y Búsqueda Fuzzy + Tests Finales (Integrador Final 1–15)

**Conceptos:** Integración completa de `struct`, `enum`, iteradores, `HashMap`, búsqueda *fuzzy* y `#[cfg(test)]`.

**Enunciado:**
Construye `pub struct MotorAlertas` que:
1. Registre métricas `(servicio, latencia_ms, fallo)` con `registrar(...)`.
2. Exponga `servicios_criticos(&self, umbral_ms: u32) -> Vec<&str>` devolviendo en orden alfabético los servicios que tengan al menos un fallo o cuya latencia máxima supere `umbral_ms`.
3. Exponga `filtrar(&self, query: &str) -> Vec<&str>` usando subsecuencia *case-insensitive*.
4. Valida todo con 2 tests en `#[cfg(test)] mod tests`.

<details>
<summary>💡 Ver pista</summary>

Mantén un `HashMap<String, (u32, bool)>` con `(max_latencia, tuvo_fallo)` por servicio para que tanto la ingesta como las consultas sean instantáneas.

</details>

<details>
<summary>✅ Ver solución en Rust (ejecutable con `cargo test`)</summary>

```rust
use std::collections::HashMap;

#[derive(Default)]
pub struct MotorAlertas {
    estado: HashMap<String, (u32, bool)>, // (max_latencia_ms, tuvo_fallo)
}

impl MotorAlertas {
    pub fn registrar(&mut self, servicio: &str, latencia_ms: u32, fallo: bool) {
        self.estado
            .entry(servicio.to_string())
            .and_modify(|(max_lat, err)| {
                *max_lat = (*max_lat).max(latencia_ms);
                *err |= fallo;
            })
            .or_insert((latencia_ms, fallo));
    }

    pub fn servicios_criticos(&self, umbral_ms: u32) -> Vec<&str> {
        let mut criticos: Vec<&str> = self
            .estado
            .iter()
            .filter(|(_, &(lat, err))| err || lat > umbral_ms)
            .map(|(srv, _)| srv.as_str())
            .collect();
        criticos.sort_unstable();
        criticos
    }

    pub fn filtrar(&self, query: &str) -> Vec<&str> {
        let q = query.trim().to_lowercase();
        let mut lista: Vec<&str> = self
            .estado
            .keys()
            .filter(|s| {
                let mut q_it = q.chars().peekable();
                for c in s.to_lowercase().chars() {
                    if q_it.peek() == Some(&c) {
                        q_it.next();
                    }
                }
                q_it.peek().is_none()
            })
            .map(String::as_str)
            .collect();
        lista.sort_unstable();
        lista
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn detecta_criticos_y_filtra_fuzzy() {
        let mut m = MotorAlertas::default();
        m.registrar("api-pagos", 80, false);
        m.registrar("api-pagos", 420, false); // Supera umbral 300
        m.registrar("auth-edge", 25, true);   // Tuvo fallo
        m.registrar("catalogo-web", 45, false);

        assert_eq!(m.servicios_criticos(300), vec!["api-pagos", "auth-edge"]);
        assert_eq!(m.filtrar("apg"), vec!["api-pagos"]);
        assert_eq!(m.filtrar("cw"), vec!["catalogo-web"]);
    }

    #[test]
    fn motor_vacio_sin_alertas() {
        let m = MotorAlertas::default();
        assert!(m.servicios_criticos(100).is_empty());
        assert!(m.filtrar("algo").is_empty());
    }
}
```

</details>

---

## Checklist final (Sección 15 · Fin del Curso 1–15)

- [ ] Reto 1: Validador compartido de dominio
- [ ] Reto 2: Ventana deslizante `O(1)` para gráficas WASM
- [ ] Reto 3: Fusión *Offline → Cloud* sin clones
- [ ] Reto 4: Compactador de trazas OpenTelemetry por `trace_id`
- [ ] Reto 5: Motor Full-Stack de alertas + búsqueda fuzzy con `cargo test`
