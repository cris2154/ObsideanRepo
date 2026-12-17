# 02 · Closures y los Traits `Fn`, `FnMut` y `FnOnce`

Un **closure** (`|param| cuerpo`) es una función anónima que puedes guardar en una variable o pasar como argumento, con una ventaja clave sobre `fn`: **captura variables de su entorno**.

![Closures y los 3 traits Fn, FnMut y FnOnce](../img/02-closures-traits-fn.jpg)

## 1. Tres formas de capturar el entorno

El compilador elige automáticamente la captura menos restrictiva posible (o puedes forzar transferencia con `move`):

```rust
fn main() {
    // 1. Captura inmutable (&T) -> implementa Fn
    let factor = 3;
    let multiplicar = |n: i32| n * factor;
    println!("Fn: {}, factor sigue vivo={factor}", multiplicar(4));

    // 2. Captura mutable (&mut T) -> implementa FnMut
    let mut total = 0;
    let mut acumular = |n: i32| total += n;
    acumular(10);
    acumular(25);
    println!("FnMut: total={total}");

    // 3. Captura por valor (move / T) -> implementa FnOnce (o Fn si no consume)
    let mensaje = String::from("Rust");
    let consumir = move || {
        let propio = mensaje; // Toma propiedad y la consume al ejecutarse
        format!("Consumido: {propio}")
    };
    println!("FnOnce: {}", consumir());
    // consumir(); // ❌ No se puede llamar dos veces: `mensaje` ya se movió
}
```

## 2. Recibir *closures* en funciones (orden superior)

```rust
fn aplicar_dos_veces<F>(valor: i32, f: F) -> i32
where
    F: Fn(i32) -> i32,
{
    f(f(valor))
}

fn ejecutar_hasta<F>(veces: usize, mut accion: F)
where
    F: FnMut(usize),
{
    for i in 1..=veces {
        accion(i);
    }
}

fn main() {
    let resultado = aplicar_dos_veces(5, |x| x + 3);
    println!("Aplicar dos veces (5 + 3 + 3) = {resultado}");

    let mut suma = 0;
    ejecutar_hasta(4, |paso| suma += paso);
    println!("Suma 1..=4 = {suma}");
}
```

### Comparativa rápida de los 3 traits de *closures*

| Trait | Cómo captura | ¿Cuántas veces se puede llamar? | Cuándo elegirlo en una firma |
|---|---|---|---|
| `Fn` | Por referencia `&T` | Muchas veces (incluso en paralelo) | Transformaciones puras, predicados, filtros |
| `FnMut` | Por referencia mutable `&mut T` | Muchas veces (secuencial) | Acumuladores, contadores, callbacks con estado |
| `FnOnce` | Por valor `T` (*move*) | **Al menos una vez** (máx. 1 si consume) | Tareas únicas (ej. `unwrap_or_else`, `thread::spawn`) |

> ==**💡 Regla práctica:** cuando diseñes una función que recibe un *closure*, pide el trait **menos exigente** posible (`FnOnce` si solo lo llamas 1 vez, `FnMut` si lo llamas varias veces en bucle, `Fn` solo si necesitas inmutabilidad o concurrencia). Así aceptas la mayor variedad de *closures*.==
