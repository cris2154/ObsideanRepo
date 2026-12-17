# 01 · Arquitectura Orientada a Eventos: NATS JetStream y Kafka

En lugar de encadenar 5 llamadas HTTP síncronas (si falla una, todo se detiene), un microservicio publica un **evento de dominio** (`PedidoPagado`) en un broker y los demás servicios reaccionan de forma independiente y resiliente.

![NATS JetStream vs Apache Kafka: particiones y consumer groups](../img/01-eventos-nats-kafka.jpg)

## 1. NATS JetStream vs Apache Kafka (en ecosistema Rust)

| Criterio | **NATS JetStream** (`async-nats`) | **Apache Kafka / Redpanda** (`rdkafka`) |
|---|---|---|
| Operación | 1 solo binario ligero (~20 MB), trivial de operar | Más pesado (cluster, particiones, brokers) |
| Latencia | Sub-milisegundo | Milisegundos bajos, enorme *throughput* sostenido |
| Enrutamiento | Subjects con wildcards (`pedidos.*.pagado`) | Topics divididos en particiones por *partition key* |
| Cuándo elegirlo | Microservicios ágiles, RPC sobre mensajería, Edge/Cloud | Analítica masiva, *event streaming* de millones/seg |

## 2. Publicar y consumir con `async-nats` (Rust)

```rust,ignore
use async_nats::jetstream;

async fn publicar_y_consumir() -> Result<(), Box<dyn std::error::Error>> {
    let client = async_nats::connect("nats://127.0.0.1:4222").await?;
    let js = jetstream::new(client);

    // Publicación durable con confirmación del broker
    js.publish("pedidos.creado", "{\"id\":101}".into()).await?.await?;
    Ok(())
}
```

## 3. Enrutamiento de *subjects* con wildcards (`*` y `>`) y particionamiento (Rust puro)

Así garantiza Kafka orden por entidad (`hash(clave) % particiones`) y así filtra NATS patrones de *subject*:

```rust
fn coincide_subject_nats(patron: &str, subject: &str) -> bool {
    let p: Vec<&str> = patron.split('.').collect();
    let s: Vec<&str> = subject.split('.').collect();
    let (mut i, mut j) = (0, 0);

    while i < p.len() && j < s.len() {
        if p[i] == ">" {
            return true; // '>' coincide con 1 o más tokens restantes
        }
        if p[i] != "*" && p[i] != s[j] {
            return false;
        }
        i += 1;
        j += 1;
    }
    i == p.len() && j == s.len()
}

fn elegir_particion(clave: &str, num_particiones: usize) -> usize {
    let hash = clave.bytes().fold(0_u64, |acc, b| acc.wrapping_mul(31).wrapping_add(u64::from(b)));
    (hash as usize) % num_particiones
}

fn main() {
    assert!(coincide_subject_nats("pedidos.*.pagado", "pedidos.pe.pagado"));
    assert!(!coincide_subject_nats("pedidos.*.pagado", "pedidos.pe.cancelado"));
    assert!(coincide_subject_nats("eventos.>", "eventos.pagos.tarjeta.ok"));

    let p1 = elegir_particion("cliente-42", 8);
    let p2 = elegir_particion("cliente-42", 8);
    assert_eq!(p1, p2); // Misma clave -> siempre misma partición (orden garantizado)
    println!("Wildcards NATS y particionamiento determinista (p={p1}) verificados ✓");
}
```

> ==**💡 Regla práctica:** en sistemas distribuidos asume siempre entrega ***at-least-once*** (un mensaje puede llegar duplicado tras un reintento). Haz que **cada consumidor sea idempotente** guardando el `event_id` ya procesado.==
