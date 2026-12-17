# 04 · Proyecto Integrador: Gestor de Tareas CLI en Rust Puro

Aquí integramos **las 5 secciones completas** en un mini-sistema real sin dependencias externas: `struct`/`enum`, `Result` + `?`, iteradores perezosos, `BufRead`/`Write`, módulos, y pruebas unitarias automatizadas.

![Arquitectura del proyecto integrador CLI](../img/04-proyecto-integrador-cli.jpg)

## 1. Estructura modular recomendada

```text
gestor_tareas/
├── Cargo.toml
└── src/
    ├── main.rs        # Lee args/env, delega en `lib.rs` y devuelve ExitCode
    ├── lib.rs         # Orquesta módulos y reexporta API pública
    ├── dominio.rs     # `Tarea`, `Prioridad`, `AppError`
    └── almacen.rs     # Serialización TSV (`id\thecho\tprioridad\ttitulo`) con BufRead/Write
```

## 2. Núcleo completo y ejecutable (con persistencia en memoria/archivo y tests)

```rust
use std::fmt;
use std::io::{self, BufRead, Write};

#[derive(Debug, Clone, PartialEq)]
pub enum Prioridad {
    Baja,
    Media,
    Alta,
}

impl Prioridad {
    pub fn parsear(s: &str) -> Result<Self, AppError> {
        match s.trim().to_lowercase().as_str() {
            "baja" => Ok(Self::Baja),
            "media" => Ok(Self::Media),
            "alta" => Ok(Self::Alta),
            otra => Err(AppError::PrioridadInvalida(otra.to_string())),
        }
    }

    pub fn como_texto(&self) -> &'static str {
        match self {
            Self::Baja => "baja",
            Self::Media => "media",
            Self::Alta => "alta",
        }
    }
}

#[derive(Debug, Clone, PartialEq)]
pub struct Tarea {
    pub id: usize,
    pub titulo: String,
    pub prioridad: Prioridad,
    pub hecha: bool,
}

#[derive(Debug)]
pub enum AppError {
    Io(io::Error),
    PrioridadInvalida(String),
    LineaCorrupta(String),
    NoEncontrada(usize),
}

impl fmt::Display for AppError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            Self::Io(e) => write!(f, "Error de I/O: {e}"),
            Self::PrioridadInvalida(p) => write!(f, "Prioridad inválida: '{p}'"),
            Self::LineaCorrupta(l) => write!(f, "Línea de almacenamiento inválida: '{l}'"),
            Self::NoEncontrada(id) => write!(f, "No existe la tarea #{id}"),
        }
    }
}

impl std::error::Error for AppError {}

impl From<io::Error> for AppError {
    fn from(err: io::Error) -> Self {
        Self::Io(err)
    }
}

pub struct Gestor {
    tareas: Vec<Tarea>,
}

impl Gestor {
    pub fn nuevo() -> Self {
        Self { tareas: Vec::new() }
    }

    pub fn agregar(&mut self, titulo: &str, prioridad: Prioridad) -> usize {
        let id = self.tareas.iter().map(|t| t.id).max().unwrap_or(0) + 1;
        self.tareas.push(Tarea {
            id,
            titulo: titulo.trim().to_string(),
            prioridad,
            hecha: false,
        });
        id
    }

    pub fn completar(&mut self, id: usize) -> Result<(), AppError> {
        let tarea = self
            .tareas
            .iter_mut()
            .find(|t| t.id == id)
            .ok_or(AppError::NoEncontrada(id))?;
        tarea.hecha = true;
        Ok(())
    }

    pub fn pendientes(&self) -> Vec<&Tarea> {
        self.tareas.iter().filter(|t| !t.hecha).collect()
    }

    pub fn guardar<W: Write>(&self, mut w: W) -> Result<(), AppError> {
        for t in &self.tareas {
            writeln!(w, "{}\t{}\t{}\t{}", t.id, t.hecha, t.prioridad.como_texto(), t.titulo)?;
        }
        Ok(())
    }

    pub fn cargar<R: BufRead>(r: R) -> Result<Self, AppError> {
        let mut tareas = Vec::new();
        for linea in r.lines() {
            let l = linea?;
            if l.trim().is_empty() {
                continue;
            }
            let partes: Vec<&str> = l.splitn(4, '\t').collect();
            if partes.len() != 4 {
                return Err(AppError::LineaCorrupta(l));
            }
            let id = partes[0].parse().map_err(|_| AppError::LineaCorrupta(l.clone()))?;
            let hecha = partes[1].parse().map_err(|_| AppError::LineaCorrupta(l.clone()))?;
            let prioridad = Prioridad::parsear(partes[2])?;
            tareas.push(Tarea { id, titulo: partes[3].to_string(), prioridad, hecha });
        }
        Ok(Self { tareas })
    }
}

#[cfg(test)]
mod tests {
    use super::*;
    use std::io::Cursor;

    #[test]
    fn ciclo_completo_guardar_y_cargar() {
        let mut g = Gestor::nuevo();
        let id1 = g.agregar("Repasar Lifetimes", Prioridad::Alta);
        let id2 = g.agregar("Practicar mpsc", Prioridad::Media);
        g.completar(id1).unwrap();

        let mut buffer = Vec::new();
        g.guardar(&mut buffer).unwrap();

        let cargado = Gestor::cargar(Cursor::new(buffer)).unwrap();
        let pendientes = cargado.pendientes();
        assert_eq!(pendientes.len(), 1);
        assert_eq!(pendientes[0].id, id2);
        assert_eq!(pendientes[0].prioridad, Prioridad::Media);
    }

    #[test]
    fn error_al_completar_inexistente() {
        let mut g = Gestor::nuevo();
        assert!(matches!(g.completar(99), Err(AppError::NoEncontrada(99))));
    }
}
```

## 3. Lista de verificación para llevar tu CLI a producción

1. `cargo fmt --check` — formato uniforme.
2. `cargo clippy -- -D warnings` — cero advertencias de estilo o rendimiento.
3. `cargo test` — unitarios, integración y *doc-tests* en verde.
4. `cargo build --release` — binario optimizado en `target/release/`.

> ==**💡 Regla práctica final del curso:** cuando construyas tu primer proyecto real en Rust, empieza siempre con la versión **simple y dueña de sus datos** (`String`, `Vec`, `Result`, módulos claros). Solo introduce `'a` complejos, `Cow`, `Arc<Mutex>` o `tokio` cuando el problema realmente lo necesite.==
