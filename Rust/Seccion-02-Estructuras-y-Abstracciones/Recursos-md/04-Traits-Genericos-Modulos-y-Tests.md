# 04 · Traits, Genéricos, Módulos y Práctica

Los **traits** definen comportamientos compartidos (como interfaces modernas), los **genéricos** reutilizan lógica para múltiples tipos sin penalización en tiempo de ejecución, y los **módulos + tests** mantienen tu proyecto escalable y verificable desde el primer día.

![Traits, Genéricos, Módulos y Tests](../img/04-traits-genericos-modulos.jpg)

## 1. Traits y Genéricos (Polimorfismo estático)

```rust
trait Resumible {
    fn resumen(&self) -> String;

    // Método con implementación por defecto
    fn vista_previa(&self) -> String {
        format!("[Resumen] {}", self.resumen())
    }
}

#[derive(Debug, Clone, PartialEq)]
struct Articulo {
    titulo: String,
    autor: String,
}

struct Video {
    titulo: String,
    minutos: u32,
}

impl Resumible for Articulo {
    fn resumen(&self) -> String {
        format!("{} — por {}", self.titulo, self.autor)
    }
}

impl Resumible for Video {
    fn resumen(&self) -> String {
        format!("{} ({} min)", self.titulo, self.minutos)
    }
}

// Función genérica con trait bound: Rust genera código especializado en compilación
fn imprimir<T: Resumible>(item: &T) {
    println!("{}", item.vista_previa());
}

fn main() {
    let art = Articulo {
        titulo: String::from("Ownership en Rust"),
        autor: String::from("Ana"),
    };
    let vid = Video {
        titulo: String::from("Slices en 5 minutos"),
        minutos: 5,
    };

    imprimir(&art);
    imprimir(&vid);
}
```

## 2. Módulos y visibilidad (`mod`, `pub`, `use`)

En Rust **todo es privado por defecto** dentro de su módulo. Solo expones hacia afuera lo que marcas explícitamente con `pub`.

```text
mi_proyecto/
├── Cargo.toml
└── src/
    ├── main.rs        # Declara `mod modelos;` y usa `use modelos::Tarea;`
    └── modelos.rs     # Contiene `pub struct Tarea` y sus `impl`
```

```rust
mod inventario {
    pub struct Producto {
        pub nombre: String,
        stock: u32, // Campo privado: obliga a usar métodos controlados
    }

    impl Producto {
        pub fn nuevo(nombre: &str, stock: u32) -> Self {
            Self {
                nombre: String::from(nombre),
                stock,
            }
        }

        pub fn stock(&self) -> u32 {
            self.stock
        }
    }
}

use inventario::Producto;

fn main() {
    let p = Producto::nuevo("Teclado", 12);
    println!("{} -> stock: {}", p.nombre, p.stock());
}
```

## 3. Tests unitarios integrados (`cargo test`)

No necesitas instalar librerías externas para escribir pruebas: Rust trae un *test runner* integrado. El atributo `#[cfg(test)]` garantiza que el módulo de tests solo se compile al ejecutar `cargo test`.

```rust
pub fn aplicar_descuento(precio: f64, porcentaje: u8) -> Result<f64, String> {
    if porcentaje > 100 {
        return Err(String::from("El porcentaje no puede superar 100"));
    }
    Ok(precio * (1.0 - f64::from(porcentaje) / 100.0))
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn calcula_descuento_valido() {
        let total = aplicar_descuento(200.0, 25).unwrap();
        assert_eq!(total, 150.0);
    }

    #[test]
    fn rechaza_porcentaje_invalido() {
        assert!(aplicar_descuento(200.0, 120).is_err());
    }
}
```

## 4. Mini-Práctica de la Clase 2 (en tu proyecto Cargo)

Crea un proyecto `cargo new practica_clase2` y resuelve estos 3 retos (validándolos con `cargo test` y `cargo clippy`):

1. **Cuenta bancaria con `struct`, `impl` y `Result`:**
   - Crea `struct Cuenta { titular: String, saldo: f64 }`.
   - Implementa `Cuenta::nueva`, `depositar(&mut self, monto: f64) -> Result<(), String>` y `retirar(&mut self, monto: f64) -> Result<f64, String>` (devuelve `Err` si el monto es `<= 0.0` o supera el saldo).
2. **Contador de frecuencias con `HashMap` y `&str`:**
   - Crea `fn frecuencias(texto: &str) -> HashMap<String, usize>` que normalice a minúsculas (`.to_lowercase()`) y use `.entry(...).or_insert(0)`.
   - Prueba la función pasando tanto un `&str` literal como un `&String`.
3. **Trait + Genéricos + Tests unitarios:**
   - Define `trait Etiquetable { fn etiqueta(&self) -> String; }` e impleméntalo en 2 `struct` distintos (por ejemplo `Libro` y `Curso`).
   - Escribe una función genérica `fn listar_etiquetas<T: Etiquetable>(items: &[T]) -> Vec<String>`.
   - Agrega un módulo `#[cfg(test)] mod tests` con al menos 3 pruebas (`assert_eq!`, `assert!`) y ejecútalas con `cargo test`.

> ==**💡 Regla práctica:** cuando un tipo necesite impresión de depuración, copia o igualdad en tests, deriva los *traits* estándar con `#[derive(Debug, Clone, PartialEq)]` antes de escribir implementaciones manuales.==
