# 02 · gRPC y Protocol Buffers con Tonic

Cuando tus microservicios hablan **entre sí** (servicio de Pedidos ↔ Inventario ↔ Pagos), JSON sobre REST desperdicia CPU parseando texto y carece de contrato binario estricto. **gRPC** usa **HTTP/2 + Protocol Buffers** y **`tonic`** es la implementación estándar de Rust sobre Tokio y Tower.

![Flujo de contrato .proto, build.rs y comunicación gRPC con Tonic](../img/02-grpc-protobuf-tonic.jpg)

## 1. Contrato único en `proto/pagos.proto`

```protobuf
syntax = "proto3";
package pagos;

service ServicioPagos {
  rpc Cobrar (CobroRequest) returns (CobroResponse);           // Unario
  rpc SeguirEstado (EstadoRequest) returns (stream EventoPago); // Server streaming
}

message CobroRequest {
  string orden_id = 1;
  int64 monto_centavos = 2;
}

message CobroResponse {
  string transaccion_id = 1;
  bool aprobado = 2;
}
```

## 2. Compilar `.proto` a tipos Rust en `build.rs` y servir con `tonic`

```rust,ignore
// build.rs (ejecutado automáticamente por Cargo)
fn main() -> Result<(), Box<dyn std::error::Error>> {
    tonic_build::compile_protos("proto/pagos.proto")?;
    Ok(())
}

// src/main.rs (servidor gRPC)
use tonic::{Request, Response, Status};

#[tonic::async_trait]
impl ServicioPagos for MiServicioPagos {
    async fn cobrar(&self, req: Request<CobroRequest>) -> Result<Response<CobroResponse>, Status> {
        let datos = req.into_inner();
        if datos.monto_centavos <= 0 {
            return Err(Status::invalid_argument("Monto debe ser positivo"));
        }
        Ok(Response::new(CobroResponse {
            transaccion_id: format!("TX-{}", datos.orden_id),
            aprobado: true,
        }))
    }
}
```

## 3. REST vs gRPC (cuándo usar cada uno)

| Criterio | REST + JSON (Axum) | gRPC + Protobuf (Tonic) |
|---|---|---|
| Consumidor principal | Navegadores, apps móviles, APIs públicas | Microservicios internos, alta frecuencia, streaming |
| Serialización | Texto legible (JSON) | Binario compacto (3–10× más rápido y pequeño) |
| Contrato | Manual o OpenAPI | Archivo `.proto` compilado a Rust/Go/TS/Python |
| Multiplexación | HTTP/1.1 o HTTP/2 | HTTP/2 nativo (un solo TCP para miles de RPCs) |

### Mapeo limpio de errores de dominio a códigos gRPC (Rust puro)

```rust
#[derive(Debug, PartialEq)]
enum GrpcCode {
    InvalidArgument,
    NotFound,
    AlreadyExists,
    Internal,
}

enum PagoError {
    MontoInvalido,
    OrdenNoExiste,
    Duplicado,
    FalloDb,
}

fn mapear_a_grpc(err: &PagoError) -> GrpcCode {
    match err {
        PagoError::MontoInvalido => GrpcCode::InvalidArgument,
        PagoError::OrdenNoExiste => GrpcCode::NotFound,
        PagoError::Duplicado => GrpcCode::AlreadyExists,
        PagoError::FalloDb => GrpcCode::Internal,
    }
}

fn main() {
    assert_eq!(mapear_a_grpc(&PagoError::MontoInvalido), GrpcCode::InvalidArgument);
    assert_eq!(mapear_a_grpc(&PagoError::OrdenNoExiste), GrpcCode::NotFound);
    assert_eq!(mapear_a_grpc(&PagoError::Duplicado), GrpcCode::AlreadyExists);
    assert_eq!(mapear_a_grpc(&PagoError::FalloDb), GrpcCode::Internal);
    println!("Mapeo dominio -> Status gRPC verificado ✓");
}
```

> ==**💡 Regla práctica:** usa **REST (Axum)** en el borde hacia clientes externos/navegadores y **gRPC (Tonic)** para llamadas internas de alta frecuencia entre tus microservicios. Además, como ambos usan **Tower**, comparten exactamente los mismos middlewares de tracing y timeouts.==
