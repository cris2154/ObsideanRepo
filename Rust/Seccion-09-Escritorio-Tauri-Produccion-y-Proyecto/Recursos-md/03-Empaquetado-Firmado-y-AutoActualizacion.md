# 03 · Empaquetado Nativo, Firmado y Auto-Actualización

Con un solo comando (`npm run tauri build` / `cargo tauri build`), Tauri compila tu frontend + tu binario Rust en `--release` y genera **instaladores nativos** para Linux, Windows y macOS.

![Pipeline de empaquetado nativo, firma criptográfica y auto-updater](../img/03-empaquetado-firmado-updater.jpg)

## 1. Configuración esencial en `src-tauri/tauri.conf.json`

```json
{
  "productName": "NotasRust",
  "version": "1.2.0",
  "identifier": "com.miapp.notasrust",
  "build": {
    "beforeDevCommand": "npm run dev",
    "devUrl": "http://localhost:5173",
    "beforeBuildCommand": "npm run build",
    "frontendDist": "../dist"
  },
  "app": {
    "windows": [
      { "label": "main", "title": "NotasRust", "width": 1100, "height": 740, "minWidth": 800, "minHeight": 560 }
    ]
  },
  "bundle": {
    "active": true,
    "targets": "all",
    "createUpdaterArtifacts": true
  },
  "plugins": {
    "updater": {
      "pubkey": "CLAVE_PUBLICA_MINISIGN_AQUI",
      "endpoints": ["https://github.com/usuario/repo/releases/latest/download/latest.json"]
    }
  }
}
```

## 2. Formatos generados por plataforma

| Plataforma | Instaladores generados | Nota de distribución |
|---|---|---|
| **Linux** | `.deb`, `.rpm`, `.AppImage` | Sin firma obligatoria; `.AppImage` corre portable en casi cualquier distro |
| **Windows** | `.msi`, `.exe` (NSIS) | Se recomienda certificado de firma de código para evitar aviso de SmartScreen |
| **macOS** | `.dmg`, `.app` | Requiere Apple Developer ID + notarización para distribuir fuera del App Store |

> **Regla importante:** Tauri compila para el SO donde corres el build. Por eso en producción usas **GitHub Actions** con `tauri-apps/tauri-action` en una matriz `[ubuntu-latest, windows-latest, macos-latest]` que construye los 3 instaladores y publica `latest.json` automáticamente.

## 3. Cómo funciona la auto-actualización firmada (`tauri-plugin-updater`)

1. Generas un par de claves (`npx tauri signer generate`): la **clave pública** va en `tauri.conf.json` y la **clave privada** va en los secretos de CI/CD (**nunca** en Git).
2. Al publicar una nueva versión, el bundler firma el instalador y genera `latest.json` con la versión, URL y firma.
3. Al abrir la app, Tauri compara la versión instalada contra `latest.json`, verifica la firma criptográfica y actualiza solo si la firma es auténtica.

### Comparador de versiones semánticas (SemVer) en Rust puro

```rust
#[derive(Debug, PartialEq, Eq, PartialOrd, Ord)]
struct SemVer {
    major: u32,
    minor: u32,
    patch: u32,
}

impl SemVer {
    fn parsear(raw: &str) -> Result<Self, String> {
        let limpia = raw.trim().trim_start_matches('v');
        let partes: Vec<&str> = limpia.split('.').collect();
        if partes.len() != 3 {
            return Err(format!("Versión inválida: '{raw}'"));
        }
        Ok(Self {
            major: partes[0].parse().map_err(|_| format!("Major inválido en '{raw}'"))?,
            minor: partes[1].parse().map_err(|_| format!("Minor inválido en '{raw}'"))?,
            patch: partes[2].parse().map_err(|_| format!("Patch inválido en '{raw}'"))?,
        })
    }
}

fn hay_actualizacion(actual: &str, remota: &str) -> Result<bool, String> {
    Ok(SemVer::parsear(remota)? > SemVer::parsear(actual)?)
}

fn main() {
    assert_eq!(hay_actualizacion("1.2.0", "1.3.0"), Ok(true));
    assert_eq!(hay_actualizacion("1.2.0", "v1.2.0"), Ok(false));
    assert_eq!(hay_actualizacion("2.0.0", "1.9.9"), Ok(false));
    println!("Comparador SemVer para updater verificado ✓");
}
```

> ==**💡 Regla práctica:** el `identifier` (ej. `com.miapp.notasrust`) define la carpeta de datos del usuario y la identidad en macOS/Windows: **no lo cambies** una vez publicada la app, o los usuarios perderían acceso a su base local anterior.==
