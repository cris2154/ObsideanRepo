# 🧪 Ejercicios Prácticos · Sección 4: Concurrencia y Asincronía

Pon a prueba lo aprendido en la **Sección 4** (`std::thread`, `thread::scope`, canales `mpsc`, `Arc<Mutex<T>>`, `RwLock<T>`, errores personalizados con `Display`/`Error`/`From` y pruebas). Crea `cargo new ejercicios_clase4` e intenta resolver cada reto antes de desplegar la solución.

> ⬅️ **Volver al índice:** [[Clase-04-Concurrencia-y-Asincronia.md|Clase 4 · Concurrencia y Asincronía]] · 🎨 **Mapa visual:** [[Clase-04-Mapa-de-Estudio.excalidraw]]

![Ruta de ejercicios de la Sección 4](img/ejercicios-clase-04.jpg)

---

## Reto 1 · Suma paralela por bloques con `thread::spawn` y `JoinHandle` (Básico)

**Conceptos:** `std::thread::spawn`, `move`, `JoinHandle::join`, división de trabajo.

**Enunciado:**
1. Crea un `Vec<u64>` con los números `1..=1000`.
2. Divide los datos en **4 lotes** de 250 elementos, mueve cada lote a un hilo distinto y calcula la suma parcial en cada hilo.
3. Recoge los 4 resultados con `.join()` y verifica que la suma total sea `500_500`.

<details>
<summary>💡 Ver pista</summary>

Usa `.chunks(250)` y `.to_vec()` para crear cada lote propio que puedas mover (`move`) a cada hilo, o usa `thread::scope` para prestar los *slices* sin copiar.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
use std::thread;

fn main() {
    let datos: Vec<u64> = (1..=1000).collect();
    let mut handles = Vec::new();

    for lote in datos.chunks(250) {
        let propio = lote.to_vec();
        handles.push(thread::spawn(move || propio.into_iter().sum::<u64>()));
    }

    let total: u64 = handles
        .into_iter()
        .map(|h| h.join().expect("Error en hilo"))
        .sum();

    assert_eq!(total, 500_500);
    println!("Suma paralela verificada: {total}");
}
```

</details>

---

## Reto 2 · Recolector de logs con canal `mpsc` (Básico)

**Conceptos:** `mpsc::channel()`, `tx.clone()`, `drop(tx)`, iterar sobre `rx`.

**Enunciado:**
1. Lanza **3 hilos** productores que envíen cada uno 2 mensajes estructurados `(usize, String)` con su ID de hilo y un texto de evento.
2. En el hilo principal, suelta el `tx` original y recoge todos los mensajes iterando `for (id, msg) in rx`.
3. Verifica al final que llegaron exactamente 6 mensajes.

<details>
<summary>💡 Ver pista</summary>

Si olvidas `drop(tx)` antes de `for msg in rx`, el programa se quedará esperando para siempre porque el hilo principal aún retiene una copia abierta del emisor.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
use std::sync::mpsc;
use std::thread;

fn main() {
    let (tx, rx) = mpsc::channel::<(usize, String)>();

    for id in 1..=3 {
        let tx_hilo = tx.clone();
        thread::spawn(move || {
            for paso in 1..=2 {
                tx_hilo
                    .send((id, format!("evento #{paso} OK")))
                    .expect("Receptor cerrado");
            }
        });
    }

    drop(tx);

    let mut total = 0;
    for (id, msg) in rx {
        println!("[Hilo {id}] {msg}");
        total += 1;
    }

    assert_eq!(total, 6);
    println!("Total de eventos recibidos: {total}");
}
```

</details>

---

## Reto 3 · Mapa de métricas compartido con `Arc<Mutex<HashMap>>` (Intermedio)

**Conceptos:** `Arc<Mutex<T>>`, `Arc::clone`, sección crítica corta, `HashMap::entry`.

**Enunciado:**
1. Crea un `Arc<Mutex<HashMap<String, usize>>>` compartido entre 4 hilos.
2. Cada hilo recibe una lista pequeña de códigos HTTP (ej. `["200", "200", "404", "500"]`) y suma sus conteos en el mapa compartido.
3. Espera a todos los hilos e imprime el mapa consolidado verificando el total de respuestas `"200"`.

<details>
<summary>💡 Ver pista</summary>

Bloquea el `Mutex` dentro de un bloque interno o por cada código, actualiza con `*mapa.entry(...).or_insert(0) += 1` y libera el lock enseguida.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
use std::collections::HashMap;
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let metricas = Arc::new(Mutex::new(HashMap::<String, usize>::new()));
    let lotes = [
        vec!["200", "200", "404"],
        vec!["200", "500", "200"],
        vec!["404", "200", "200"],
        vec!["200", "200", "500"],
    ];

    let mut handles = Vec::new();
    for lote in lotes {
        let m = Arc::clone(&metricas);
        handles.push(thread::spawn(move || {
            for codigo in lote {
                let mut guard = m.lock().expect("Mutex envenenado");
                *guard.entry(codigo.to_string()).or_insert(0) += 1;
            }
        }));
    }

    for h in handles {
        h.join().unwrap();
    }

    let final_map = metricas.lock().unwrap();
    assert_eq!(final_map.get("200"), Some(&8));
    println!("Métricas consolidadas: {:?}", *final_map);
}
```

</details>

---

## Reto 4 · Error de dominio `ConfigError` con `Display`, `Error` y `From` (Intermedio)

**Conceptos:** `enum` de error propio, `impl Display`, `impl std::error::Error`, `impl From<ParseIntError>`, operador `?`.

**Enunciado:**
1. Crea `enum ConfigError { ClaveFaltante(&'static str), ValorInvalido(ParseIntError), FueraDeRango(u32) }`.
2. Implementa `Display`, `Error` y `From<ParseIntError>` para `ConfigError`.
3. Crea `fn cargar_workers(mapa: &HashMap<&str, &str>) -> Result<u32, ConfigError>` que busque `"WORKERS"`, lo parsee con `?` y valide que esté en `1..=64`.

<details>
<summary>💡 Ver pista</summary>

Usa `mapa.get("WORKERS").ok_or(ConfigError::ClaveFaltante("WORKERS"))?` y luego `raw.parse::<u32>()?` para aprovechar tu `From<ParseIntError>`.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
use std::collections::HashMap;
use std::fmt;
use std::num::ParseIntError;

#[derive(Debug, PartialEq)]
enum ConfigError {
    ClaveFaltante(&'static str),
    ValorInvalido(ParseIntError),
    FueraDeRango(u32),
}

impl fmt::Display for ConfigError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            ConfigError::ClaveFaltante(k) => write!(f, "Falta la clave obligatoria '{k}'"),
            ConfigError::ValorInvalido(e) => write!(f, "Valor numérico inválido: {e}"),
            ConfigError::FueraDeRango(v) => write!(f, "Workers ({v}) fuera de rango 1..=64"),
        }
    }
}

impl std::error::Error for ConfigError {}

impl From<ParseIntError> for ConfigError {
    fn from(err: ParseIntError) -> Self {
        ConfigError::ValorInvalido(err)
    }
}

fn cargar_workers(mapa: &HashMap<&str, &str>) -> Result<u32, ConfigError> {
    let raw = mapa
        .get("WORKERS")
        .ok_or(ConfigError::ClaveFaltante("WORKERS"))?;
    let n: u32 = raw.trim().parse()?;
    if !(1..=64).contains(&n) {
        return Err(ConfigError::FueraDeRango(n));
    }
    Ok(n)
}

fn main() {
    let ok = HashMap::from([("WORKERS", "8")]);
    let rango = HashMap::from([("WORKERS", "120")]);
    let vacio = HashMap::new();

    println!("OK    -> {:?}", cargar_workers(&ok));
    println!("Rango -> {}", cargar_workers(&rango).unwrap_err());
    println!("Vacío -> {}", cargar_workers(&vacio).unwrap_err());
}
```

</details>

---

## Reto 5 · Mini Worker Pool concurrente con pruebas unitarias (Integrador)

**Conceptos:** `Arc<Mutex<mpsc::Receiver>>`, múltiples workers compitiendo por tareas, canal de resultados, `#[cfg(test)]`.

**Enunciado:**
1. Implementa `pub fn procesar_en_paralelo(tareas: Vec<i32>, num_workers: usize) -> Vec<i32>` que:
   - Envíe todas las tareas a un canal de entrada compartido entre `num_workers` hilos mediante `Arc<Mutex<Receiver<i32>>>`.
   - Cada worker transforme cada número `n` a `n * n` y lo envíe a un canal de resultados.
   - Devuelva los resultados ordenados ascendentemente (`resultados.sort()`).
2. Agrega 2 pruebas unitarias en `#[cfg(test)] mod tests`.

<details>
<summary>💡 Ver pista</summary>

Cada worker hace `loop { let item = rx_tareas.lock().unwrap().recv(); match item { Ok(n) => ..., Err(_) => break } }`, soltando el lock inmediatamente al recibir el dato antes de procesarlo!

</details>

<details>
<summary>✅ Ver solución en Rust (ejecutable con `cargo test`)</summary>

```rust
use std::sync::{mpsc, Arc, Mutex};
use std::thread;

pub fn procesar_en_paralelo(tareas: Vec<i32>, num_workers: usize) -> Vec<i32> {
    let workers = num_workers.max(1);
    let (tx_in, rx_in) = mpsc::channel::<i32>();
    let (tx_out, rx_out) = mpsc::channel::<i32>();
    let rx_compartido = Arc::new(Mutex::new(rx_in));

    for t in tareas {
        tx_in.send(t).expect("Canal de entrada cerrado");
    }
    drop(tx_in); // Sin más tareas: los workers terminarán al vaciar la cola

    let mut handles = Vec::with_capacity(workers);
    for _ in 0..workers {
        let rx = Arc::clone(&rx_compartido);
        let tx = tx_out.clone();
        handles.push(thread::spawn(move || loop {
            let siguiente = {
                let guard = rx.lock().expect("Mutex envenenado");
                guard.recv()
            };
            match siguiente {
                Ok(n) => {
                    tx.send(n * n).expect("Canal de salida cerrado");
                }
                Err(_) => break,
            }
        }));
    }
    drop(tx_out);

    let mut resultados: Vec<i32> = rx_out.into_iter().collect();
    for h in handles {
        h.join().expect("Worker falló");
    }
    resultados.sort();
    resultados
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn calcula_cuadrados_con_varios_workers() {
        let res = procesar_en_paralelo(vec![1, 2, 3, 4, 5], 3);
        assert_eq!(res, vec![1, 4, 9, 16, 25]);
    }

    #[test]
    fn soporta_lista_vacia() {
        assert_eq!(procesar_en_paralelo(vec![], 4), Vec::<i32>::new());
    }
}
```

</details>

---

## Checklist de avance (Sección 4)

- [ ] Reto 1: Suma paralela con `thread::spawn` y `JoinHandle`
- [ ] Reto 2: Recolector de eventos con `mpsc` y `drop(tx)`
- [ ] Reto 3: Métricas compartidas con `Arc<Mutex<HashMap>>`
- [ ] Reto 4: Error propio con `Display`, `Error` y `From`
- [ ] Reto 5: Mini Worker Pool con `cargo test`
