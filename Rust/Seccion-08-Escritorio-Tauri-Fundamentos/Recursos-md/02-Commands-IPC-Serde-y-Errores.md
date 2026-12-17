# 02 · Commands IPC, Serde y Errores Serializables

El puente entre la interfaz (WebView) y el núcleo nativo (Rust) se llama **IPC (*Inter-Process Communication*)**. En Tauri v2 expones funciones Rust marcándolas con `#[tauri::command]` y la UI las invoca de forma asíncrona con `invoke(...)`.

![Comunicación IPC entre Frontend WebView y Commands en Rust](../img/02-commands-ipc-serde.jpg)

## 1. Definir un comando en Rust (`src-tauri/src/lib.rs`)

Regla de oro para los errores en Tauri: el tipo `E` de `Result<T, E>` debe implementar **`serde::Serialize`** (por eso el patrón `AppError` que aprendiste en la Sección 4 encaja perfecto):

```rust,ignore
use serde::{Deserialize, Serialize};

#[derive(Deserialize)]
struct DatosCalculo {
    monto: f64,
    cuotas: u8,
}

#[derive(Serialize)]
struct PlanPago {
    cuota_mensual: f64,
    total: f64,
}

#[derive(Debug, Serialize)]
#[serde(tag = "tipo", content = "detalle")]
enum DesktopError {
    Validacion(String),
    Io(String),
}

// `async fn` corre fuera del hilo principal de la UI (no congela la ventana)
#[tauri::command]
async fn calcular_plan(datos: DatosCalculo) -> Result<PlanPago, DesktopError> {
    if datos.monto <= 0.0 || datos.cuotas == 0 {
        return Err(DesktopError::Validacion("Monto y cuotas deben ser > 0".into()));
    }
    let cuota = datos.monto / f64::from(datos.cuotas);
    Ok(PlanPago { cuota_mensual: cuota, total: datos.monto })
}

pub fn run() {
    tauri::Builder::default()
        .invoke_handler(tauri::generate_handler![calcular_plan])
        .run(tauri::generate_context!())
        .expect("Error al iniciar Tauri");
}
```

## 2. Invocar desde el Frontend (TypeScript)

```typescript
import { invoke } from "@tauri-apps/api/core";

interface PlanPago {
  cuota_mensual: number;
  total: number;
}

const plan = await invoke<PlanPago>("calcular_plan", {
  datos: { monto: 1200, cuotas: 6 },
});
console.log("Cuota mensual:", plan.cuota_mensual);
```

> **Detalle clásico de Tauri:** en Rust escribes parámetros en `snake_case` (ej. `saldo_inicial`), pero desde JavaScript/TypeScript Tauri espera **`camelCase`** (`{ saldoInicial: 100 }`) automáticamente, salvo que pongas `#[tauri::command(rename_all = "snake_case")]`.

## 3. Contrato IPC testable en Rust puro (sin levantar Tauri)

Separar la función pura del wrapper `#[tauri::command]` hace tus pruebas instantáneas:

```rust
#[derive(Debug, PartialEq)]
struct SolicitudPlan {
    monto_centavos: i64,
    cuotas: u8,
}

#[derive(Debug, PartialEq)]
struct PlanResultado {
    cuota_base: i64,
    residuo: i64,
}

#[derive(Debug, PartialEq)]
enum DesktopError {
    Validacion(&'static str),
}

fn calcular_plan_puro(req: &SolicitudPlan) -> Result<PlanResultado, DesktopError> {
    if req.monto_centavos <= 0 {
        return Err(DesktopError::Validacion("El monto debe ser mayor a 0"));
    }
    if req.cuotas == 0 {
        return Err(DesktopError::Validacion("Debe haber al menos 1 cuota"));
    }
    let c = i64::from(req.cuotas);
    Ok(PlanResultado {
        cuota_base: req.monto_centavos / c,
        residuo: req.monto_centavos % c,
    })
}

fn main() {
    let ok = calcular_plan_puro(&SolicitudPlan { monto_centavos: 1000, cuotas: 3 }).unwrap();
    assert_eq!(ok, PlanResultado { cuota_base: 333, residuo: 1 });
    assert!(calcular_plan_puro(&SolicitudPlan { monto_centavos: 1000, cuotas: 0 }).is_err());
    println!("Lógica IPC pura verificada -> {ok:?} ✓");
}
```

> ==**💡 Regla práctica:** declara como **`async fn`** cualquier `#[tauri::command]` que lea archivos, consulte SQLite o llame a la red; un comando síncrono pesado bloquea el hilo principal de la UI y hace que la ventana se vea "congelada".==
