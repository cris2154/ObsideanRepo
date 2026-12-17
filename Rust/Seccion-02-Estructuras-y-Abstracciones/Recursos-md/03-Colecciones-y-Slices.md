# 03 · Colecciones en Heap y Slices

A diferencia de las tuplas y arrays de tamaño fijo (`[T; N]`), las colecciones estándar de Rust viven en el **Heap** y crecen o se encogen en tiempo de ejecución. Sus *slices* (`&[T]` y `&str`) permiten leer partes de ellas **sin copiar un solo byte**.

![Colecciones en Heap y Slices](../img/03-colecciones-y-slices.jpg)

## 1. `Vec<T>` (lista dinámica) y *slices* `&[T]`

```rust
// Recibe `&[i32]` (slice): acepta tanto `&Vec<i32>` como `&[i32; N]` o sub-rangos
fn promedio(numeros: &[i32]) -> Option<f64> {
    if numeros.is_empty() {
        return None;
    }
    let suma: i32 = numeros.iter().sum();
    Some(suma as f64 / numeros.len() as f64)
}

fn main() {
    let mut notas: Vec<i32> = vec![14, 18, 16];
    notas.push(20);

    // Acceso seguro: `.get()` devuelve `Option<&i32>` en lugar de hacer panic!
    if let Some(primera) = notas.get(0) {
        println!("Primera nota: {primera}");
    }

    // Iterar mutando en sitio
    for n in &mut notas {
        *n = (*n + 1).min(20);
    }

    // Pasar el vector completo o una ventana (slice) sin copiar memoria
    println!("Promedio total: {:?}", promedio(&notas));
    println!("Últimas 2: {:?}", promedio(&notas[2..]));
}
```

## 2. `String` vs `&str` (texto UTF-8 seguro)

En Rust todo texto válido es **UTF-8**. Por eso no puedes indexar un `String` con `texto[0]` (un carácter como `'ñ'` o `'🦀'` ocupa varios bytes); en su lugar iteras con `.chars()`.

| Característica | `String` | `&str` (*string slice*) |
|---|---|---|
| Propiedad | **Dueño** de los bytes en Heap | **Préstamo** (referencia a texto en Heap o binario) |
| Mutabilidad | Puede crecer (`push_str`, `push`) | Solo lectura (vista inmutable) |
| En el Stack guarda | `(puntero, longitud, capacidad)` | `(puntero, longitud)` |
| Cuándo usarlo | Almacenar datos en `struct` o construir texto | **Parámetros de funciones** que solo leen texto |

```rust
fn primera_palabra(texto: &str) -> &str {
    texto.split_whitespace().next().unwrap_or("")
}

fn main() {
    let mut frase = String::from("Hola Rust");
    frase.push_str(" 🦀");

    let palabra = primera_palabra(&frase); // Vista prestada dentro de `frase`
    println!("Primera: '{palabra}' | Caracteres totales: {}", frase.chars().count());
}
```

## 3. `HashMap<K, V>` y el patrón `.entry()`

`HashMap<K, V>` asocia claves únicas con valores en acceso rápido `O(1)` promedio. Su método `.entry()` evita buscar la clave dos veces al insertar o actualizar contadores.

```rust
use std::collections::HashMap;

fn main() {
    let texto = "rust seguro rust rapido rust claro";
    let mut conteo: HashMap<&str, usize> = HashMap::new();

    for palabra in texto.split_whitespace() {
        // Si la clave no existe, inserta 0; devuelve `&mut usize`
        let contador = conteo.entry(palabra).or_insert(0);
        *contador += 1;
    }

    println!("Veces 'rust': {:?}", conteo.get("rust"));
    println!("Mapa completo: {conteo:?}");
}
```

> ==**💡 Regla práctica:** en firmas de funciones que solo leen datos, prefiere siempre **`&[T]`** en lugar de `&Vec<T>`, y **`&str`** en lugar de `&String`. Así tus funciones aceptan vectores, arrays, literales y sub-rangos sin forzar asignaciones extra.==
