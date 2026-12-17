# 03 · Memoria Lineal, Buffers Tipados y Optimización de Tamaño

El error #1 al usar WebAssembly es **cruzar la frontera JS ↔ WASM dentro de un bucle 100,000 veces** convirtiendo objetos JS a `String`. La clave de rendimiento extremo en WASM es **trabajar por lotes sobre buffers contiguos (`&[u8]`, `&mut [u8]`, `&[f64]`)** y comprimir el binario final.

![Frontera JS-WASM, memoria lineal y optimización de peso del binario](../img/03-memoria-optimizacion-wasm.jpg)

## 1. Dos reglas de rendimiento en WebAssembly

1. **Pocas llamadas gordas, nunca miles de llamadas pequeñas:** pasa un `Uint8Array` o `Float64Array` completo a Rust, procesa todo dentro de la memoria lineal de WASM y devuelve el resultado en 1 solo cruce.
2. **Muta buffers en sitio (`&mut [u8]`):** en procesamiento de imágenes (Canvas RGBA de 4 bytes por píxel), pasar `&mut [u8]` evita duplicar megabytes.

```rust
// Filtro escala de grises in-place sobre un buffer RGBA (como ImageData.data de HTML Canvas)
pub fn a_escala_grises_rgba(pixeles: &mut [u8]) {
    for px in pixeles.chunks_exact_mut(4) {
        // Luminancia perceptual entera (cero floats, ultra rápido en WASM)
        let gris = ((u32::from(px[0]) * 77 + u32::from(px[1]) * 150 + u32::from(px[2]) * 29) >> 8) as u8;
        px[0] = gris;
        px[1] = gris;
        px[2] = gris;
        // px[3] (alpha) se conserva intacto
    }
}

fn main() {
    let mut img = [255_u8, 0, 0, 255, 0, 255, 0, 128]; // 2 píxeles RGBA
    a_escala_grises_rgba(&mut img);
    assert_eq!(img[0], img[1]);
    assert_eq!(img[1], img[2]);
    assert_eq!(img[3], 255); // Alpha preservado
    assert_eq!(img[7], 128);
    println!("Filtro RGBA in-place verificado -> {img:?} ✓");
}
```

## 2. Reducir el tamaño del `.wasm` de ~400 KB a ~30–60 KB

Agrega este perfil en `Cargo.toml` y pasa `wasm-opt` (Binaryen) al final:

```toml
[profile.release]
opt-level = "z"      # Optimiza agresivamente por tamaño (o "s")
lto = true           # Link-Time Optimization: elimina código muerto entre crates
codegen-units = 1    # Mejor compresión y optimización global
panic = "abort"      # Quita la maquinaria de unwinding (ahorra decenas de KB)
strip = true         # Elimina símbolos de depuración
```

```bash
wasm-opt -Oz -o pkg/motor_opt.wasm pkg/motor_bg.wasm
```

> ==**💡 Regla práctica:** evita arrastrar `regex` o formatos gigantes innecesarios dentro de un crate WASM de navegador, y comprime siempre el `.wasm` con **Brotli (`Content-Encoding: br`)** en tu CDN (reduce el tamaño en red ~60–70% adicional).==
