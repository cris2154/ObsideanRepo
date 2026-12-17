# 🧪 Ejercicios Prácticos · Sección 11: Eventos, Sagas y Observabilidad

Practica los patrones críticos de sistemas distribuidos de la **Sección 11** (consumidor idempotente, tabla Outbox, *Dead Letter Queue*, *Saga* compensatoria y métricas Prometheus). Todas las soluciones compilan en **Rust puro**.

> ⬅️ **Volver al índice:** [[Clase-11-Eventos-NATS-Kafka-y-Observabilidad.md|Clase 11 · Eventos y OpenTelemetry]] · 🎨 **Mapa visual:** [[Clase-11-Mapa-de-Estudio.excalidraw]]

![Ruta de ejercicios de la Sección 11](img/ejercicios-clase-11.jpg)

---

## Reto 1 · Consumidor de eventos idempotente (*at-least-once*) (Básico)

**Conceptos:** `HashSet<String>` de `event_id` ya procesados, ignorar duplicados sin error.

**Enunciado:**
Crea `struct Consumidor { procesados: HashSet<String>, acumulado: i64 }` con `procesar(&mut self, event_id: &str, monto: i64) -> bool` que sume `monto` solo si `event_id` es nuevo (`true`) o ignore el duplicado (`false`).

<details>
<summary>💡 Ver pista</summary>

`HashSet::insert` devuelve `true` si el elemento no existía antes y `false` si ya estaba presente — perfecto para deduplicar en una sola línea.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
use std::collections::HashSet;

#[derive(Default)]
struct Consumidor {
    procesados: HashSet<String>,
    acumulado: i64,
}

impl Consumidor {
    fn procesar(&mut self, event_id: &str, monto: i64) -> bool {
        if self.procesados.insert(event_id.to_string()) {
            self.acumulado += monto;
            true
        } else {
            false
        }
    }
}

fn main() {
    let mut c = Consumidor::default();
    assert!(c.procesar("evt-1", 500));
    assert!(!c.procesar("evt-1", 500)); // Reentrega del broker -> ignorada
    assert!(c.procesar("evt-2", 300));
    assert_eq!(c.acumulado, 800);
    println!("Consumidor idempotente verificado (acumulado={}) ✓", c.acumulado);
}
```

</details>

---

## Reto 2 · Simulador de *Transactional Outbox Relay* (Básico)

**Conceptos:** Cola de eventos pendientes en BD, publicación segura y marcado como enviado.

**Enunciado:**
1. Crea `struct OutboxRow { id: u64, topico: String, publicado: bool }`.
2. Implementa `fn despachar_pendientes(filas: &mut [OutboxRow], mut publicar: impl FnMut(&str) -> bool) -> usize` que intente publicar solo las filas con `!publicado`, marque `publicado = true` cuando el callback devuelva `true` y retorne cuántas se enviaron.

<details>
<summary>💡 Ver pista</summary>

Si el broker falla en un elemento (`publicar(...) == false`), déjalo en `publicado = false` para que el siguiente ciclo del relay lo reintente.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
struct OutboxRow {
    id: u64,
    topico: String,
    publicado: bool,
}

fn despachar_pendientes(
    filas: &mut [OutboxRow],
    mut publicar: impl FnMut(&str) -> bool,
) -> usize {
    let mut enviados = 0;
    for fila in filas.iter_mut().filter(|f| !f.publicado) {
        if publicar(&fila.topico) {
            fila.publicado = true;
            enviados += 1;
        }
    }
    enviados
}

fn main() {
    let mut tabla = vec![
        OutboxRow { id: 1, topico: "pedidos.creado".into(), publicado: false },
        OutboxRow { id: 2, topico: "pagos.fallo".into(), publicado: false },
        OutboxRow { id: 3, topico: "ya.enviado".into(), publicado: true },
    ];

    let n = despachar_pendientes(&mut tabla, |t| !t.contains("fallo"));
    assert_eq!(n, 1);
    assert!(tabla[0].publicado && !tabla[1].publicado);
    assert_eq!(tabla[0].id, 1);
    println!("Outbox relay verificado (enviados={n}) ✓");
}
```

</details>

---

## Reto 3 · Enrutador de reintentos hacia *Dead Letter Queue* (DLQ) (Intermedio)

**Conceptos:** `enum Destino { Reintentar, Dlq }`, evitar *poison pills* en colas.

**Enunciado:**
Crea `struct MensajeCola { id: u64, intentos: u32, payload: String }` y `fn decidir_destino(msg: &mut MensajeCola, max_intentos: u32) -> &'static str` que incremente `intentos` y devuelva `"DLQ"` cuando `msg.intentos >= max_intentos`, o `"RETRY"` en caso contrario.

<details>
<summary>💡 Ver pista</summary>

Evalúa el límite después de sumar el intento fallido actual para que con `max_intentos = 3`, el tercer fallo mueva el mensaje a `"DLQ"`.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
struct MensajeCola {
    id: u64,
    intentos: u32,
    payload: String,
}

fn decidir_destino(msg: &mut MensajeCola, max_intentos: u32) -> &'static str {
    msg.intentos += 1;
    if msg.intentos >= max_intentos {
        "DLQ"
    } else {
        "RETRY"
    }
}

fn main() {
    let mut m = MensajeCola { id: 9, intentos: 0, payload: String::from("{corrupto") };
    assert_eq!(decidir_destino(&mut m, 3), "RETRY");
    assert_eq!(decidir_destino(&mut m, 3), "RETRY");
    assert_eq!(decidir_destino(&mut m, 3), "DLQ");
    println!("Mensaje #{} ('{}') movido a DLQ tras {} intentos ✓", m.id, m.payload, m.intentos);
}
```

</details>

---

## Reto 4 · Calculador de percentil `p95` para latencias (Intermedio)

**Conceptos:** Observabilidad real (`p50` / `p95` / `p99`), ordenamiento sin mutar el *slice* original.

**Enunciado:**
Implementa `fn percentil(muestras_ms: &[u64], p: f64) -> Option<u64>` que copie y ordene las muestras, calcule el índice `((len as f64 * p).ceil() as usize).saturating_sub(1).min(len - 1)` y devuelva el valor correspondiente.

<details>
<summary>💡 Ver pista</summary>

Si el *slice* está vacío devuelve `None`. Para 20 muestras ordenadas `1..=20`, el `p95` (`0.95`) debe devolver `19`.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
fn percentil(muestras_ms: &[u64], p: f64) -> Option<u64> {
    if muestras_ms.is_empty() {
        return None;
    }
    let mut ordenadas = muestras_ms.to_vec();
    ordenadas.sort_unstable();
    let idx = ((ordenadas.len() as f64 * p).ceil() as usize)
        .saturating_sub(1)
        .min(ordenadas.len() - 1);
    Some(ordenadas[idx])
}

fn main() {
    let mut datos: Vec<u64> = (1..=19).collect();
    datos.push(500); // 1 pico extremo
    assert_eq!(percentil(&datos, 0.50), Some(10));
    assert_eq!(percentil(&datos, 0.95), Some(19));
    assert_eq!(percentil(&datos, 0.99), Some(500));
    println!("Percentiles p50/p95/p99 verificados ✓");
}
```

</details>

---

## Reto 5 · Orquestador *Saga* genérico con pasos reversibles + Tests (Integrador)

**Conceptos:** Lista de pasos ejecutables + compensación LIFO en orden inverso, `#[cfg(test)]`.

**Enunciado:**
1. Crea `pub struct PasoSaga { pub nombre: &'static str, pub ok: bool }`.
2. Implementa `pub fn correr_saga(pasos: &[PasoSaga]) -> Result<Vec<&'static str>, Vec<String>>`:
   - Si todos los pasos tienen `ok == true`, devuelve `Ok` con los nombres ejecutados en orden.
   - Si el paso `k` tiene `ok == false`, devuelve `Err` con `"COMPENSAR:<nombre>"` para todos los pasos previos en **orden inverso**.
3. Valida ambos casos con 2 tests en `#[cfg(test)] mod tests`.

<details>
<summary>💡 Ver pista</summary>

Recorre `pasos`, empuja los exitosos en `ejecutados`, y al encontrar `!paso.ok`, haz `ejecutados.into_iter().rev().map(|n| format!("COMPENSAR:{n}")).collect()`.

</details>

<details>
<summary>✅ Ver solución en Rust (ejecutable con `cargo test`)</summary>

```rust
pub struct PasoSaga {
    pub nombre: &'static str,
    pub ok: bool,
}

pub fn correr_saga(pasos: &[PasoSaga]) -> Result<Vec<&'static str>, Vec<String>> {
    let mut ejecutados = Vec::new();
    for paso in pasos {
        if paso.ok {
            ejecutados.push(paso.nombre);
        } else {
            let compensaciones = ejecutados
                .into_iter()
                .rev()
                .map(|n| format!("COMPENSAR:{n}"))
                .collect();
            return Err(compensaciones);
        }
    }
    Ok(ejecutados)
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn saga_completa_con_exito() {
        let pasos = [
            PasoSaga { nombre: "stock", ok: true },
            PasoSaga { nombre: "pago", ok: true },
            PasoSaga { nombre: "envio", ok: true },
        ];
        assert_eq!(correr_saga(&pasos), Ok(vec!["stock", "pago", "envio"]));
    }

    #[test]
    fn saga_compensa_en_orden_inverso() {
        let pasos = [
            PasoSaga { nombre: "stock", ok: true },
            PasoSaga { nombre: "pago", ok: true },
            PasoSaga { nombre: "envio", ok: false },
        ];
        assert_eq!(
            correr_saga(&pasos),
            Err(vec!["COMPENSAR:pago".into(), "COMPENSAR:stock".into()])
        );
    }
}
```

</details>

---

## Checklist de avance (Sección 11)

- [ ] Reto 1: Consumidor idempotente (*at-least-once*)
- [ ] Reto 2: Simulador de *Outbox Relay*
- [ ] Reto 3: Enrutamiento hacia *Dead Letter Queue*
- [ ] Reto 4: Cálculo de percentiles `p50`/`p95`/`p99`
- [ ] Reto 5: Orquestador *Saga* con compensación LIFO y `cargo test`
