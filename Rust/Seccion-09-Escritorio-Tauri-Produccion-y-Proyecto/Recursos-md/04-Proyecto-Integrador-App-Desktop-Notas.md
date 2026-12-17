# 04 · Proyecto Integrador: App Desktop de Notas Offline-First

Cerramos toda la ruta de 9 secciones integrando el **núcleo completo de una app de escritorio estilo Obsidian/Notas** en Rust puro: dominio limpio, búsqueda en vivo por texto y etiqueta, persistencia serializable testable en memoria/disco, estado listo para `State<Mutex<Vault>>` en Tauri v2 y pruebas automatizadas.

![Arquitectura del proyecto integrador Desktop Offline-First](../img/04-proyecto-desktop-notas.jpg)

## 1. Arquitectura lista para `src-tauri/src/`

```text
notas_desktop/
├── src/                      # UI (lista lateral, editor Markdown, barra de búsqueda)
└── src-tauri/
    ├── capabilities/default.json
    └── src/
        ├── lib.rs            # `tauri::Builder` + `#[tauri::command]` delgados
        └── vault.rs          # Núcleo 100% Rust puro (código abajo, testeable con cargo test)
```

## 2. Núcleo completo `vault.rs` (100% compilable y probado con `cargo test`)

```rust
use std::io::{self, BufRead, Write};

#[derive(Debug, Clone, PartialEq)]
pub struct Nota {
    pub id: u64,
    pub titulo: String,
    pub etiquetas: Vec<String>,
    pub cuerpo: String,
}

#[derive(Debug, PartialEq)]
pub enum VaultError {
    TituloVacio,
    NoEncontrada(u64),
    FormatoCorrupto(String),
    Io(String),
}

impl From<io::Error> for VaultError {
    fn from(err: io::Error) -> Self {
        Self::Io(err.to_string())
    }
}

#[derive(Default)]
pub struct Vault {
    siguiente_id: u64,
    notas: Vec<Nota>,
}

impl Vault {
    pub fn crear(&mut self, titulo: &str, etiquetas: Vec<String>, cuerpo: &str) -> Result<Nota, VaultError> {
        let titulo_limpio = titulo.trim();
        if titulo_limpio.is_empty() {
            return Err(VaultError::TituloVacio);
        }
        self.siguiente_id += 1;
        let tags: Vec<String> = etiquetas
            .into_iter()
            .map(|t| t.trim().to_lowercase())
            .filter(|t| !t.is_empty())
            .collect();

        let nota = Nota {
            id: self.siguiente_id,
            titulo: titulo_limpio.to_string(),
            etiquetas: tags,
            cuerpo: cuerpo.replace('\n', "\\n"),
        };
        self.notas.push(nota.clone());
        Ok(nota)
    }

    pub fn actualizar_cuerpo(&mut self, id: u64, nuevo_cuerpo: &str) -> Result<&Nota, VaultError> {
        let nota = self
            .notas
            .iter_mut()
            .find(|n| n.id == id)
            .ok_or(VaultError::NoEncontrada(id))?;
        nota.cuerpo = nuevo_cuerpo.replace('\n', "\\n");
        Ok(nota)
    }

    pub fn buscar(&self, consulta: &str, etiqueta: Option<&str>) -> Vec<&Nota> {
        let q = consulta.trim().to_lowercase();
        let tag_filtro = etiqueta.map(|t| t.trim().to_lowercase());

        self.notas
            .iter()
            .filter(|n| {
                let coincide_texto = q.is_empty()
                    || n.titulo.to_lowercase().contains(&q)
                    || n.cuerpo.to_lowercase().contains(&q);
                let coincide_tag = match &tag_filtro {
                    Some(t) if !t.is_empty() => n.etiquetas.iter().any(|nt| nt == t),
                    _ => true,
                };
                coincide_texto && coincide_tag
            })
            .collect()
    }

    pub fn guardar<W: Write>(&self, mut w: W) -> Result<(), VaultError> {
        for n in &self.notas {
            let tags = n.etiquetas.join(",");
            writeln!(w, "{}\t{}\t{}\t{}", n.id, n.titulo, tags, n.cuerpo)?;
        }
        Ok(())
    }

    pub fn cargar<R: BufRead>(r: R) -> Result<Self, VaultError> {
        let mut notas = Vec::new();
        let mut max_id = 0_u64;

        for linea in r.lines() {
            let l = linea?;
            if l.trim().is_empty() {
                continue;
            }
            let partes: Vec<&str> = l.splitn(4, '\t').collect();
            if partes.len() != 4 {
                return Err(VaultError::FormatoCorrupto(l));
            }
            let id: u64 = partes[0].parse().map_err(|_| VaultError::FormatoCorrupto(l.clone()))?;
            max_id = max_id.max(id);
            let etiquetas: Vec<String> = partes[2]
                .split(',')
                .map(|s| s.trim().to_string())
                .filter(|s| !s.is_empty())
                .collect();
            notas.push(Nota {
                id,
                titulo: partes[1].to_string(),
                etiquetas,
                cuerpo: partes[3].to_string(),
            });
        }

        Ok(Self { siguiente_id: max_id, notas })
    }
}

#[cfg(test)]
mod tests {
    use super::*;
    use std::io::Cursor;

    #[test]
    fn ciclo_offline_first_completo() {
        let mut v = Vault::default();
        let n1 = v
            .crear("Arquitectura Tauri", vec!["Rust".into(), "Desktop".into()], "IPC + SQLite")
            .unwrap();
        v.crear("Notas Axum", vec!["Rust".into(), "Backend".into()], "Router + State")
            .unwrap();
        v.actualizar_cuerpo(n1.id, "IPC + SQLite WAL").unwrap();

        // Guardar y recargar desde almacenamiento
        let mut disco = Vec::new();
        v.guardar(&mut disco).unwrap();
        let recargado = Vault::cargar(Cursor::new(disco)).unwrap();

        let solo_desktop = recargado.buscar("sqlite", Some("desktop"));
        assert_eq!(solo_desktop.len(), 1);
        assert_eq!(solo_desktop[0].titulo, "Arquitectura Tauri");
    }

    #[test]
    fn valida_errores_del_vault() {
        let mut v = Vault::default();
        assert_eq!(v.crear("   ", vec![], "hola"), Err(VaultError::TituloVacio));
        assert_eq!(v.actualizar_cuerpo(404, "x"), Err(VaultError::NoEncontrada(404)));
    }
}
```

## 3. Cómo conectarlo en 10 líneas a Tauri v2 (`src-tauri/src/lib.rs`)

```rust,ignore
#[tauri::command]
fn buscar_notas(
    consulta: String,
    etiqueta: Option<String>,
    state: tauri::State<'_, std::sync::Mutex<Vault>>,
) -> Result<Vec<Nota>, String> {
    let guard = state.lock().map_err(|_| "Vault bloqueado".to_string())?;
    Ok(guard.buscar(&consulta, etiqueta.as_deref()).into_iter().cloned().collect())
}
```

> ==**💡 Logro desbloqueado (Secciones 1–9):** con la misma base de Rust aprendida en las Secciones 1–5, ahora dominas tanto **microservicios en producción (Axum + SQLx + Docker)** como **aplicaciones de escritorio multiplataforma (Tauri v2 + SQLite + Updater)** compartiendo modelos, validaciones y tests en un solo lenguaje.==
