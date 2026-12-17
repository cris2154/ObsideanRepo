# 🦀 Clase 12: Proxies de Red, Sharding y Consenso Distribuido (Sección 12)

Cierra el bloque de **Cloud y Sistemas Distribuidos (10–12)** entendiendo cómo funcionan las piezas de infraestructura que hoy la industria reescribe en Rust: **proxies de red ultrarrápidos (Pingora / Tokio)**, **Consistent Hashing**, **Replicación con Quórums y Consenso Raft**, y un **Gateway Distribuido** completo y testeado.

> 🎨 **Tablero visual en Excalidraw (importa los 4 documentos en vivo):** [[Clase-12-Mapa-de-Estudio.excalidraw]]
> 🧪 **Ejercicios prácticos (5 retos con pista y solución):** [[Ejercicios-Clase-12.md]]
> ⬅️ **Clase anterior:** [[../Seccion-11-Eventos-NATS-Kafka-y-Observabilidad/Clase-11-Eventos-NATS-Kafka-y-Observabilidad.md|Sección 11 · Eventos y OpenTelemetry]] · ➡️ **Siguiente bloque:** [[../Seccion-13-WebAssembly-y-Aceleracion-Web/Clase-13-WebAssembly-y-Aceleracion-Web.md|Sección 13 · WebAssembly y Aceleración Web]]

## Ruta de la clase

![Mapa visual de la Clase 12](img/clase-12-mapa.jpg)

```mermaid
flowchart LR
    D1["01 · Proxies y Pingora"] --> D2["02 · Consistent Hashing"]
    D2 --> D3["03 · Quórums y Raft"]
    D3 --> D4["04 · Gateway Distribuido"]

    classDef c1 fill:#1e88e5,stroke:#0d47a1,color:#fff
    classDef c2 fill:#7c3aed,stroke:#4c1d95,color:#fff
    classDef c3 fill:#ea580c,stroke:#9a3412,color:#fff
    classDef c4 fill:#2e7d32,stroke:#1b5e20,color:#fff

    class D1 c1
    class D2 c2
    class D3 c3
    class D4 c4
```

## Documentos incluidos en esta clase

1. [[Recursos-md/01-Networking-TCP-HTTP2-y-Proxies-con-Pingora.md|01 · Networking TCP, Load Balancing y Proxies (Pingora)]] — `TcpListener`, `copy_bidirectional`, *Round-Robin* / *Least-Connections*, TLS con `rustls` y por qué Cloudflare reemplazó Nginx con Pingora en Rust.
2. [[Recursos-md/02-Consistent-Hashing-y-Sharding.md|02 · Consistent Hashing y Sharding sin Rebalanceo Masivo]] — anillo de hash con `BTreeMap`, nodos virtuales (*vnodes*) y distribución uniforme de claves/cachés.
3. [[Recursos-md/03-Replicacion-Quorums-y-Consenso-Raft.md|03 · Replicación, Quórums (W+R>N) y Consenso Raft]] — Líder–Seguidor, teorema CAP/PACELC, elección de líder por términos y replicación de log en Raft.
4. [[Recursos-md/04-Proyecto-Integrador-Gateway-Distribuido.md|04 · Proyecto Integrador: API Gateway y Balanceador en Rust]] — núcleo completo y testeado combinando enrutamiento por prefijo, balanceo con *health-checks*, *consistent hashing* y *circuit breaker*.

## Objetivos al terminar esta sesión

- [ ] Explicar cómo opera un *reverse proxy* en Rust y elegir entre *Round-Robin*, *Least-Connections* y *Hash*.
- [ ] Implementar un anillo de **Consistent Hashing** con `BTreeMap` y nodos virtuales.
- [ ] Razonar sobre quórums (`W + R > N`), particiones de red (CAP) y elección de líder en **Raft**.
- [ ] Construir y verificar con `cargo test` un núcleo de API Gateway tolerante a nodos caídos.
