# 04 · OpenAPI (`utoipa`), Rate Limiting y Circuit Breaker

Tres piezas indispensables antes de exponer un backend a tráfico real: **documentación viva que nunca queda desactualizada (`utoipa`)**, protección contra abuso (**Token Bucket Rate Limiter**) y aislamiento frente a caídas de terceros (**Circuit Breaker**).

![OpenAPI utoipa, Token Bucket Rate Limiter y Circuit Breaker](../img/04-openapi-ratelimit-breaker.jpg)

## 1. Documentación OpenAPI / Swagger generada desde tus structs (`utoipa`)

```rust,ignore
use utoipa::{OpenApi, ToSchema};

#[derive(serde::Serialize, ToSchema)]
struct SaludResponse {
    estado: String,
    version: String,
}

#[utoipa::path(get, path = "/health", responses((status = 200, body = SaludResponse)))]
async fn health() -> axum::Json<SaludResponse> {
    axum::Json(SaludResponse { estado: "ok".into(), version: "1.0.0".into() })
}

#[derive(OpenApi)]
#[openapi(paths(health), components(schemas(SaludResponse)))]
struct ApiDoc;
```

## 2. *Token Bucket Rate Limiter* + *Circuit Breaker* (Rust puro testable)

El **Circuit Breaker** evita que un microservicio caído arrastre a todo el sistema: tras `umbral_fallos` errores seguidos, pasa a **`Abierto`** y responde rápido sin saturar sockets; pasado un tiempo, prueba una llamada en **`SemiAbierto`**.

```rust
#[derive(Debug, PartialEq)]
enum EstadoBreaker {
    Cerrado { fallos: u32 },
    Abierto { hasta_ms: u64 },
    SemiAbierto,
}

struct CircuitBreaker {
    umbral_fallos: u32,
    ventana_abierta_ms: u64,
    estado: EstadoBreaker,
}

impl CircuitBreaker {
    fn nuevo(umbral_fallos: u32, ventana_abierta_ms: u64) -> Self {
        Self {
            umbral_fallos,
            ventana_abierta_ms,
            estado: EstadoBreaker::Cerrado { fallos: 0 },
        }
    }

    fn permitir(&mut self, ahora_ms: u64) -> bool {
        match self.estado {
            EstadoBreaker::Cerrado { .. } | EstadoBreaker::SemiAbierto => true,
            EstadoBreaker::Abierto { hasta_ms } if ahora_ms >= hasta_ms => {
                self.estado = EstadoBreaker::SemiAbierto;
                true
            }
            EstadoBreaker::Abierto { .. } => false,
        }
    }

    fn registrar_exito(&mut self) {
        self.estado = EstadoBreaker::Cerrado { fallos: 0 };
    }

    fn registrar_fallo(&mut self, ahora_ms: u64) {
        match self.estado {
            EstadoBreaker::Cerrado { fallos } if fallos + 1 < self.umbral_fallos => {
                self.estado = EstadoBreaker::Cerrado { fallos: fallos + 1 };
            }
            _ => {
                self.estado = EstadoBreaker::Abierto {
                    hasta_ms: ahora_ms + self.ventana_abierta_ms,
                };
            }
        }
    }
}

fn main() {
    let mut cb = CircuitBreaker::nuevo(2, 5_000);
    assert!(cb.permitir(1_000));
    cb.registrar_fallo(1_000);
    cb.registrar_fallo(1_100); // Se abre hasta 6_100 ms
    assert!(!cb.permitir(2_000)); // Rechazo rápido sin golpear al servicio caído
    assert!(cb.permitir(6_200));  // Pasa a SemiAbierto para probar recuperación
    cb.registrar_exito();
    assert_eq!(cb.estado, EstadoBreaker::Cerrado { fallos: 0 });
    println!("Circuit Breaker verificado ✓");
}
```

> ==**💡 Regla práctica:** combina **Rate Limiting** en el borde (protege tu servicio de clientes abusivos con `429 Too Many Requests`) con **Circuit Breaker** en llamadas salientes (protege tu servicio cuando un tercero está caído).==
