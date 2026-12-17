# 🧪 Ejercicios Prácticos · Sección 10: Tiempo Real, gRPC y Async Profundo

Pon a prueba lo visto en la **Sección 10** (eventos SSE, salas broadcast, contratos RPC, *backpressure*, *Token Bucket* y *Circuit Breaker*). Todas las soluciones compilan en **Rust puro** con `cargo test`.

> ⬅️ **Volver al índice:** [[Clase-10-Backend-Tiempo-Real-gRPC-y-Async.md|Clase 10 · Tiempo Real, gRPC y Async]] · 🎨 **Mapa visual:** [[Clase-10-Mapa-de-Estudio.excalidraw]]

![Ruta de ejercicios de la Sección 10](img/ejercicios-clase-10.jpg)

---

## Reto 1 · Serializador SSE multilínea seguro (Básico)

**Conceptos:** Especificación `text/event-stream`, soporte de datos con múltiples líneas (`data:` por línea).

**Enunciado:**
Implementa `fn crear_sse(evento: &str, payload: &str) -> String` que:
- Emita `event: {evento}\n`.
- Por cada línea de `payload.lines()` emita `data: {linea}\n`.
- Cierre siempre con un `\n` adicional (`\n\n` final).

<details>
<summary>💡 Ver pista</summary>

En SSE, un salto de línea crudo dentro de `data:` rompería el frame; por eso cada línea del mensaje lleva su propio prefijo `data: `.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
fn crear_sse(evento: &str, payload: &str) -> String {
    let mut out = format!("event: {evento}\n");
    for linea in payload.lines() {
        out.push_str("data: ");
        out.push_str(linea);
        out.push('\n');
    }
    out.push('\n');
    out
}

fn main() {
    let frame = crear_sse("log", "linea 1\nlinea 2");
    assert_eq!(frame, "event: log\ndata: linea 1\ndata: linea 2\n\n");
    println!("SSE multilínea verificado ✓");
}
```

</details>

---

## Reto 2 · Despachador de salas de chat (Broadcast en memoria) (Básico)

**Conceptos:** `HashMap<String, Vec<String>>`, difusión filtrando al emisor.

**Enunciado:**
Crea `struct HubSalas` que permita `unirse(sala, usuario)` y `difundir(sala, emisor, msg) -> Vec<(String, String)>` devolviendo `(destinatario, mensaje)` para todos los miembros de la sala excepto `emisor`.

<details>
<summary>💡 Ver pista</summary>

Evita duplicados en `unirse` comprobando `!miembros.contains(&usuario)`.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
use std::collections::HashMap;

#[derive(Default)]
struct HubSalas {
    salas: HashMap<String, Vec<String>>,
}

impl HubSalas {
    fn unirse(&mut self, sala: &str, usuario: &str) {
        let lista = self.salas.entry(sala.to_string()).or_default();
        if !lista.iter().any(|u| u == usuario) {
            lista.push(usuario.to_string());
        }
    }

    fn difundir(&self, sala: &str, emisor: &str, msg: &str) -> Vec<(String, String)> {
        self.salas
            .get(sala)
            .map(|miembros| {
                miembros
                    .iter()
                    .filter(|u| u.as_str() != emisor)
                    .map(|u| (u.clone(), format!("[{emisor}]: {msg}")))
                    .collect()
            })
            .unwrap_or_default()
    }
}

fn main() {
    let mut hub = HubSalas::default();
    hub.unirse("rust", "ana");
    hub.unirse("rust", "luis");
    hub.unirse("rust", "sofia");

    let entregas = hub.difundir("rust", "ana", "Hola equipo");
    assert_eq!(entregas.len(), 2);
    assert_eq!(entregas[0].0, "luis");
    println!("Hub broadcast verificado -> {entregas:?} ✓");
}
```

</details>

---

## Reto 3 · *Rate Limiter* estilo *Token Bucket* (Intermedio)

**Conceptos:** Control de ráfagas, recarga proporcional al tiempo transcurrido, respuesta `429`.

**Enunciado:**
1. Crea `struct TokenBucket { capacidad: u32, tokens: u32, tasa_por_seg: u32, ultimo_seg: u64 }`.
2. Implementa `permitir(&mut self, ahora_seg: u64) -> bool` que recargue `(ahora_seg - ultimo_seg) * tasa_por_seg` tokens hasta `capacidad`, consuma 1 si hay disponibles y devuelva `true` o `false`.

<details>
<summary>💡 Ver pista</summary>

Usa `saturating_sub` y `saturating_add` para recargar tokens sin riesgo de desbordamiento entero.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
struct TokenBucket {
    capacidad: u32,
    tokens: u32,
    tasa_por_seg: u32,
    ultimo_seg: u64,
}

impl TokenBucket {
    fn nuevo(capacidad: u32, tasa_por_seg: u32, inicio_seg: u64) -> Self {
        Self { capacidad, tokens: capacidad, tasa_por_seg, ultimo_seg: inicio_seg }
    }

    fn permitir(&mut self, ahora_seg: u64) -> bool {
        let transcurrido = ahora_seg.saturating_sub(self.ultimo_seg) as u32;
        if transcurrido > 0 {
            let recarga = transcurrido.saturating_mul(self.tasa_por_seg);
            self.tokens = self.tokens.saturating_add(recarga).min(self.capacidad);
            self.ultimo_seg = ahora_seg;
        }
        if self.tokens > 0 {
            self.tokens -= 1;
            true
        } else {
            false
        }
    }
}

fn main() {
    let mut lim = TokenBucket::nuevo(2, 1, 100);
    assert!(lim.permitir(100));
    assert!(lim.permitir(100));
    assert!(!lim.permitir(100)); // 429 Too Many Requests
    assert!(lim.permitir(101));  // 1 segundo después: 1 token recargado
    println!("Token Bucket verificado ✓");
}
```

</details>

---

## Reto 4 · Enrutador RPC con códigos de estado gRPC (Intermedio)

**Conceptos:** Contratos tipados RPC, validación de *metadata* (`x-trace-id`), códigos `Ok`/`InvalidArgument`/`Unimplemented`.

**Enunciado:**
Crea `enum GrpcStatus { Ok(String), InvalidArgument(&'static str), Unimplemented }` y `fn atender_rpc(servicio: &str, metodo: &str, payload: &str) -> GrpcStatus` para `"pagos.ServicioPagos" / "Cobrar"` (exige `payload` parseable a `i64 > 0`).

<details>
<summary>💡 Ver pista</summary>

En gRPC, un servicio o método desconocido devuelve siempre `UNIMPLEMENTED` (código 12), no `404`.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
#[derive(Debug, PartialEq)]
enum GrpcStatus {
    Ok(String),
    InvalidArgument(&'static str),
    Unimplemented,
}

fn atender_rpc(servicio: &str, metodo: &str, payload: &str) -> GrpcStatus {
    match (servicio, metodo) {
        ("pagos.ServicioPagos", "Cobrar") => match payload.trim().parse::<i64>() {
            Ok(c) if c > 0 => GrpcStatus::Ok(format!("APROBADO:{c}")),
            _ => GrpcStatus::InvalidArgument("monto_centavos debe ser > 0"),
        },
        _ => GrpcStatus::Unimplemented,
    }
}

fn main() {
    assert_eq!(atender_rpc("pagos.ServicioPagos", "Cobrar", "5000"), GrpcStatus::Ok("APROBADO:5000".into()));
    assert_eq!(atender_rpc("pagos.ServicioPagos", "Cobrar", "-5"), GrpcStatus::InvalidArgument("monto_centavos debe ser > 0"));
    assert_eq!(atender_rpc("otro", "Ping", ""), GrpcStatus::Unimplemented);
    println!("Despachador gRPC verificado ✓");
}
```

</details>

---

## Reto 5 · *Circuit Breaker* con métricas y `cargo test` (Integrador)

**Conceptos:** Máquina de estados `Cerrado`/`Abierto`/`SemiAbierto`, rechazo rápido, pruebas unitarias completas.

**Enunciado:**
Construye `pub struct Breaker` que cuente también cuántas llamadas fueron **rechazadas en estado `Abierto`** (`rechazadas: u64`), soporte recuperación en `SemiAbierto` y vuelva a `Abierto` si la prueba en `SemiAbierto` falla. Escribe 2 tests en `#[cfg(test)] mod tests`.

<details>
<summary>💡 Ver pista</summary>

Cuando `permitir(ahora)` devuelve `false`, incrementa `self.rechazadas += 1` para exponer la métrica a Prometheus.

</details>

<details>
<summary>✅ Ver solución en Rust (ejecutable con `cargo test`)</summary>

```rust
#[derive(Debug, PartialEq)]
pub enum Estado {
    Cerrado(u32),
    Abierto(u64),
    SemiAbierto,
}

pub struct Breaker {
    max_fallos: u32,
    cooldown_ms: u64,
    pub estado: Estado,
    pub rechazadas: u64,
}

impl Breaker {
    pub fn nuevo(max_fallos: u32, cooldown_ms: u64) -> Self {
        Self { max_fallos, cooldown_ms, estado: Estado::Cerrado(0), rechazadas: 0 }
    }

    pub fn permitir(&mut self, ahora_ms: u64) -> bool {
        match self.estado {
            Estado::Cerrado(_) | Estado::SemiAbierto => true,
            Estado::Abierto(hasta) if ahora_ms >= hasta => {
                self.estado = Estado::SemiAbierto;
                true
            }
            Estado::Abierto(_) => {
                self.rechazadas += 1;
                false
            }
        }
    }

    pub fn fallo(&mut self, ahora_ms: u64) {
        match self.estado {
            Estado::Cerrado(n) if n + 1 < self.max_fallos => self.estado = Estado::Cerrado(n + 1),
            _ => self.estado = Estado::Abierto(ahora_ms + self.cooldown_ms),
        }
    }

    pub fn exito(&mut self) {
        self.estado = Estado::Cerrado(0);
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn abre_rechaza_y_recupera() {
        let mut b = Breaker::nuevo(2, 1_000);
        b.fallo(100);
        b.fallo(200);
        assert!(!b.permitir(500));
        assert!(!b.permitir(900));
        assert_eq!(b.rechazadas, 2);

        assert!(b.permitir(1_200));
        assert_eq!(b.estado, Estado::SemiAbierto);
        b.exito();
        assert_eq!(b.estado, Estado::Cerrado(0));
    }

    #[test]
    fn fallo_en_semiabierto_reabre_circuito() {
        let mut b = Breaker::nuevo(1, 500);
        b.fallo(100);
        assert!(b.permitir(600));
        b.fallo(600);
        assert!(!b.permitir(700));
    }
}
```

</details>

---

## Checklist de avance (Sección 10)

- [ ] Reto 1: Serializador SSE multilínea
- [ ] Reto 2: Hub de salas Broadcast
- [ ] Reto 3: *Token Bucket Rate Limiter*
- [ ] Reto 4: Enrutador con códigos gRPC
- [ ] Reto 5: *Circuit Breaker* con métricas y `cargo test`
