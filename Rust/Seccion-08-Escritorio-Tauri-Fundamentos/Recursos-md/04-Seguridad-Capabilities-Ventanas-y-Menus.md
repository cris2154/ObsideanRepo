# 04 · Seguridad (`Capabilities`), Ventanas, Menús y System Tray

A diferencia de frameworks donde el frontend tiene acceso irrestricto a todo el sistema operativo, **Tauri v2 aplica mínimo privilegio por defecto**: ninguna ventana puede tocar el disco, el portapapeles o los diálogos del SO a menos que lo autorices explícitamente en `capabilities/`.

![Seguridad con Capabilities, multi-ventana y System Tray en Tauri v2](../img/04-seguridad-capabilities-ventanas.jpg)

## 1. Permisos declarativos en `src-tauri/capabilities/default.json`

Cada archivo en `capabilities/` enlaza **qué ventanas** pueden usar **qué permisos** (incluso restringiendo rutas de disco con *scopes*):

```json
{
  "$schema": "../gen/schemas/desktop-schema.json",
  "identifier": "main-capability",
  "description": "Permisos mínimos para la ventana principal",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "dialog:allow-open",
    "dialog:allow-save",
    {
      "identifier": "fs:allow-read-text-file",
      "allow": [{ "path": "$APPDATA/**" }]
    }
  ]
}
```

> Si mañana agregas una ventana `"visor-externo"` que muestra contenido no confiable, **no hereda** los permisos de `"main"` porque `"windows"` lista explícitamente solo `["main"]`.

## 2. Multi-ventana y Bandeja del Sistema (*System Tray*)

```rust,ignore
use tauri::{
    menu::{Menu, MenuItem},
    tray::TrayIconBuilder,
    Manager,
};

pub fn configurar_tray(app: &tauri::App) -> tauri::Result<()> {
    let mostrar = MenuItem::with_id(app, "mostrar", "Abrir ventana", true, None::<&str>)?;
    let salir = MenuItem::with_id(app, "salir", "Salir", true, None::<&str>)?;
    let menu = Menu::with_items(app, &[&mostrar, &salir])?;

    TrayIconBuilder::new()
        .menu(&menu)
        .on_menu_event(|app, event| match event.id.as_ref() {
            "mostrar" => {
                if let Some(win) = app.get_webview_window("main") {
                    let _ = win.show();
                    let _ = win.set_focus();
                }
            }
            "salir" => app.exit(0),
            _ => {}
        })
        .build(app)?;
    Ok(())
}
```

## 3. Evaluador de *Capabilities* por ventana y *scope* (modelo mental en Rust puro)

Así valida Tauri v2 si una ventana puede acceder a una ruta del disco:

```rust
struct Capability<'a> {
    ventana: &'a str,
    prefijo_permitido: &'a str,
}

fn autorizar_lectura(caps: &[Capability<'_>], ventana: &str, ruta: &str) -> bool {
    // Bloquea path traversal (`..`) antes de comparar prefijos
    if ruta.contains("..") {
        return false;
    }
    caps.iter()
        .any(|c| c.ventana == ventana && ruta.starts_with(c.prefijo_permitido))
}

fn main() {
    let caps = [Capability { ventana: "main", prefijo_permitido: "/home/user/.app_data/" }];

    assert!(autorizar_lectura(&caps, "main", "/home/user/.app_data/notas.db"));
    assert!(!autorizar_lectura(&caps, "main", "/home/user/.app_data/../.ssh/id_rsa"));
    assert!(!autorizar_lectura(&caps, "preview", "/home/user/.app_data/notas.db"));
    println!("Modelo de Capabilities y protección path-traversal verificado ✓");
}
```

> ==**💡 Regla práctica:** nunca concedas `fs:allow-read` sobre `/` o `$HOME/**` completo. Usa **diálogos nativos (`dialog:allow-open`)** para que el usuario elija un archivo puntual, o limita el *scope* estrictamente a `$APPDATA/**`.==
