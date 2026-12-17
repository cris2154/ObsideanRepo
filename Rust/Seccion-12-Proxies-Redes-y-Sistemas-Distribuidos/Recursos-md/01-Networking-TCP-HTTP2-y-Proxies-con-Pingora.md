# 01 · Networking TCP, Load Balancing y Proxies (`Pingora`)

Rust está desplazando a C/C++ en proxies de alto tráfico (Cloudflare **Pingora** sirve millones de peticiones/seg usando ~70% menos CPU y ~67% menos RAM que Nginx, sin vulnerabilidades de memoria).

![Reverse Proxy, Load Balancing y arquitectura tipo Cloudflare Pingora](../img/01-proxies-red-pingora.jpg)

## 1. Anatomía de un Proxy TCP bidireccional en Tokio

```rust,ignore
use tokio::io::copy_bidirectional;
use tokio::net::{TcpListener, TcpStream};

async fn correr_proxy_tcp(escucha: &str, destino: &str) -> std::io::Result<()> {
    let listener = TcpListener::bind(escucha).await?;
    loop {
        let (mut cliente, _) = listener.accept().await?;
        let upstream = destino.to_string();
        tokio::spawn(async move {
            if let Ok(mut backend) = TcpStream::connect(&upstream).await {
                // Copia bytes en ambas direcciones con cero bloqueo de hilos
                let _ = copy_bidirectional(&mut cliente, &mut backend).await;
            }
        });
    }
}
```

## 2. Algoritmos de Balanceo de Carga (*Load Balancing*)

| Estrategia | Cómo elige el backend | Cuándo conviene |
|---|---|---|
| **Round-Robin** | Rota secuencialmente (`0 → 1 → 2 → 0`) | Peticiones rápidas y homogéneas |
| **Least-Connections** | Elige el nodo sano con menos conexiones activas | Peticiones con tiempos variables (WebSockets, reportes) |
| **Consistent Hash** | Misma clave (`user_id` / IP) → mismo nodo | Caché local en memoria (*cache locality*) |

### Balanceador *Least-Connections* saltando nodos caídos (Rust puro)

```rust
#[derive(Debug)]
struct Backend {
    nombre: &'static str,
    sano: bool,
    activas: usize,
}

fn elegir_backend(nodos: &mut [Backend]) -> Option<&'static str> {
    let elegido = nodos
        .iter_mut()
        .filter(|n| n.sano)
        .min_by_key(|n| n.activas)?;
    elegido.activas += 1;
    Some(elegido.nombre)
}

fn main() {
    let mut pool = [
        Backend { nombre: "api-1", sano: true, activas: 12 },
        Backend { nombre: "api-2", sano: false, activas: 0 }, // Caído -> ignorado
        Backend { nombre: "api-3", sano: true, activas: 4 },
    ];

    assert_eq!(elegir_backend(&mut pool), Some("api-3"));
    assert_eq!(pool[2].activas, 5);
    println!("Balanceador Least-Connections verificado ✓");
}
```

> ==**💡 Regla práctica:** usa **`rustls`** (TLS escrito 100% en Rust) en lugar de OpenSSL cuando construyas clientes o proxies en producción: compilación trivial en contenedores Linux y cero fallos de memoria en el handshake TLS.==
