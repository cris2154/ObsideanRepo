# 03 · OpenTelemetry, Trazas Distribuidas y Métricas Prometheus

Cuando una petición del usuario cruza 4 microservicios (Gateway → Auth → Pedidos → Pagos) y tarda 3 segundos, los logs aislados no alcanzan. Necesitas los **3 pilares de observabilidad**: **Logs estructurados**, **Trazas distribuidas (`trace_id`)** y **Métricas (`Prometheus`)**.

![Los 3 pilares de observabilidad: OpenTelemetry, traceparent y Prometheus](../img/03-opentelemetry-prometheus.jpg)

## 1. Propagación de trazas W3C (`traceparent`)

El estándar W3C usa un header HTTP único que viaja por todos los servicios:
`traceparent: 00-<trace_id_32_hex>-<span_id_16_hex>-01`

En Rust, **`tracing` + `tracing-opentelemetry`** captura automáticamente cada `#[tracing::instrument]` como un *span* y lo exporta vía OTLP a **Jaeger / Tempo / Datadog / Azure Monitor**:

```rust,ignore
use tracing::instrument;

#[instrument(skip(pool), fields(orden_id = %orden_id))]
async fn procesar_orden(pool: &PgPool, orden_id: u64) -> Result<(), AppError> {
    tracing::info!("Consultando inventario para la orden");
    // Cada llamada hija hereda el mismo trace_id automáticamente
    Ok(())
}
```

## 2. Las 4 métricas RED obligatorias en cualquier microservicio

- **R**ate (peticiones/segundo) → **Counter** (`http_requests_total`)
- **E**rrors (tasa de `5xx` / `4xx`) → **Counter** (`http_errors_total`)
- **D**uration (latencia p50, p95, p99) → **Histogram** (`http_request_duration_seconds`)
- **Saturación** (conexiones activas en pool) → **Gauge** (`db_pool_active_connections`)

## 3. Exportador de texto Prometheus + parser `traceparent` (Rust puro)

```rust
fn parsear_traceparent(header: &str) -> Option<(&str, &str)> {
    let partes: Vec<&str> = header.trim().split('-').collect();
    if partes.len() != 4 || partes[0] != "00" || partes[1].len() != 32 || partes[2].len() != 16 {
        return None;
    }
    Some((partes[1], partes[2]))
}

fn render_prometheus(ruta: &str, ok: u64, err: u64) -> String {
    format!(
        "# TYPE http_requests_total counter\n\
         http_requests_total{{ruta=\"{ruta}\",status=\"2xx\"}} {ok}\n\
         http_requests_total{{ruta=\"{ruta}\",status=\"5xx\"}} {err}\n"
    )
}

fn main() {
    let tp = "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01";
    let (trace_id, span_id) = parsear_traceparent(tp).unwrap();
    assert_eq!(trace_id.len(), 32);
    assert_eq!(span_id.len(), 16);

    let metrica = render_prometheus("/pedidos", 120, 2);
    assert!(metrica.contains("status=\"2xx\"} 120"));
    println!("trace_id={trace_id} | Prometheus OK ✓");
}
```

> ==**💡 Regla práctica:** usa siempre `#[instrument(skip(password, token, pool))]` para evitar registrar secretos en tus trazas y mide latencias en **percentiles (p95 / p99)**, nunca solo con promedios (los promedios ocultan picos graves).==
