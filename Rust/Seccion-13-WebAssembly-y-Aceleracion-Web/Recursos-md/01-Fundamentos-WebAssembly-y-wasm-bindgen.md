# 01 · Fundamentos de WebAssembly y `wasm-bindgen`

**Rust es el lenguaje #1 para WebAssembly** porque no necesita empaquetar ningún *Garbage Collector* ni runtime pesado: compila directamente a bytecode binario `.wasm` de unas pocas decenas de KB que corre a velocidad casi nativa dentro del navegador.

![Pipeline Rust a WebAssembly con wasm-pack y tipos TypeScript](../img/01-wasm-bindgen-fundamentos.jpg)

## 1. Preparar el toolchain y el crate `cdylib`

```bash
rustup target add wasm32-unknown-unknown
cargo install wasm-pack
wasm-pack build --target web --release   # Genera pkg/ con .wasm + .js + .d.ts!
```

```toml
# Cargo.toml
[lib]
crate-type = ["cdylib", "rlib"] # cdylib para .wasm; rlib para poder correr `cargo test` nativo!

[dependencies]
wasm-bindgen = "0.2"
```

## 2. Exportar funciones y structs con `#[wasm_bindgen]`

```rust,ignore
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
pub fn calcular_estadisticas(valores: &[f64]) -> Vec<f64> {
    if valores.is_empty() {
        return vec![0.0, 0.0];
    }
    let suma: f64 = valores.iter().sum();
    let promedio = suma / valores.len() as f64;
    let max = valores.iter().copied().fold(f64::NEG_INFINITY, f64::max);
    vec![promedio, max]
}
```

Al compilar con `wasm-pack`, obtienes automáticamente **`pkg/mi_motor.d.ts`** con tipos TypeScript exactos (`calcular_estadisticas(valores: Float64Array): Float64Array`) sin escribir definiciones a mano!

## 3. Regla de arquitectura: núcleo puro + capa `#[wasm_bindgen]` delgada

Si mantienes tu algoritmo en funciones Rust puras (como hicimos en Tauri y Axum), lo pruebas en microsegundos con `cargo test` nativo sin abrir ningún navegador:

```rust
pub fn resumen_serie(valores: &[f64]) -> Option<(f64, f64, f64)> {
    if valores.is_empty() {
        return None;
    }
    let mut min = valores[0];
    let mut max = valores[0];
    let mut suma = 0.0;
    for &v in valores {
        if v < min { min = v; }
        if v > max { max = v; }
        suma += v;
    }
    Some((min, max, suma / valores.len() as f64))
}

fn main() {
    let datos = [12.0, 18.0, 30.0, 20.0];
    assert_eq!(resumen_serie(&datos), Some((12.0, 30.0, 20.0)));
    assert_eq!(resumen_serie(&[]), None);
    println!("Núcleo compilable a nativo y WASM verificado ✓");
}
```

> ==**💡 Regla práctica:** declara siempre `crate-type = ["cdylib", "rlib"]` en tus crates WASM: `cdylib` produce el binario `.wasm` para JS/TS y `rlib` te permite ejecutar tests y benchmarks nativos con `cargo test`.==
