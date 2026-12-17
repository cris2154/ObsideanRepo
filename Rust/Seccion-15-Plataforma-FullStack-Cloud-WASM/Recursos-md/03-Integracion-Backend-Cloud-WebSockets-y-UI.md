# 03 · Integración End-to-End: Edge → Axum → NATS → UI WASM

Así se conectan todas las piezas que aprendiste en las **Secciones 6–14** en una arquitectura real de producción:

![Arquitectura End-to-End: Navegador WASM, Edge, Axum, NATS, PostgreSQL y OpenTelemetry](../img/03-integracion-end-to-end.jpg)

## 1. Recorrido completo de una acción del usuario (en milisegundos)

1. **Navegador (React/Astro + WASM o Leptos):** valida el formulario localmente con `crates/dominio` (0 ms) y envía la petición con header `traceparent` y `Idempotency-Key`.
2. **Edge (Cloudflare Worker en Rust):** valida formato de JWT, aplica *rate limit* por IP y sirve `GET` cacheados sin despertar al origen.
3. **API Gateway / Backend (Axum + Tower):** autentica `AuthUser`, persiste en **PostgreSQL (SQLx)** + tabla **Outbox** dentro de la misma transacción atómica.
4. **Eventos (NATS JetStream / Kafka):** publica el evento hacia microservicios internos vía **gRPC (`tonic`)** o consumidores idempotentes.
5. **Tiempo Real (WebSockets / SSE):** empuja la actualización en vivo al dashboard del usuario, donde el **Motor WASM** actualiza gráficas y filtros a 60 FPS.
6. **Observabilidad (OpenTelemetry + Prometheus):** cada salto comparte el mismo `trace_id` de extremo a extremo.

## 2. Validación de pipeline de telemetría en Rust puro

```rust
#[derive(Debug, PartialEq)]
struct ContextoRequest {
    trace_id: String,
    idempotency_key: String,
    origen_edge: &'static str,
}

fn construir_contexto(trace_id: &str, idem_key: &str, pais: &str) -> Result<ContextoRequest, &'static str> {
    if trace_id.len() != 32 {
        return Err("trace_id debe tener 32 caracteres hex");
    }
    if idem_key.trim().is_empty() {
        return Err("Falta Idempotency-Key");
    }
    let origen_edge = match pais {
        "PE" | "CL" | "CO" => "edge-latam",
        "ES" | "DE" => "edge-eu",
        _ => "edge-us",
    };
    Ok(ContextoRequest {
        trace_id: trace_id.to_string(),
        idempotency_key: idem_key.trim().to_string(),
        origen_edge,
    })
}

fn main() {
    let ctx = construir_contexto("4bf92f3577b34da6a3ce929d0e0e4736", "req-99", "PE").unwrap();
    assert_eq!(ctx.origen_edge, "edge-latam");
    assert!(construir_contexto("corto", "req-99", "PE").is_err());
    println!("Contexto distribuido Edge->Backend verificado -> {ctx:?} ✓");
}
```

> ==**💡 Regla práctica:** no construyas todo esto el día 1 para un MVP. Empieza con **un monolito modular en Rust (Axum + SQLx + `crates/dominio`)**; cuando el tráfico o el equipo crezcan, extraer un módulo a microservicio gRPC o añadir un Edge Worker WASM será trivial porque las fronteras con `trait` ya existen.==
