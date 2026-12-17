# 03 · Estado Global (`State`), Eventos y Canales en Tiempo Real

Al igual que `State<AppState>` en Axum (Sección 6), Tauri gestiona estado compartido en memoria con **`app.manage(...)`** y `tauri::State<'_, Mutex<T>>`. Además, cuando Rust necesita avisar a la UI sin esperar una petición, usa **Eventos** o **Canales (`Channel<T>`)**.

![Estado compartido con Mutex, eventos app.emit y Channel de streaming](../img/03-estado-eventos-canales.jpg)

## 1. Estado global con `app.manage(Mutex<AppEstado>)`

```rust,ignore
use std::sync::Mutex;
use tauri::State;

#[derive(Default)]
struct AppEstado {
    archivo_abierto: Option<String>,
    cambios_pendientes: bool,
}

#[tauri::command]
fn abrir_documento(ruta: String, estado: State<'_, Mutex<AppEstado>>) -> Result<String, String> {
    let mut guard = estado.lock().map_err(|_| "Estado bloqueado".to_string())?;
    guard.archivo_abierto = Some(ruta.clone());
    guard.cambios_pendientes = false;
    Ok(format!("Abierto: {ruta}"))
}

// Registro en Builder:
// tauri::Builder::default().manage(Mutex::new(AppEstado::default()))
```

## 2. ¿Cuándo usar `invoke`, `app.emit` o `tauri::ipc::Channel`?

| Mecanismo | Dirección | Orden / Rendimiento | Uso ideal en escritorio |
|---|---|---|---|
| **`invoke()` (`#[tauri::command]`)** | UI → Rust → UI | Petición / Respuesta | Guardar registro, consultar SQLite, leer configuración |
| **Eventos (`app.emit` / `listen`)** | Rust ↔ UI (difusión) | Bajo volumen | Cambio de tema del SO, menú clicado, archivo modificado externamente |
| **`tauri::ipc::Channel<T>` (v2)** | Rust → UI (streaming) | **Alto volumen y ordenado** | Barras de progreso de descargas, salida de `ffmpeg`/`pg_dump` en vivo |

## 3. Streaming de progreso con `Channel<T>` en Tauri v2

```rust,ignore
use serde::Serialize;
use tauri::ipc::Channel;

#[derive(Clone, Serialize)]
#[serde(tag = "evento", content = "datos")]
enum ProgresoExport {
    Iniciado { total: usize },
    Avance { procesados: usize },
    Completado,
}

#[tauri::command]
async fn exportar_lote(total: usize, canal: Channel<ProgresoExport>) -> Result<(), String> {
    canal.send(ProgresoExport::Iniciado { total }).map_err(|e| e.to_string())?;
    for i in 1..=total {
        canal.send(ProgresoExport::Avance { procesados: i }).map_err(|e| e.to_string())?;
    }
    canal.send(ProgresoExport::Completado).map_err(|e| e.to_string())?;
    Ok(())
}
```

## 4. Simulación testable del patrón `Canal de Progreso` en Rust puro

Si tu motor recibe un callback `impl FnMut(EventoProgreso)` (Sección 3!), puedes enchufarlo tanto a `tauri::ipc::Channel` como a un `Vec` en tests unitarios:

```rust
#[derive(Debug, PartialEq)]
enum EventoProgreso {
    Inicio(usize),
    Paso(usize),
    Fin,
}

fn ejecutar_exportacion<F>(items: &[&str], mut reportar: F)
where
    F: FnMut(EventoProgreso),
{
    reportar(EventoProgreso::Inicio(items.len()));
    for (idx, _item) in items.iter().enumerate() {
        reportar(EventoProgreso::Paso(idx + 1));
    }
    reportar(EventoProgreso::Fin);
}

fn main() {
    let mut recibidos = Vec::new();
    ejecutar_exportacion(&["a.md", "b.md"], |ev| recibidos.push(ev));

    assert_eq!(
        recibidos,
        vec![EventoProgreso::Inicio(2), EventoProgreso::Paso(1), EventoProgreso::Paso(2), EventoProgreso::Fin]
    );
    println!("Streaming de progreso verificado ({} eventos) ✓", recibidos.len());
}
```

> ==**💡 Regla práctica:** en Tauri v2, prefiere **`Channel<T>`** sobre `app.emit` para cualquier flujo continuo (descargas, indexación, logs): es mucho más rápido, mantiene el orden estricto y solo entrega datos al invocador que inició la tarea.==
