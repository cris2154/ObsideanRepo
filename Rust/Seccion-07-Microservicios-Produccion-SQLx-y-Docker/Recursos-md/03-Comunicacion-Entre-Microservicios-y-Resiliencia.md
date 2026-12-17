# 03 · Comunicación Entre Microservicios y Resiliencia

En una arquitectura de microservicios, **la red siempre falla tarde o temprano**: latencias inesperadas, reinicios o respuestas duplicadas. Un servicio en producción protege sus llamadas salientes con **timeouts**, **reintentos con backoff**, **idempotencia** y **eventos asíncronos**.

![Comunicación síncrona resiliente vs mensajería por eventos](../img/03-comunicacion-resiliencia.jpg)

## 1. Síncrono (`reqwest`) vs Asíncrono (Eventos / Colas)

| Estilo | Cuándo elegirlo | Ventaja | Riesgo si se abusa |
|---|---|---|---|
| **HTTP / gRPC (`reqwest` / `tonic`)** | Necesitas la respuesta inmediata (ej. validar stock antes de pagar) | Flujo simple y directo | Acoplamiento temporal: si B cae, A se degrada |
| **Eventos (NATS, Kafka, Redis Streams)** | Notificaciones, auditoría, emails, sincronización entre servicios | Desacople total y tolerancia a picos | Consistencia eventual (requiere idempotencia) |

## 2. Reutilizar `reqwest::Client` con *timeouts*

**Nunca** crees `reqwest::Client::new()` dentro de cada handler: crea **uno solo** en `AppState` (reutiliza el pool de conexiones TLS y HTTP/2):

```rust,ignore
use std::time::Duration;

pub fn crear_cliente_http() -> reqwest::Client {
    reqwest::Client::builder()
        .connect_timeout(Duration::from_secs(3))
        .timeout(Duration::from_secs(10))
        .build()
        .expect("No se pudo construir cliente HTTP")
}
```

## 3. Patrón de reintento con *backoff* exponencial + Idempotencia (Rust puro)

Reintenta **solo errores transitorios** (`503`, timeout de red) y **nunca** reintentes un `400 Bad Request`. Para operaciones críticas (`POST /pagos`), envía siempre una `Idempotency-Key` para evitar cobros duplicados:

```rust
#[derive(Debug, PartialEq)]
enum ErrorRemoto {
    Transitorio(&'static str), // 503, timeout -> sí reintentar
    Permanente(&'static str),  // 400, 404     -> NO reintentar
}

fn ejecutar_con_reintentos<T, F>(max_intentos: u32, mut operacion: F) -> Result<(T, Vec<u64>), ErrorRemoto>
where
    F: FnMut(u32) -> Result<T, ErrorRemoto>,
{
    let mut esperas_ms = Vec::new();
    for intento in 1..=max_intentos {
        match operacion(intento) {
            Ok(valor) => return Ok((valor, esperas_ms)),
            Err(ErrorRemoto::Permanente(msg)) => return Err(ErrorRemoto::Permanente(msg)),
            Err(ErrorRemoto::Transitorio(msg)) => {
                if intento == max_intentos {
                    return Err(ErrorRemoto::Transitorio(msg));
                }
                // Backoff exponencial: 100ms, 200ms, 400ms...
                let espera = 100_u64 * (1_u64 << (intento - 1));
                esperas_ms.push(espera);
            }
        }
    }
    unreachable!()
}

fn main() {
    let (res, backoffs) = ejecutar_con_reintentos(4, |intento| {
        if intento < 3 {
            Err(ErrorRemoto::Transitorio("503 Servicio ocupado"))
        } else {
            Ok("Pago confirmado")
        }
    })
    .unwrap();

    assert_eq!(res, "Pago confirmado");
    assert_eq!(backoffs, vec![100, 200]);

    // Un error permanente (ej. 400) aborta inmediatamente sin reintentar
    let perm = ejecutar_con_reintentos::<&str, _>(4, |_| Err(ErrorRemoto::Permanente("400 Bad Request")));
    assert_eq!(perm, Err(ErrorRemoto::Permanente("400 Bad Request")));
    println!("Éxito tras backoffs {backoffs:?} ms -> {res}");
}
```

> ==**💡 Regla práctica:** todo cliente HTTP saliente debe llevar **timeout obligatorio**, reintentos limitados solo ante errores transitorios y una **`Idempotency-Key`** en escrituras críticas (como pagos o creación de órdenes).==
