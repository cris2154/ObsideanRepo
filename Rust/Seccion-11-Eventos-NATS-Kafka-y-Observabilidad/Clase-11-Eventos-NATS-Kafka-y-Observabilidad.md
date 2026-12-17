# 🦀 Clase 11: Eventos (NATS / Kafka), Sagas, OpenTelemetry y Cloud (Sección 11)

Domina la columna vertebral de los sistemas distribuidos modernos en Rust: **arquitecturas orientadas a eventos** con **NATS JetStream / Kafka**, consistencia garantizada mediante **Outbox + Sagas + DLQ**, observabilidad distribuida (**OpenTelemetry + Prometheus**) y pipelines CI/CD ultrarrápidos con **`cargo-chef`**.

> 🎨 **Tablero visual en Excalidraw (importa los 4 documentos en vivo):** [[Clase-11-Mapa-de-Estudio.excalidraw]]
> 🧪 **Ejercicios prácticos (5 retos con pista y solución):** [[Ejercicios-Clase-11.md]]
> ⬅️ **Clase anterior:** [[../Seccion-10-Backend-Tiempo-Real-gRPC-y-Async/Clase-10-Backend-Tiempo-Real-gRPC-y-Async.md|Sección 10 · Tiempo Real, gRPC y Async]] · ➡️ **Siguiente clase:** [[../Seccion-12-Proxies-Redes-y-Sistemas-Distribuidos/Clase-12-Proxies-Redes-y-Sistemas-Distribuidos.md|Sección 12 · Proxies, Sharding y Consenso]]

## Ruta de la clase

![Mapa visual de la Clase 11](img/clase-11-mapa.jpg)

```mermaid
flowchart LR
    D1["01 · NATS y Kafka"] --> D2["02 · Outbox y Sagas"]
    D2 --> D3["03 · OpenTelemetry"]
    D3 --> D4["04 · cargo-chef y Cloud"]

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

1. [[Recursos-md/01-Arquitectura-Orientada-a-Eventos-NATS-y-Kafka.md|01 · Arquitectura Orientada a Eventos: NATS JetStream y Kafka]] — Pub/Sub vs colas, particiones, *consumer groups*, *acks* y entrega *at-least-once*.
2. [[Recursos-md/02-Outbox-Idempotencia-y-Sagas.md|02 · Transactional Outbox, DLQ y Patrón Saga]] — resolver el problema del *dual-write* (BD + Broker), reintentos hacia *Dead Letter Queue* y compensaciones en Sagas.
3. [[Recursos-md/03-OpenTelemetry-Trazas-y-Metricas-Prometheus.md|03 · OpenTelemetry, Trazas Distribuidas y Prometheus]] — los 3 pilares, `tracing-opentelemetry`, propagación de `traceparent` W3C y exportación de métricas Prometheus.
4. [[Recursos-md/04-CI-CD-Cargo-Chef-y-Despliegue-Cloud.md|04 · CI/CD con cargo-chef, Migraciones y Despliegue Cloud]] — acelerar builds Docker 10× con `cargo-chef`, migraciones *expand-contract* sin caídas y despliegue en Kubernetes / Azure / Fly.io.

## Objetivos al terminar esta sesión

- [ ] Elegir entre NATS JetStream y Kafka según latencia, retención y volumen de eventos.
- [ ] Aplicar el patrón *Transactional Outbox* y acciones compensatorias (*Saga*) sin perder consistencia.
- [ ] Propagar trazas (`traceparent`) entre microservicios y exponer métricas en formato Prometheus.
- [ ] Construir un `Dockerfile` con `cargo-chef` y migraciones *zero-downtime*.
