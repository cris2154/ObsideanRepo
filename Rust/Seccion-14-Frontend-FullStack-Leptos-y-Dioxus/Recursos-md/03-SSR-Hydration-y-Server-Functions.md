# 03 · SSR, *Hydration* y *Server Functions* (`#[server]`)

Una SPA pura en WASM obliga al navegador a descargar el `.wasm` antes de pintar la pantalla. Con **SSR (*Server-Side Rendering*) + Hydration** (en Leptos y Dioxus Fullstack), el servidor **Axum** entrega HTML completo al instante (excelente SEO y LCP) y luego el `.wasm` "hidrata" solo la interactividad.

![Flujo completo de SSR, Hydration y Server Functions compartidas](../img/03-ssr-hydration-serverfn.jpg)

## 1. Compilación condicional: mismo archivo en Servidor y en Navegador

En un proyecto Leptos/Dioxus full-stack, Cargo compila tu crate **dos veces** con *features*:
- `--features ssr` → compila a binario nativo (tiene acceso a `PgPool`, `sqlx`, variables secretas).
- `--features hydrate` → compila a `wasm32` (corre en el navegador, jamás incluye credenciales ni `sqlx`).

## 2. La magia de `#[server]`: RPC automático con tipos compartidos

Escribes una función `#[server]` **una sola vez**: en el servidor se registra como ruta HTTP en Axum, y en el cliente el macro la reemplaza por una llamada `fetch()` tipada:

```rust,ignore
use leptos::prelude::*;
use serde::{Deserialize, Serialize};

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct ResumenVentas {
    pub total_ordenes: u64,
    pub monto_centavos: i64,
}

#[server(ObtenerResumen, "/api")]
pub async fn obtener_resumen(anio: u16) -> Result<ResumenVentas, ServerFnError> {
    // Este cuerpo SOLO se compila en el servidor (nunca llega al bundle WASM del cliente!)
    Ok(ResumenVentas { total_ordenes: u64::from(anio), monto_centavos: 125_000 })
}
```

> **Ventaja brutal:** si cambias un campo en `ResumenVentas` o un parámetro de `obtener_resumen`, el **compilador te marca error inmediatamente** en el componente de frontend antes de desplegar. Cero desincronización entre frontend y backend.

## 3. Simulación del límite SSR vs Cliente con `#[cfg(...)]` y rutas tipadas (Rust puro)

```rust
#[derive(Debug, PartialEq)]
enum RutaWeb {
    Inicio,
    DetalleProducto(u64),
    NoEncontrada,
}

impl RutaWeb {
    fn parsear(path: &str) -> Self {
        if path == "/" {
            return Self::Inicio;
        }
        if let Some(id_str) = path.strip_prefix("/productos/") {
            if let Ok(id) = id_str.parse::<u64>() {
                return Self::DetalleProducto(id);
            }
        }
        Self::NoEncontrada
    }

    fn url(&self) -> String {
        match self {
            Self::Inicio => String::from("/"),
            Self::DetalleProducto(id) => format!("/productos/{id}"),
            Self::NoEncontrada => String::from("/404"),
        }
    }
}

fn main() {
    let r = RutaWeb::parsear("/productos/77");
    assert_eq!(r, RutaWeb::DetalleProducto(77));
    assert_eq!(r.url(), "/productos/77");
    assert_eq!(RutaWeb::parsear("/productos/mal"), RutaWeb::NoEncontrada);
    println!("Enrutamiento tipado SSR/Cliente verificado ✓");
}
```

> ==**💡 Regla práctica:** usa **islands architecture** (en Leptos `#[island]` o en Astro `client:visible`) para enviar al navegador el WASM únicamente de los widgets interactivos y mantener el HTML estático súper liviano.==
