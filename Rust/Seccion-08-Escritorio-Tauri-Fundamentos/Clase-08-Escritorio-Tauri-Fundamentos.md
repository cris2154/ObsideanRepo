# 🦀 Clase 8: Aplicaciones de Escritorio I — Tauri v2, IPC y Estado en Rust (Sección 8)

Construye **aplicaciones de escritorio rápidas, seguras y ultraligeras** (~5–10 MB en lugar de ~150 MB de Electron) combinando todo tu Rust de las **Secciones 1–5** como núcleo nativo con **Tauri v2**, más una comparativa honesta con frameworks GUI 100% Rust (`egui` e `iced`).

> 🎨 **Tablero visual en Excalidraw (importa los 4 documentos en vivo):** [[Clase-08-Mapa-de-Estudio.excalidraw]]
> 🧪 **Ejercicios prácticos (5 retos con pista y solución):** [[Ejercicios-Clase-08.md]]
> ⬅️ **Clase anterior:** [[../Seccion-07-Microservicios-Produccion-SQLx-y-Docker/Clase-07-Microservicios-Produccion-SQLx-y-Docker.md|Sección 7 · Microservicios II]] · ➡️ **Siguiente clase:** [[../Seccion-09-Escritorio-Tauri-Produccion-y-Proyecto/Clase-09-Escritorio-Tauri-Produccion-y-Proyecto.md|Sección 9 · Escritorio II (SQLite, Empaquetado y Proyecto)]]

## Ruta de la clase

![Mapa visual de la Clase 8](img/clase-08-mapa.jpg)

```mermaid
flowchart LR
    D1["01 · Arquitectura Tauri v2"] --> D2["02 · Commands IPC y Serde"]
    D2 --> D3["03 · State, Eventos y Canales"]
    D3 --> D4["04 · Capabilities y Ventanas"]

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

1. [[Recursos-md/01-Arquitectura-Tauri-v2-y-Panorama-GUI.md|01 · Arquitectura de Tauri v2 y Panorama GUI (egui / iced)]] — Core Rust + WebView nativo del SO, estructura `src-tauri/` y cuándo elegir Tauri vs `egui` o `iced`.
2. [[Recursos-md/02-Commands-IPC-Serde-y-Errores.md|02 · Commands IPC, Serde y Errores Serializables]] — `#[tauri::command]`, llamadas `invoke()` desde frontend, comandos `async` y `Result<T, AppError>` serializado.
3. [[Recursos-md/03-Estado-App-Eventos-y-Canales-Realtime.md|03 · Estado Global (`State`), Eventos y Canales Realtime]] — `app.manage(Mutex<...>)`, `app.emit(...)` (Rust → UI) y `Channel<T>` para streaming de progreso sin congelar la interfaz.
4. [[Recursos-md/04-Seguridad-Capabilities-Ventanas-y-Menus.md|04 · Seguridad (`Capabilities`), Ventanas, Menús y System Tray]] — principio de mínimo privilegio en Tauri v2 (`capabilities/*.json`), multi-ventana y bandeja del sistema.

## Objetivos al terminar esta sesión

- [ ] Explicar cómo se comunican el WebView (UI) y el Core en Rust mediante IPC sin empaquetar Chromium.
- [ ] Crear comandos `#[tauri::command]` (síncronos y `async`) devolviendo `Result<T, AppError>` serializable.
- [ ] Gestionar estado compartido con `State<Mutex<...>>` y enviar progreso en vivo desde Rust hacia la UI.
- [ ] Configurar permisos mínimos en `capabilities/*.json`, ventanas y menús de bandeja (*System Tray*).
