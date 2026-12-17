# 02 · Enums con Datos, Pattern Matching y Errores

En Rust, un `enum` no es solo una lista de constantes numéricas: **cada variante puede cargar sus propios datos** (diferentes tipos y formas). Combinado con `match` exhaustivo y `Result<T, E>`, elimina estados inválidos y excepciones ocultas.

![Enums con datos, Result y operador ?](../img/02-enums-result-propagacion.jpg)

## 1. Enums con datos, `match` e `if let`

```rust
#[derive(Debug)]
enum EstadoPago {
    Pendiente,
    Pagado(f64),                                 // Variante tipo tupla
    Fallido { codigo: u16, motivo: String },     // Variante tipo struct
}

fn describir(estado: &EstadoPago) -> String {
    match estado {
        EstadoPago::Pendiente => String::from("Esperando confirmación"),
        EstadoPago::Pagado(monto) => format!("Pagado: S/ {monto:.2}"),
        EstadoPago::Fallido { codigo, motivo } => {
            format!("Error {codigo}: {motivo}")
        }
    }
}

fn main() {
    let p0 = EstadoPago::Pendiente;
    let p1 = EstadoPago::Pagado(149.90);
    let p2 = EstadoPago::Fallido {
        codigo: 402,
        motivo: String::from("Fondos insuficientes"),
    };

    println!("{} | {} | {}", describir(&p0), describir(&p1), describir(&p2));

    // `if let`: atajo limpio cuando solo te interesa UNA variante
    if let EstadoPago::Pagado(monto) = p1 {
        println!("Emitiendo comprobante por S/ {monto:.2}");
    }
}
```

> El compilador exige que `match` sea **exhaustivo**: si mañana agregas una nueva variante al `enum`, `cargo check` te señalará todos los lugares donde olvidaste manejarla.

## 2. Manejo de errores con `Result<T, E>` y el operador `?`

Rust **no tiene `try / catch`**. Las operaciones que pueden fallar devuelven `Result<T, E>` (`Ok(valor)` o `Err(error)`). El operador **`?`** descomprime un `Ok(v)` o retorna inmediatamente el `Err(e)` a la función llamadora.

```rust
fn parsear_edad(texto: &str) -> Result<u8, String> {
    let edad: u8 = texto
        .trim()
        .parse()
        .map_err(|_| format!("'{texto}' no es una edad válida (0..=255)"))?;

    if edad == 0 {
        return Err(String::from("La edad debe ser mayor a 0"));
    }
    Ok(edad)
}

fn puede_votar(entrada: &str) -> Result<bool, String> {
    let edad = parsear_edad(entrada)?; // Si falla, retorna Err(...) aquí mismo
    Ok(edad >= 18)
}

fn main() {
    for caso in ["25", "15", "0", "abc"] {
        match puede_votar(caso) {
            Ok(si) => println!("Entrada '{caso}' -> ¿puede votar? {si}"),
            Err(err) => println!("Entrada '{caso}' -> error: {err}"),
        }
    }
}
```

### Flujo de propagación con `?`

```mermaid
flowchart LR
    A["llamada()?"] --> B{"Result<T, E>"}
    B -->|"Ok(valor)"| C["Extrae valor y sigue ejecutando"]
    B -->|"Err(e)"| D["Sale temprano con return Err(e)"]

    classDef call fill:#1e293b,stroke:#0f172a,color:#fff
    classDef dec fill:#7c3aed,stroke:#4c1d95,color:#fff
    classDef ok fill:#2e7d32,stroke:#1b5e20,color:#fff
    classDef err fill:#c62828,stroke:#8e0000,color:#fff

    class A call
    class B dec
    class C ok
    class D err
```

### ¿Qué herramienta elegir para manejar `Option` / `Result`?

| Herramienta | Comportamiento | Cuándo usarla |
|---|---|---|
| `match` | Maneja todas las ramas explícitamente | Cuando necesitas lógica distinta para cada caso |
| `?` | Extrae `Ok`/`Some` o retorna el error/ausencia | Propagar errores de forma limpia en funciones |
| `if let` / `let ... else` | Extrae un solo patrón sin boilerplate | Descartar o salir temprano cuando solo importa un caso |
| `.unwrap_or(def)` / `.unwrap_or_else(...)` | Devuelve valor por defecto si falla | Configuraciones opcionales con *fallback* seguro |
| `.expect("motivo")` / `.unwrap()` | Provoca `panic!` si es `Err`/`None` | **Solo** en pruebas, prototipos o invariantes garantizados |

> ==**💡 Regla práctica:** evita `.unwrap()` en código real. Usa **`?`** para propagar errores hacia arriba y decide cómo mostrarlos o recuperarlos en un solo punto (por ejemplo en `main` o en la capa de respuesta).==
