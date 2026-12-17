# 04 · Estado, Validación Compartida y Testing Web en Rust

Uno de los mayores beneficios de compartir Rust entre navegador y servidor es la **validación isomórfica**: escribes las reglas de tu formulario **una única vez**, el usuario obtiene feedback instantáneo en el navegador (0 ms) y tu backend Axum aplica **exactamente la misma función** para garantizar seguridad real.

![Validación isomórfica cliente+servidor y estrategia de testing web](../img/04-formularios-validacion-tests.jpg)

## 1. Validador de formulario isomórfico (corre igual en WASM y en Axum)

```rust
use std::collections::HashMap;

#[derive(Debug)]
pub struct RegistroForm {
    pub email: String,
    pub password: String,
    pub confirmar_password: String,
}

pub fn validar_registro(form: &RegistroForm) -> Result<(), HashMap<&'static str, &'static str>> {
    let mut errores = HashMap::new();
    let email = form.email.trim();

    if !email.contains('@') || !email.contains('.') {
        errores.insert("email", "Ingresa un correo válido");
    }
    if form.password.len() < 8 {
        errores.insert("password", "Mínimo 8 caracteres");
    }
    if form.password != form.confirmar_password {
        errores.insert("confirmar_password", "Las contraseñas no coinciden");
    }

    if errores.is_empty() { Ok(()) } else { Err(errores) }
}

fn main() {
    let malo = RegistroForm {
        email: "ana".into(),
        password: "123".into(),
        confirmar_password: "456".into(),
    };
    let errs = validar_registro(&malo).unwrap_err();
    assert_eq!(errs.len(), 3);

    let bueno = RegistroForm {
        email: "ana@rust.dev".into(),
        password: "secreto_seguro".into(),
        confirmar_password: "secreto_seguro".into(),
    };
    assert!(validar_registro(&bueno).is_ok());
    println!("Validación isomórfica cliente+servidor verificada ✓");
}
```

## 2. Estrategia de testing web en 3 capas

| Capa | Herramienta | Qué prueba | Velocidad |
|---|---|---|---|
| **1. Lógica pura y validadores** | `cargo test` (nativo) | Señales, reducers, validadores, formateadores | Milisegundos |
| **2. DOM real en navegador WASM** | `wasm-pack test --headless --firefox` (`wasm-bindgen-test`) | Montaje real de componentes y eventos DOM | Segundos |
| **3. Flujos completos E2E** | Playwright contra servidor Axum/Leptos | Login, formularios, SSR + Hydration reales | Decenas de seg. |

```rust,ignore
// Ejemplo de test ejecutado dentro de un navegador headless con `wasm-bindgen-test`
use wasm_bindgen_test::*;
wasm_bindgen_test_configure!(run_in_browser);

#[wasm_bindgen_test]
fn suma_en_navegador() {
    assert_eq!(2 + 2, 4);
}
```

> ==**💡 Regla práctica:** pon el 80% de tus pruebas en **Capa 1 (`cargo test` nativo)** separando las reglas de estado y validación de los componentes visuales; reserva `wasm-bindgen-test` y Playwright para los flujos críticos de usuario.==
