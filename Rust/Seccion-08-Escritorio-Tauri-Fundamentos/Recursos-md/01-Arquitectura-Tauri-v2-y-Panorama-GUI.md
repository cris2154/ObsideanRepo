# 01 · Arquitectura de Tauri v2 y Panorama GUI en Rust

**Tauri v2** usa el **WebView nativo que ya viene instalado en el sistema operativo** (WebKitGTK en Linux, WebView2 en Windows, WKWebView en macOS) para la interfaz, y ejecuta toda la lógica nativa, archivos, base de datos y concurrencia en **Rust**.

![Arquitectura de Tauri v2 y comparativa con egui e iced](../img/01-arquitectura-tauri-gui.jpg)

## 1. Estructura de un proyecto Tauri v2

```bash
# Crear un proyecto Tauri v2 (React, Vue, Svelte, Astro o HTML/TS puro)
npm create tauri-app@latest mi_app_desktop
cd mi_app_desktop
npm run tauri dev
```

```text
mi_app_desktop/
├── src/                      # Frontend (HTML/TS/React/Vue/Svelte) -> corre en el WebView
├── package.json
└── src-tauri/                # Núcleo nativo en Rust (un crate Cargo normal)
    ├── Cargo.toml            # Dependencias Rust (tauri, serde, sqlx/rusqlite...)
    ├── tauri.conf.json       # Nombre, ventana, íconos, bundle (.deb/.msi/.dmg)
    ├── capabilities/
    │   └── default.json      # Permisos explícitos por ventana (seguridad v2)
    └── src/
        ├── main.rs           # Punto de entrada mínimo
        └── lib.rs            # Registra plugins, estado (`manage`) y comandos (`invoke_handler`)
```

## 2. Panorama GUI en Rust: ¿Tauri v2, `egui` o `iced`?

| Opción | Cómo dibuja la UI | Tamaño binario | Cuándo conviene elegirla |
|---|---|---|---|
| **Tauri v2** | WebView nativo del SO (HTML/CSS/TS) + backend Rust | **~5–12 MB** | Apps de negocio, ERP/CRM desktop, notas, dashboards modernos, equipos que ya saben CSS/TS |
| **`egui`** | GPU nativa (*immediate mode*, 100% Rust) | ~4–8 MB | Herramientas técnicas, visores 3D/datos, depuradores, apps industriales ligeras |
| **`iced`** | GPU nativa (*Elm architecture*, 100% Rust) | ~6–15 MB | Apps nativas Linux/desktop (ej. COSMIC Desktop) si quieres **cero** JavaScript/HTML |
| *Electron* (referencia) | Empaqueta Chromium + Node.js completo | ~120–200 MB | Solo si necesitas un navegador Chrome exacto idéntico en todos los SO |

### Mini-ejemplo mental de arquitectura Elm (`iced` / estado unidireccional en Rust puro)

Si algún día pruebas **`iced`**, el patrón es puro `struct Estado` + `enum Mensaje` + `fn actualizar` (idéntico a lo visto en Sección 2):

```rust
#[derive(Debug, Default)]
struct ContadorApp {
    valor: i32,
}

enum Mensaje {
    Incrementar,
    Decrementar,
    Reiniciar,
}

impl ContadorApp {
    fn actualizar(&mut self, msg: Mensaje) {
        match msg {
            Mensaje::Incrementar => self.valor += 1,
            Mensaje::Decrementar => self.valor -= 1,
            Mensaje::Reiniciar => self.valor = 0,
        }
    }
}

fn main() {
    let mut app = ContadorApp::default();
    app.actualizar(Mensaje::Incrementar);
    app.actualizar(Mensaje::Incrementar);
    app.actualizar(Mensaje::Decrementar);
    assert_eq!(app.valor, 1);
    app.actualizar(Mensaje::Reiniciar);
    assert_eq!(app.valor, 0);
    println!("Patrón Estado + Mensaje verificado ✓");
}
```

> ==**💡 Regla práctica:** en Tauri v2, mantén tu lógica de negocio en módulos Rust puros dentro de `src-tauri/src/` sin acoplarlos a tipos de Tauri. Así puedes probar toda tu app con `cargo test` sin abrir ninguna ventana gráfica.==
