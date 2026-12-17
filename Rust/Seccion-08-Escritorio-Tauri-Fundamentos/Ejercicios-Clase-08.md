# 🧪 Ejercicios Prácticos · Sección 8: Escritorio I (Tauri v2, IPC y Estado)

Practica los patrones de arquitectura de escritorio en Rust de la **Sección 8** (comandos IPC desacoplados, conversión de parámetros, estado global con `Mutex`, streaming por canales, *capabilities* por ventana y máquina de estados GUI). Todas las soluciones compilan en **Rust puro** listas para integrarse en `src-tauri/`.

> ⬅️ **Volver al índice:** [[Clase-08-Escritorio-Tauri-Fundamentos.md|Clase 8 · Escritorio I (Tauri v2)]] · 🎨 **Mapa visual:** [[Clase-08-Mapa-de-Estudio.excalidraw]]

![Ruta de ejercicios de la Sección 8](img/ejercicios-clase-08.jpg)

---

## Reto 1 · Máquina de estados de ventana GUI (patrón `iced` / Redux) (Básico)

**Conceptos:** `struct EstadoUi`, `enum EventoUi`, transiciones puras y deterministas.

**Enunciado:**
1. Crea `struct EditorUi { texto: String, guardado: bool, zoom: u16 }` (zoom inicial `100`, rango `50..=200`).
2. Crea `enum EventoUi { Escribir(String), Guardar, Acercar, Alejar }`.
3. Implementa `aplicar(&mut self, ev: EventoUi)`:
   - `Escribir(s)` reemplaza `texto` y marca `guardado = false`.
   - `Guardar` marca `guardado = true`.
   - `Acercar` / `Alejar` ajustan `zoom` en pasos de `10` sin salirse de `50..=200`.

<details>
<summary>💡 Ver pista</summary>

Usa `.saturating_add(10).min(200)` y `.saturating_sub(10).max(50)` para limitar el zoom de forma segura sin `if` anidados.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
struct EditorUi {
    texto: String,
    guardado: bool,
    zoom: u16,
}

enum EventoUi {
    Escribir(String),
    Guardar,
    Acercar,
    Alejar,
}

impl EditorUi {
    fn nuevo() -> Self {
        Self { texto: String::new(), guardado: true, zoom: 100 }
    }

    fn aplicar(&mut self, ev: EventoUi) {
        match ev {
            EventoUi::Escribir(s) => {
                self.texto = s;
                self.guardado = false;
            }
            EventoUi::Guardar => self.guardado = true,
            EventoUi::Acercar => self.zoom = self.zoom.saturating_add(10).min(200),
            EventoUi::Alejar => self.zoom = self.zoom.saturating_sub(10).max(50),
        }
    }
}

fn main() {
    let mut ui = EditorUi::nuevo();
    ui.aplicar(EventoUi::Escribir(String::from("Hola Tauri")));
    assert!(!ui.guardado);
    ui.aplicar(EventoUi::Guardar);
    assert!(ui.guardado);
    for _ in 0..20 {
        ui.aplicar(EventoUi::Acercar);
    }
    assert_eq!(ui.zoom, 200);
    ui.aplicar(EventoUi::Alejar);
    assert_eq!(ui.zoom, 190);
    println!("Estado GUI verificado -> '{}', zoom={}% ✓", ui.texto, ui.zoom);
}
```

</details>

---

## Reto 2 · Despachador de comandos IPC con errores tipados (Básico)

**Conceptos:** Registro de comandos tipo `invoke(cmd, arg)`, `Result<String, IpcError>`.

**Enunciado:**
1. Crea `enum IpcError { ComandoDesconocido(String), ArgumentoInvalido(String) }`.
2. Implementa `fn invoke(comando: &str, arg: &str) -> Result<String, IpcError>` soportando:
   - `"contar_palabras"` → devuelve el conteo como `String`.
   - `"duplicar"` → parsea `arg` a `i64` y devuelve `n * 2` (o `ArgumentoInvalido`).
   - cualquier otro → `ComandoDesconocido`.

<details>
<summary>💡 Ver pista</summary>

Este es exactamente el puente conceptual de `tauri::generate_handler![...]`: convertir llamadas por nombre en funciones tipadas de Rust.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
#[derive(Debug, PartialEq)]
enum IpcError {
    ComandoDesconocido(String),
    ArgumentoInvalido(String),
}

fn invoke(comando: &str, arg: &str) -> Result<String, IpcError> {
    match comando {
        "contar_palabras" => Ok(arg.split_whitespace().count().to_string()),
        "duplicar" => {
            let n: i64 = arg
                .trim()
                .parse()
                .map_err(|_| IpcError::ArgumentoInvalido(arg.to_string()))?;
            Ok((n * 2).to_string())
        }
        otro => Err(IpcError::ComandoDesconocido(otro.to_string())),
    }
}

fn main() {
    assert_eq!(invoke("contar_palabras", "Rust y Tauri v2"), Ok(String::from("4")));
    assert_eq!(invoke("duplicar", "21"), Ok(String::from("42")));
    assert!(matches!(invoke("duplicar", "xyz"), Err(IpcError::ArgumentoInvalido(_))));
    assert!(matches!(invoke("otro", ""), Err(IpcError::ComandoDesconocido(_))));
    println!("Despachador IPC verificado ✓");
}
```

</details>

---

## Reto 3 · Gestor de estado compartido con historial Undo/Redo (`Mutex`) (Intermedio)

**Conceptos:** `Mutex<EstadoApp>` (como `tauri::State`), pilas `Vec<String>` para deshacer y rehacer.

**Enunciado:**
1. Crea `struct HistorialEstado { actual: String, undo: Vec<String>, redo: Vec<String> }`.
2. Implementa `editar(&mut self, nuevo: &str)` (guarda el anterior en `undo` y limpia `redo`), `deshacer(&mut self) -> bool` y `rehacer(&mut self) -> bool`.
3. Envuélvelo en `Mutex<HistorialEstado>` y prueba editar 2 veces, deshacer 1 y rehacer 1.

<details>
<summary>💡 Ver pista</summary>

Usa `std::mem::replace(&mut self.actual, anterior)` para mover el `String` actual a la otra pila con **cero clones** en el Heap.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
use std::mem;
use std::sync::Mutex;

#[derive(Default)]
struct HistorialEstado {
    actual: String,
    undo: Vec<String>,
    redo: Vec<String>,
}

impl HistorialEstado {
    fn editar(&mut self, nuevo: &str) {
        let previo = mem::replace(&mut self.actual, nuevo.to_string());
        self.undo.push(previo);
        self.redo.clear();
    }

    fn deshacer(&mut self) -> bool {
        if let Some(previo) = self.undo.pop() {
            let actual = mem::replace(&mut self.actual, previo);
            self.redo.push(actual);
            true
        } else {
            false
        }
    }

    fn rehacer(&mut self) -> bool {
        if let Some(siguiente) = self.redo.pop() {
            let actual = mem::replace(&mut self.actual, siguiente);
            self.undo.push(actual);
            true
        } else {
            false
        }
    }
}

fn main() {
    let estado = Mutex::new(HistorialEstado::default());
    {
        let mut g = estado.lock().unwrap();
        g.editar("Borrador 1");
        g.editar("Borrador 2");
        assert!(g.deshacer());
        assert_eq!(g.actual, "Borrador 1");
        assert!(g.rehacer());
        assert_eq!(g.actual, "Borrador 2");
    }
    println!("Undo/Redo en State<Mutex<...>> verificado ✓");
}
```

</details>

---

## Reto 4 · Motor de streaming de progreso con porcentaje calculado (Intermedio)

**Conceptos:** Patrón `tauri::ipc::Channel`, callback `FnMut(u8)` sin acoplarse a Tauri.

**Enunciado:**
1. Implementa `fn procesar_archivos<F>(archivos: &[&str], mut on_progreso: F)` donde `F: FnMut(u8)` emita el porcentaje entero (`0..=100`) tras procesar cada archivo (si la lista está vacía, emite `100` una sola vez).
2. Recolecta los porcentajes emitidos para 4 archivos y verifica `[25, 50, 75, 100]`.

<details>
<summary>💡 Ver pista</summary>

Calcula `(((idx + 1) * 100) / total) as u8` usando aritmética entera limpia para llegar exactamente a `100` en el último elemento.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
fn procesar_archivos<F>(archivos: &[&str], mut on_progreso: F)
where
    F: FnMut(u8),
{
    if archivos.is_empty() {
        on_progreso(100);
        return;
    }
    let total = archivos.len();
    for (idx, _archivo) in archivos.iter().enumerate() {
        let pct = (((idx + 1) * 100) / total) as u8;
        on_progreso(pct);
    }
}

fn main() {
    let mut eventos = Vec::new();
    procesar_archivos(&["a.rs", "b.rs", "c.rs", "d.rs"], |pct| eventos.push(pct));
    assert_eq!(eventos, vec![25, 50, 75, 100]);

    let mut vacio = Vec::new();
    procesar_archivos(&[], |pct| vacio.push(pct));
    assert_eq!(vacio, vec![100]);
    println!("Canal de progreso verificado -> {eventos:?} ✓");
}
```

</details>

---

## Reto 5 · Evaluador de *Capabilities* multi-ventana + Tests (Integrador)

**Conceptos:** Principio de mínimo privilegio (Tauri v2), permisos por ventana + *scopes* de ruta + `#[cfg(test)]`.

**Enunciado:**
1. Crea `pub struct ReglaCap { pub ventanas: &'static [&'static str], pub permiso: &'static str, pub prefijo_ruta: Option<&'static str> }`.
2. Implementa `pub fn esta_permitido(reglas: &[ReglaCap], ventana: &str, permiso: &str, ruta: Option<&str>) -> bool`:
   - Si `ruta` contiene `".."`, rechaza inmediatamente (`false`).
   - Busca una regla que incluya `ventana` y coincida con `permiso`, y si la regla exige `prefijo_ruta`, valida que la ruta comience por ese prefijo.
3. Escribe 3 tests en `#[cfg(test)] mod tests`.

<details>
<summary>💡 Ver pista</summary>

Usa `match (regla.prefijo_ruta, ruta)` para cubrir de forma exhaustiva los permisos sin ruta (como `dialog:allow-open`) y los permisos con ruta (como `fs:allow-read`).

</details>

<details>
<summary>✅ Ver solución en Rust (ejecutable con `cargo test`)</summary>

```rust
pub struct ReglaCap {
    pub ventanas: &'static [&'static str],
    pub permiso: &'static str,
    pub prefijo_ruta: Option<&'static str>,
}

pub fn esta_permitido(
    reglas: &[ReglaCap],
    ventana: &str,
    permiso: &str,
    ruta: Option<&str>,
) -> bool {
    if let Some(r) = ruta {
        if r.contains("..") {
            return false;
        }
    }

    reglas.iter().any(|regla| {
        if !regla.ventanas.contains(&ventana) || regla.permiso != permiso {
            return false;
        }
        match (regla.prefijo_ruta, ruta) {
            (None, _) => true,
            (Some(prefijo), Some(r)) => r.starts_with(prefijo),
            (Some(_), None) => false,
        }
    })
}

#[cfg(test)]
mod tests {
    use super::*;

    const REGLAS: &[ReglaCap] = &[
        ReglaCap { ventanas: &["main"], permiso: "dialog:allow-open", prefijo_ruta: None },
        ReglaCap {
            ventanas: &["main"],
            permiso: "fs:allow-read",
            prefijo_ruta: Some("/appdata/"),
        },
    ];

    #[test]
    fn permite_ventana_y_scope_valido() {
        assert!(esta_permitido(REGLAS, "main", "dialog:allow-open", None));
        assert!(esta_permitido(REGLAS, "main", "fs:allow-read", Some("/appdata/notas.md")));
    }

    #[test]
    fn bloquea_otra_ventana_y_path_traversal() {
        assert!(!esta_permitido(REGLAS, "visor", "dialog:allow-open", None));
        assert!(!esta_permitido(REGLAS, "main", "fs:allow-read", Some("/appdata/../etc/passwd")));
    }

    #[test]
    fn bloquea_ruta_fuera_de_scope() {
        assert!(!esta_permitido(REGLAS, "main", "fs:allow-read", Some("/tmp/secreto.txt")));
    }
}
```

</details>

---

## Checklist de avance (Sección 8)

- [ ] Reto 1: Máquina de estados GUI pura
- [ ] Reto 2: Despachador IPC con errores tipados
- [ ] Reto 3: Historial Undo/Redo en `Mutex` sin clones extra
- [ ] Reto 4: Streaming de progreso desacoplado (`FnMut`)
- [ ] Reto 5: Evaluador de *Capabilities* v2 con `cargo test`
