# 03 · Estado Compartido (`State<AppState>`) y Arquitectura por Capas

Un microservicio real nunca mete toda la lógica dentro de los handlers. Siguiendo lo aprendido en las **Secciones 4 y 5**, compartes dependencias con **`Arc`** (`State<AppState>`) y separas claramente **handlers → servicios → repositorios**.

![Estado compartido State y arquitectura por capas en Axum](../img/03-state-extractores-capas.jpg)

## 1. Estructura de carpetas de un microservicio limpio

```text
servicio_pedidos/
├── Cargo.toml
└── src/
    ├── main.rs            # Construye AppState, arma Router y levanta TcpListener
    ├── lib.rs             # Expone `crear_router(state)` para tests de integración
    ├── error.rs           # `AppError` + `IntoResponse`
    ├── handlers/          # Capa HTTP: recibe extractores y llama a `services/`
    ├── services/          # Reglas de negocio puras (sin depender de HTTP)
    └── repositories/      # Traits de persistencia + impl (Memoria / PostgreSQL)
```

## 2. Estado compartido *thread-safe* con `Arc<RwLock<...>>` (aplicando Sección 4)

Como múltiples peticiones llegan en paralelo, `AppState` debe ser barato de clonar (`#[derive(Clone)]` envolviendo recursos en `Arc`):

```rust
use std::collections::HashMap;
use std::sync::{Arc, RwLock};

#[derive(Debug, Clone, PartialEq)]
pub struct Pedido {
    pub id: u64,
    pub cliente: String,
    pub total: f64,
}

pub trait PedidoRepo: Send + Sync {
    fn crear(&self, cliente: String, total: f64) -> Pedido;
    fn obtener(&self, id: u64) -> Option<Pedido>;
}

#[derive(Default)]
pub struct PedidoRepoMemoria {
    datos: RwLock<(u64, HashMap<u64, Pedido>)>,
}

impl PedidoRepo for PedidoRepoMemoria {
    fn crear(&self, cliente: String, total: f64) -> Pedido {
        let mut guard = self.datos.write().expect("RwLock envenenado");
        guard.0 += 1;
        let id = guard.0;
        let pedido = Pedido { id, cliente, total };
        guard.1.insert(id, pedido.clone());
        pedido
    }

    fn obtener(&self, id: u64) -> Option<Pedido> {
        let guard = self.datos.read().expect("RwLock envenenado");
        guard.1.get(&id).cloned()
    }
}

#[derive(Clone)]
pub struct AppState {
    pub pedidos: Arc<dyn PedidoRepo>,
}

fn main() {
    let state = AppState {
        pedidos: Arc::new(PedidoRepoMemoria::default()),
    };

    // Clonar `AppState` por petición solo incrementa el contador atómico de Arc
    let state_req = state.clone();
    let p = state_req.pedidos.crear(String::from("Ana"), 250.0);
    println!("Creado y recuperado: {:?}", state.pedidos.obtener(p.id));
}
```

## 3. Cómo se inyecta `AppState` en Axum

```rust,ignore
use axum::{extract::{Path, State}, routing::{get, post}, Json, Router};

pub fn crear_router(state: AppState) -> Router {
    Router::new()
        .route("/pedidos", post(crear_pedido_handler))
        .route("/pedidos/{id}", get(obtener_pedido_handler))
        .with_state(state)
}

async fn obtener_pedido_handler(
    State(state): State<AppState>,
    Path(id): Path<u64>,
) -> Result<Json<Pedido>, ApiError> {
    let pedido = state.pedidos.obtener(id).ok_or(ApiError::NoEncontrado(id))?;
    Ok(Json(pedido))
}
```

> ==**💡 Regla práctica:** pon siempre `crear_router(state: AppState) -> Router` en `src/lib.rs`. Así tu `main.rs` lo sirve en el puerto `3000` y tus tests pueden probar exactamente el mismo router en memoria inyectando `PedidoRepoMemoria`.==
