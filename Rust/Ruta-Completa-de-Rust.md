# 🦀 Ruta Completa de Estudio de Rust (Secciones 1 a 9)

Mapa maestro de todo tu temario de Rust en Obsidian: desde **Fundamentos** hasta **Microservicios en Producción (Axum + SQLx + Docker)** y **Aplicaciones de Escritorio Multiplataforma (Tauri v2 + SQLite)**.

```mermaid
flowchart TD
    S1["01 · Fundamentos"] --> S2["02 · Estructuras y Abstracciones"]
    S2 --> S3["03 · Lifetimes, Iteradores y Smart Pointers"]
    S3 --> S4["04 · Concurrencia y Asincronía"]
    S4 --> S5["05 · Producción y Proyecto CLI"]
    S5 --> S6["06 · Microservicios I (Axum)"]
    S6 --> S7["07 · Microservicios II (SQLx, JWT, Docker)"]
    S5 --> S8["08 · Escritorio I (Tauri v2, IPC, Estado)"]
    S8 --> S9["09 · Escritorio II (SQLite, Packaging, Proyecto)"]

    classDef core fill:#1e88e5,stroke:#0d47a1,color:#fff
    classDef micro fill:#7c3aed,stroke:#4c1d95,color:#fff
    classDef desk fill:#2e7d32,stroke:#1b5e20,color:#fff

    class S1,S2,S3,S4,S5 core
    class S6,S7 micro
    class S8,S9 desk
```

## Bloques del Curso

### Bloque 1 · Núcleo de Rust (Secciones 1–5)

| Sección | Índice | Mapa Excalidraw | Ejercicios (5 retos) |
|---|---|---|---|
| **01 · Fundamentos** | [[Seccion-01-Fundamentos/Clase-01-Fundamentos-de-Rust.md\|Clase 1]] | [[Seccion-01-Fundamentos/Clase-01-Mapa-de-Estudio.excalidraw\|Mapa 1]] | [[Seccion-01-Fundamentos/Ejercicios-Clase-01.md\|Ejercicios 1]] |
| **02 · Estructuras y Abstracciones** | [[Seccion-02-Estructuras-y-Abstracciones/Clase-02-Estructuras-y-Abstracciones.md\|Clase 2]] | [[Seccion-02-Estructuras-y-Abstracciones/Clase-02-Mapa-de-Estudio.excalidraw\|Mapa 2]] | [[Seccion-02-Estructuras-y-Abstracciones/Ejercicios-Clase-02.md\|Ejercicios 2]] |
| **03 · Lifetimes, Iteradores y Smart Pointers** | [[Seccion-03-Lifetimes-Iteradores-y-Smart-Pointers/Clase-03-Lifetimes-Iteradores-y-Smart-Pointers.md\|Clase 3]] | [[Seccion-03-Lifetimes-Iteradores-y-Smart-Pointers/Clase-03-Mapa-de-Estudio.excalidraw\|Mapa 3]] | [[Seccion-03-Lifetimes-Iteradores-y-Smart-Pointers/Ejercicios-Clase-03.md\|Ejercicios 3]] |
| **04 · Concurrencia y Asincronía** | [[Seccion-04-Concurrencia-y-Asincronia/Clase-04-Concurrencia-y-Asincronia.md\|Clase 4]] | [[Seccion-04-Concurrencia-y-Asincronia/Clase-04-Mapa-de-Estudio.excalidraw\|Mapa 4]] | [[Seccion-04-Concurrencia-y-Asincronia/Ejercicios-Clase-04.md\|Ejercicios 4]] |
| **05 · Producción y Proyecto CLI** | [[Seccion-05-Rust-en-Produccion-y-Proyecto-Final/Clase-05-Rust-en-Produccion-y-Proyecto-Final.md\|Clase 5]] | [[Seccion-05-Rust-en-Produccion-y-Proyecto-Final/Clase-05-Mapa-de-Estudio.excalidraw\|Mapa 5]] | [[Seccion-05-Rust-en-Produccion-y-Proyecto-Final/Ejercicios-Clase-05.md\|Ejercicios 5]] |

### Bloque 2 · Microservicios en Rust (Secciones 6–7)

| Sección | Índice | Mapa Excalidraw | Ejercicios (5 retos) |
|---|---|---|---|
| **06 · Microservicios I (Axum, DTOs, Capas)** | [[Seccion-06-Microservicios-Fundamentos-Axum/Clase-06-Microservicios-Fundamentos-Axum.md\|Clase 6]] | [[Seccion-06-Microservicios-Fundamentos-Axum/Clase-06-Mapa-de-Estudio.excalidraw\|Mapa 6]] | [[Seccion-06-Microservicios-Fundamentos-Axum/Ejercicios-Clase-06.md\|Ejercicios 6]] |
| **07 · Microservicios II (SQLx, JWT, Docker)** | [[Seccion-07-Microservicios-Produccion-SQLx-y-Docker/Clase-07-Microservicios-Produccion-SQLx-y-Docker.md\|Clase 7]] | [[Seccion-07-Microservicios-Produccion-SQLx-y-Docker/Clase-07-Mapa-de-Estudio.excalidraw\|Mapa 7]] | [[Seccion-07-Microservicios-Produccion-SQLx-y-Docker/Ejercicios-Clase-07.md\|Ejercicios 7]] |

### Bloque 3 · Aplicaciones de Escritorio en Rust (Secciones 8–9)

| Sección | Índice | Mapa Excalidraw | Ejercicios (5 retos) |
|---|---|---|---|
| **08 · Escritorio I (Tauri v2, IPC, Estado)** | [[Seccion-08-Escritorio-Tauri-Fundamentos/Clase-08-Escritorio-Tauri-Fundamentos.md\|Clase 8]] | [[Seccion-08-Escritorio-Tauri-Fundamentos/Clase-08-Mapa-de-Estudio.excalidraw\|Mapa 8]] | [[Seccion-08-Escritorio-Tauri-Fundamentos/Ejercicios-Clase-08.md\|Ejercicios 8]] |
| **09 · Escritorio II (SQLite, Packaging, Proyecto)** | [[Seccion-09-Escritorio-Tauri-Produccion-y-Proyecto/Clase-09-Escritorio-Tauri-Produccion-y-Proyecto.md\|Clase 9]] | [[Seccion-09-Escritorio-Tauri-Produccion-y-Proyecto/Clase-09-Mapa-de-Estudio.excalidraw\|Mapa 9]] | [[Seccion-09-Escritorio-Tauri-Produccion-y-Proyecto/Ejercicios-Clase-09.md\|Ejercicios 9]] |
