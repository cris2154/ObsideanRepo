# 🦀 Clase 9: Aplicaciones de Escritorio II — SQLite, Background, Empaquetado y Proyecto Final (Sección 9)

Lleva tu aplicación **Tauri v2** de prototipo a **software de escritorio instalable y profesional**: persistencia local *offline-first* con **SQLite** y diálogos nativos, tareas pesadas en segundo plano sin trabar la UI (incluyendo *sidecars* y cancelación segura), instaladores nativos con auto-actualización firmada y un **Proyecto Integrador** completo (Gestor de Notas Offline-First).

> 🎨 **Tablero visual en Excalidraw (importa los 4 documentos en vivo):** [[Clase-09-Mapa-de-Estudio.excalidraw]]
> 🧪 **Ejercicios prácticos (5 retos con pista y solución):** [[Ejercicios-Clase-09.md]]
> ⬅️ **Clase anterior:** [[../Seccion-08-Escritorio-Tauri-Fundamentos/Clase-08-Escritorio-Tauri-Fundamentos.md|Sección 8 · Escritorio I (Tauri v2)]] · ➡️ **Siguiente bloque:** [[../Seccion-10-Backend-Tiempo-Real-gRPC-y-Async/Clase-10-Backend-Tiempo-Real-gRPC-y-Async.md|Sección 10 · Tiempo Real, gRPC y Async]] · 🗺️ [[../Ruta-Completa-de-Rust.md|Ruta Completa (1–15)]]

## Ruta de la clase

![Mapa visual de la Clase 9](img/clase-09-mapa.jpg)

```mermaid
flowchart LR
    D1["01 · SQLite y Archivos"] --> D2["02 · Background y Sidecars"]
    D2 --> D3["03 · Bundles y Updater"]
    D3 --> D4["04 · Proyecto Desktop"]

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

1. [[Recursos-md/01-Persistencia-Local-SQLite-y-Archivos.md|01 · Persistencia Local: SQLite, Rutas del SO y Diálogos]] — `app_data_dir()` portable, guardado atómico de archivos, `tauri-plugin-dialog` y **SQLite** embebido (`rusqlite` / `sqlx::sqlite`) en modo WAL.
2. [[Recursos-md/02-Tareas-en-Segundo-Plano-Sidecars-y-Hardware.md|02 · Tareas en Segundo Plano, Cancelación y Sidecars]] — UI siempre fluida a 60 FPS con `spawn_blocking`, cancelación cooperativa con `Arc<AtomicBool>`, notificaciones nativas y *sidecars* (`ffmpeg`, `pg_dump`).
3. [[Recursos-md/03-Empaquetado-Firmado-y-AutoActualizacion.md|03 · Empaquetado Nativo, Firmado y Auto-Actualización]] — `tauri.conf.json`, instaladores `.deb`/`.AppImage`/`.msi`/`.dmg`, `tauri-plugin-updater` con firma criptográfica y releases en GitHub Actions.
4. [[Recursos-md/04-Proyecto-Integrador-App-Desktop-Notas.md|04 · Proyecto Integrador: App Desktop de Notas Offline-First]] — núcleo completo en Rust puro listo para conectar a `#[tauri::command]`: búsqueda instantánea, etiquetas, persistencia atómica y suite de tests.

## Objetivos al terminar esta sesión

- [ ] Guardar datos del usuario en `app_data_dir()` usando SQLite en modo WAL o escritura atómica sin corromper archivos.
- [ ] Ejecutar procesos pesados o *sidecars* en segundo plano con cancelación limpia (`AtomicBool`) sin bloquear la interfaz.
- [ ] Configurar `tauri.conf.json` para generar instaladores nativos y actualizaciones firmadas con `tauri-plugin-updater`.
- [ ] Construir y testear el núcleo completo del Proyecto Integrador de Notas Desktop con `cargo test`.
