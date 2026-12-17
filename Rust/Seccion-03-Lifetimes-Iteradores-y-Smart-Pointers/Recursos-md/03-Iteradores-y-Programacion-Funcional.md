# 03 · Iteradores y Programación Funcional

Los iteradores en Rust son **perezosos (*lazy*)** y de **costo cero (*zero-cost abstractions*)**: encadenar `.filter()`, `.map()` y `.sum()` compila prácticamente al mismo código máquina que un bucle `for` optimizado a mano, sin crear vectores intermedios.

![Iteradores en Rust: pipeline perezoso](../img/03-iteradores-pipeline-lazy.jpg)

## 1. Adaptadores (*lazy*) vs Consumidores (*eager*)

Un adaptador solo describe el paso siguiente; **nada se ejecuta** hasta que llamas a un consumidor (`.collect()`, `.sum()`, `.fold()`, `.count()`, `.for_each()`):

```rust
fn main() {
    let numeros = [1, 2, 3, 4, 5, 6];

    // Nada se calcula hasta `.collect()`
    let pares_x10: Vec<i32> = numeros
        .iter()
        .copied()                 // &i32 -> i32
        .filter(|n| n % 2 == 0)   // Adaptador (lazy)
        .map(|n| n * 10)          // Adaptador (lazy)
        .collect();               // Consumidor (ejecuta todo en 1 pasada)

    let suma_impares: i32 = numeros
        .iter()
        .filter(|&&n| n % 2 != 0)
        .sum();

    println!("Pares x10: {pares_x10:?} | Suma impares: {suma_impares}");
}
```

## 2. Los 3 métodos para iniciar un iterador

| Método | Qué entrega en cada paso | ¿Consume la colección? |
|---|---|---|
| `.iter()` | Referencias inmutables `&T` | No (la colección sigue viva) |
| `.iter_mut()` | Referencias mutables `&mut T` | No (permite mutar en sitio) |
| `.into_iter()` | Valores propios `T` (*move*) | **Sí** (toma propiedad de la colección) |

## 3. Operaciones de día a día: `enumerate`, `zip`, `filter_map` y `fold`

```rust
fn main() {
    let nombres = ["Ana", "Luis", "Sofía"];
    let notas_texto = ["18", "invalida", "20"];

    // `zip` empareja dos iteradores; `filter_map` descarta None y extrae Some
    let aprobados: Vec<(&str, u8)> = nombres
        .iter()
        .copied()
        .zip(notas_texto.iter())
        .filter_map(|(nombre, raw)| {
            let nota: u8 = raw.parse().ok()?;
            (nota >= 14).then_some((nombre, nota))
        })
        .collect();

    // `fold` reduce a un único acumulador (muy expresivo)
    let suma_notas = aprobados.iter().fold(0u32, |acc, &(_, n)| acc + u32::from(n));

    for (idx, (nombre, nota)) in aprobados.iter().enumerate() {
        println!("#{}: {nombre} -> {nota}", idx + 1);
    }
    println!("Suma total aprobados: {suma_notas}");
}
```

## 4. Implementar tu propio `Iterator`

Solo necesitas implementar un tipo `Item` y el método `next(&mut self) -> Option<Self::Item>`; con eso ganas automáticamente los más de 70 métodos del trait `Iterator`:

```rust
struct CuentaRegresiva(u32);

impl Iterator for CuentaRegresiva {
    type Item = u32;

    fn next(&mut self) -> Option<Self::Item> {
        if self.0 == 0 {
            return None;
        }
        let actual = self.0;
        self.0 -= 1;
        Some(actual)
    }
}

fn main() {
    let secuencia: Vec<u32> = CuentaRegresiva(4).collect();
    println!("Cuenta regresiva: {secuencia:?}"); // [4, 3, 2, 1]
}
```

> ==**💡 Regla práctica:** cuando quieras transformar, filtrar o agregar una colección, prefiere una cadena de iteradores frente a índices manuales (`v[i]`). Eliminas errores fuera de rango (*bounds checks*) y el compilador optimiza mejor el bucle.==
