# 02 · Tareas en Segundo Plano, Cancelación y Sidecars

Una app de escritorio se siente "nativa" cuando su interfaz nunca se traba (60 FPS constantes), permite **cancelar** operaciones largas (como indexar miles de archivos o exportar video) y puede integrar binarios externos (**Sidecars** como `ffmpeg`, `pg_dump` o un script Python).

![Tareas en segundo plano, cancelación con AtomicBool y Sidecars](../img/02-background-sidecars-hardware.jpg)

## 1. Hilo UI vs Runtime Background en Tauri

- **Hilo principal (UI):** solo eventos de ventana y renderizado del WebView.
- **`async fn` + `tokio::task::spawn_blocking`:** aquí ejecutas compresión, búsqueda masiva en disco, generación de PDF o consultas pesadas de SQLite.
- **`Arc<AtomicBool>`:** bandera ligera sin `Mutex` para que el usuario pulse "Cancelar" desde la UI y el worker se detenga limpiamente en el siguiente paso.

## 2. Worker cancelable con `Arc<AtomicBool>` (Rust puro verificable)

```rust
use std::sync::{
    atomic::{AtomicBool, Ordering},
    Arc,
};
use std::thread;

fn indexar_documentos(total: usize, cancelar: Arc<AtomicBool>) -> Result<usize, usize> {
    let mut procesados = 0;
    for _ in 0..total {
        if cancelar.load(Ordering::Relaxed) {
            return Err(procesados); // Salida ordenada sin corrupción
        }
        procesados += 1;
    }
    Ok(procesados)
}

fn main() {
    let cancelar = Arc::new(AtomicBool::new(false));
    let flag_worker = Arc::clone(&cancelar);

    let handle = thread::spawn(move || indexar_documentos(5_000, flag_worker));
    let res = handle.join().unwrap();
    assert_eq!(res, Ok(5_000));

    // Escenario cancelado antes de iniciar
    cancelar.store(true, Ordering::Relaxed);
    assert_eq!(indexar_documentos(5_000, cancelar), Err(0));
    println!("Worker cancelable con AtomicBool verificado ✓");
}
```

## 3. Ejecutar binarios externos con *Sidecars* (`tauri-plugin-shell`)

Si tu app necesita ejecutar una herramienta probada (por ejemplo `pg_dump` para respaldos o `ffmpeg` para audio/video), Tauri permite empaquetar ese binario por arquitectura (`binaries/mi-tool-x86_64-unknown-linux-gnu`) y lanzarlo de forma segura leyendo su salida línea a línea:

```rust,ignore
use tauri_plugin_shell::ShellExt;

#[tauri::command]
async fn ejecutar_respaldo(app: tauri::AppHandle, destino: String) -> Result<String, String> {
    // Nunca pases strings de shell crudos (`sh -c ...`): pasa argumentos separados para evitar inyección
    let output = app
        .shell()
        .sidecar("mi-backup-cli")
        .map_err(|e| e.to_string())?
        .args(["--output", &destino])
        .output()
        .await
        .map_err(|e| e.to_string())?;

    if !output.status.success() {
        return Err(String::from_utf8_lossy(&output.stderr).to_string());
    }
    Ok(String::from_utf8_lossy(&output.stdout).to_string())
}
```

### Integración con el sistema operativo (plugins oficiales v2)

| Capacidad nativa | Plugin oficial Tauri v2 |
|---|---|
| Abrir / guardar archivos y carpetas | `tauri-plugin-dialog` |
| Notificaciones nativas del SO | `tauri-plugin-notification` |
| Portapapeles (copiar / pegar) | `tauri-plugin-clipboard-manager` |
| Autoinicio al encender el equipo | `tauri-plugin-autostart` |
| Ejecutar binarios *sidecar* | `tauri-plugin-shell` |

> ==**💡 Regla práctica:** cuando lances comandos externos o *sidecars*, pasa siempre los argumentos como un array (`args(["--out", &ruta])`), nunca concatenando strings en `sh -c`: así eliminas de raíz la inyección de comandos.==
