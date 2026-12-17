# 🦀 Clase 7: Microservicios II — PostgreSQL (SQLx), JWT, Resiliencia y Docker (Sección 7)

Lleva el microservicio construido en la **Sección 6** a **nivel de producción**: persistencia asíncrona y tipada con **PostgreSQL + SQLx**, autenticación **JWT + Argon2**, comunicación resiliente entre servicios (*timeouts*, *retries*, idempotencia y eventos), observabilidad con `tracing`, *graceful shutdown* y contenedores **Docker** ultraligeros.

> 🎨 **Tablero visual en Excalidraw (importa los 4 documentos en vivo):** [[Clase-07-Mapa-de-Estudio.excalidraw]]
> 🧪 **Ejercicios prácticos (5 retos con pista y solución):** [[Ejercicios-Clase-07.md]]
> ⬅️ **Clase anterior:** [[../Seccion-06-Microservicios-Fundamentos-Axum/Clase-06-Microservicios-Fundamentos-Axum.md|Sección 6 · Microservicios I (Axum)]] · ➡️ **Siguiente clase:** [[../Seccion-08-Escritorio-Tauri-Fundamentos/Clase-08-Escritorio-Tauri-Fundamentos.md|Sección 8 · Aplicaciones de Escritorio I (Tauri v2)]]

## Ruta de la clase

![Mapa visual de la Clase 7](img/clase-07-mapa.jpg)

```mermaid
flowchart LR
    D1["01 · PostgreSQL + SQLx"] --> D2["02 · JWT y Argon2"]
    D2 --> D3["03 · Resiliencia y Eventos"]
    D3 --> D4["04 · Tracing y Docker"]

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

1. [[Recursos-md/01-Persistencia-PostgreSQL-con-SQLx.md|01 · Persistencia en PostgreSQL con SQLx]] — `PgPool`, migraciones versionadas (`sqlx migrate`), consultas verificadas (`query_as!`) y transacciones atómicas.
2. [[Recursos-md/02-Autenticacion-JWT-Argon2-y-Autorizacion.md|02 · Autenticación JWT, Argon2 y Extractor AuthUser]] — *hashing* seguro de contraseñas, tokens JWT firmados, extractor `FromRequestParts` y control de roles (RBAC).
3. [[Recursos-md/03-Comunicacion-Entre-Microservicios-y-Resiliencia.md|03 · Comunicación Entre Microservicios y Resiliencia]] — `reqwest::Client` compartido, *timeouts*, *retries* con *backoff*, claves de idempotencia y eventos asíncronos (NATS/Kafka).
4. [[Recursos-md/04-Observabilidad-Graceful-Shutdown-y-Docker.md|04 · Observabilidad, Graceful Shutdown y Docker Multi-Stage]] — logs estructurados con `tracing`, `/health` vs `/ready`, apagado ordenado con `tokio::signal` e imágenes Docker de ~15 MB.

## Objetivos al terminar esta sesión

- [ ] Conectar Axum a PostgreSQL con `PgPool`, correr migraciones y usar transacciones atómicas con rollback seguro.
- [ ] Proteger endpoints con un extractor `AuthUser` basado en JWT y guardar contraseñas solo como hash Argon2.
- [ ] Llamar a otros servicios con *timeouts*, reintentos con *backoff* e idempotencia (o eventos desacoplados).
- [ ] Empaquetar tu microservicio en un `Dockerfile` *multi-stage* con `tracing` JSON y *graceful shutdown*.
