# 02 · Acelerar React y Astro con Rust WASM y Web Workers

No necesitas reescribir toda tu web en Rust para aprovechar WebAssembly. El patrón más exitoso en producción hoy es **mantener tu UI en React o Astro** y delegar únicamente el **5% de CPU pesada** (búsqueda instantánea en 50,000 filas, parsing CSV/Excel/Markdown, procesamiento de imágenes o PDF, cálculos financieros) a un módulo **Rust WASM** corriendo dentro de un **Web Worker**.

![Integración de Rust WASM dentro de React y Astro usando Web Workers](../img/02-acelerar-react-astro.jpg)

## 1. ¿Cuándo SÍ conviene WASM en React / Astro (y cuándo NO)?

| Conviene MUCHO Rust + WASM ✓ | Mejor quédate en TypeScript puro ✗ |
|---|---|
| Filtrar/ordenar/buscar en decenas de miles de registros en el cliente | Manipulación simple del DOM, animaciones CSS, modales |
| Parsear CSV, JSON gigante, Markdown, SQL o sintaxis de código | Formularios pequeños con 5 campos |
| Procesar píxeles (RGBA), audio, compresión ZIP/Zstd, criptografía | Llamadas `fetch()` simples que solo muestran JSON |
| Compartir exactamente el mismo motor de cálculo que tu backend Rust | Scripts tiny donde el peso del `.wasm` no se amortiza |

## 2. Integración limpia en React / Astro (Vite)

```typescript
// src/workers/motor.worker.ts (corre en hilo separado: la UI nunca se congela!)
import init, { filtrar_filas_csv } from "../../pkg/motor_wasm";

let listo = false;

self.onmessage = async (ev: MessageEvent<{ csv: string; query: string }>) => {
  if (!listo) {
    await init(); // Carga e instancia el .wasm una sola vez
    listo = true;
  }
  const resultado = filtrar_filas_csv(ev.data.csv, ev.data.query);
  self.postMessage(resultado);
};
```

> **Tip Astro:** en Astro, carga el componente React/TS que instancia el WASM únicamente en las páginas que lo necesitan usando **`client:visible`** o **`client:idle`** — el resto de tu sitio Astro envía **0 KB de JS y 0 KB de WASM**.

## 3. Motor de filtrado rápido (listo para compilar a `.wasm` en un Web Worker)

```rust
pub fn buscar_en_csv(csv: &str, consulta: &str, limite: usize) -> Vec<String> {
    let q = consulta.trim().to_lowercase();
    if q.is_empty() {
        return Vec::new();
    }
    csv.lines()
        .skip(1) // Salta cabecera
        .filter(|linea| linea.to_lowercase().contains(&q))
        .take(limite)
        .map(str::to_string)
        .collect()
}

fn main() {
    let csv = "id,producto,categoria\n1,Teclado Mecanico,Perifericos\n2,Mouse Gamer,Perifericos\n3,Monitor 4K,Pantallas\n";
    let res = buscar_en_csv(csv, "perifericos", 10);
    assert_eq!(res.len(), 2);
    assert!(res[0].contains("Teclado"));
    println!("Motor de búsqueda CSV listo para WASM -> {} resultados ✓", res.len());
}
```

> ==**💡 Regla práctica:** si una función WASM tarda más de **16 ms** (1 frame a 60 FPS), ejecútala siempre dentro de un **Web Worker**. Así React/Astro sigue animando suave mientras Rust procesa megabytes en paralelo.==
