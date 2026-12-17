# 01 · Structs, bloques `impl` y Métodos

En Rust **no existen clases ni herencia**. En su lugar, separas limpiamente los **datos** (en un `struct`) del **comportamiento** (en uno o más bloques `impl`).

![Structs, impl y los 3 tipos de self](../img/01-structs-impl-self.jpg)

## 1. Definir un `struct` y crear instancias

```rust
#[derive(Debug)] // Permite imprimir con {:?} o {:#?}
struct Usuario {
    nombre: String,
    edad: u8,
    activo: bool,
}

// Tuple struct: útil para tipos ligeros con nombre propio
#[derive(Debug)]
struct ColorRgb(u8, u8, u8);

fn main() {
    let nombre = String::from("Ana");
    // Field init shorthand: si la variable se llama igual al campo, no lo repites
    let u1 = Usuario {
        nombre,
        edad: 28,
        activo: true,
    };

    // Struct update syntax: copia/mueve el resto de campos desde otra instancia
    let u2 = Usuario {
        nombre: String::from("Luis"),
        ..u1 // `edad` y `activo` son Copy, así que `u1` sigue siendo válido
    };

    let naranja = ColorRgb(234, 88, 12);
    println!("{u1:?}");
    println!("{} ({} años, activo={}) | RGB({}, {}, {})", u2.nombre, u2.edad, u2.activo, naranja.0, naranja.1, naranja.2);
}
```

## 2. Bloques `impl`: funciones asociadas vs métodos

Dentro de `impl Tipo` puedes definir:
- **Funciones asociadas** (sin `self`): se llaman con `Tipo::funcion(...)`, muy comunes para constructores (`::nuevo` o `::new`).
- **Métodos** (reciben `&self`, `&mut self` o `self`): se llaman con `instancia.metodo(...)`.

```rust
#[derive(Debug)]
struct Cuenta {
    titular: String,
    saldo: f64,
}

impl Cuenta {
    // Función asociada (constructor idiomático)
    fn nueva(titular: &str, saldo_inicial: f64) -> Self {
        Self {
            titular: String::from(titular),
            saldo: saldo_inicial,
        }
    }

    // 1. Préstamo inmutable: solo lee
    fn resumen(&self) -> String {
        format!("{}: S/ {:.2}", self.titular, self.saldo)
    }

    // 2. Préstamo mutable: modifica el estado en sitio
    fn depositar(&mut self, monto: f64) {
        if monto > 0.0 {
            self.saldo += monto;
        }
    }

    // 3. Toma propiedad (move): consume la cuenta y devuelve el titular
    fn cerrar(self) -> String {
        println!("Cerrando cuenta de {} con saldo {:.2}", self.titular, self.saldo);
        self.titular
    }
}

fn main() {
    let mut cuenta = Cuenta::nueva("Carlos", 100.0);
    cuenta.depositar(50.0);
    println!("{}", cuenta.resumen()); // Cuenta sigue viva

    let ex_titular = cuenta.cerrar(); // `cuenta` se mueve aquí
    // println!("{}", cuenta.resumen()); // ❌ Error: `cuenta` ya fue consumida
    println!("Titular final: {ex_titular}");
}
```

### Comparativa de receptores en `impl`

| Firma en `impl` | Propiedad / Préstamo | ¿Puede mutar campos? | ¿La instancia sigue usable después? | Uso típico |
|---|---|---|---|---|
| `fn nueva(...) -> Self` | Ninguno (función asociada) | N/A | Crea una nueva instancia | Constructores y utilidades del tipo |
| `fn leer(&self)` | Préstamo inmutable | No | **Sí** | Consultas, cálculos, getters |
| `fn editar(&mut self)` | Préstamo mutable | **Sí** | **Sí** (si la variable es `mut`) | Actualizar estado interno |
| `fn consumir(self)` | Toma propiedad (*move*) | Sí (es dueño) | **No** (se mueve/destruye) | Transformar en otro tipo o cerrar recursos |

> ==**💡 Regla práctica:** empieza siempre con **`&self`** para métodos de consulta y **`&mut self`** cuando necesites modificar campos. Reserva **`self`** por valor solo para transformaciones (ej. `into_...`) o operaciones que invalidan lógicamente el objeto (como `cerrar()`).==
