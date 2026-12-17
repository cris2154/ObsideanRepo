# 🧪 Ejercicios Prácticos · Sección 9: Escritorio II (Producción y Proyecto)

Cierra tu ruta de escritorio practicando los patrones de **producción offline-first** de la **Sección 9** (escritura atómica en disco, rutas portables por SO, workers cancelables con `AtomicBool`, versionado SemVer para *updater* y buscador de notas con tests). Todas las soluciones compilan en **Rust puro**.

> ⬅️ **Volver al índice:** [[Clase-09-Escritorio-Tauri-Produccion-y-Proyecto.md|Clase 9 · Escritorio II]] · 🎨 **Mapa visual:** [[Clase-09-Mapa-de-Estudio.excalidraw]]

![Ruta de ejercicios de la Sección 9](img/ejercicios-clase-09.jpg)

---

## Reto 1 · Resolvedor portable de rutas `app_data` por SO (Básico)

**Conceptos:** `PathBuf`, `Path::join`, nombres de carpeta limpios sin concatenar `"/"`.

**Enunciado:**
1. Crea `enum Plataforma { Linux, Windows, MacOs }`.
2. Implementa `fn ruta_db(so: Plataforma, home: &Path, app_id: &str) -> PathBuf` que devuelva:
   - `Linux` → `home/.local/share/{app_id}/datos.db`
   - `Windows` → `home/AppData/Roaming/{app_id}/datos.db`
   - `MacOs` → `home/Library/Application Support/{app_id}/datos.db`

<details>
<summary>💡 Ver pista</summary>

Encadena `.join(...)` sobre `home.to_path_buf()` para que el separador siempre sea el nativo del sistema operativo.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
use std::path::{Path, PathBuf};

enum Plataforma {
    Linux,
    Windows,
    MacOs,
}

fn ruta_db(so: Plataforma, home: &Path, app_id: &str) -> PathBuf {
    let base = match so {
        Plataforma::Linux => home.join(".local").join("share"),
        Plataforma::Windows => home.join("AppData").join("Roaming"),
        Plataforma::MacOs => home.join("Library").join("Application Support"),
    };
    base.join(app_id).join("datos.db")
}

fn main() {
    let home = Path::new("/home/ana");
    let lin = ruta_db(Plataforma::Linux, home, "com.demo.notas");
    let win = ruta_db(Plataforma::Windows, home, "com.demo.notas");
    let mac = ruta_db(Plataforma::MacOs, home, "com.demo.notas");

    assert!(lin.ends_with("com.demo.notas/datos.db"));
    assert!(win.to_string_lossy().contains("Roaming"));
    assert!(mac.to_string_lossy().contains("Application Support"));
    println!("Rutas portables verificadas -> {} ✓", lin.display());
}
```

</details>

---

## Reto 2 · Guardado atómico con copia de respaldo `.bak` (Básico)

**Conceptos:** `std::fs`, patrón `.tmp` + `rename`, preservación del archivo previo como `.bak`.

**Enunciado:**
Implementa `fn guardar_con_respaldo(destino: &Path, contenido: &str) -> io::Result<()>`:
1. Si `destino` ya existe, cópialo primero a `destino.with_extension("bak")`.
2. Escribe `contenido` en `destino.with_extension("tmp")` y renómbralo atómicamente a `destino`.
3. Pruébalo en `std::env::temp_dir()` escribiendo 2 versiones y verificando que `.bak` contiene la v1 y el archivo principal la v2 (limpiando el directorio temporal al terminar).

<details>
<summary>💡 Ver pista</summary>

Comprueba `if destino.exists()` antes de llamar a `fs::copy(destino, destino.with_extension("bak"))?`.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
use std::fs;
use std::io;
use std::path::Path;

fn guardar_con_respaldo(destino: &Path, contenido: &str) -> io::Result<()> {
    if let Some(padre) = destino.parent() {
        fs::create_dir_all(padre)?;
    }
    if destino.exists() {
        fs::copy(destino, destino.with_extension("bak"))?;
    }
    let tmp = destino.with_extension("tmp");
    fs::write(&tmp, contenido)?;
    fs::rename(&tmp, destino)?;
    Ok(())
}

fn main() -> io::Result<()> {
    let dir = std::env::temp_dir().join("rust_ej9_bak");
    let archivo = dir.join("prefs.json");

    guardar_con_respaldo(&archivo, "{\"tema\":\"claro\"}")?;
    guardar_con_respaldo(&archivo, "{\"tema\":\"negro\"}")?;

    assert_eq!(fs::read_to_string(&archivo)?, "{\"tema\":\"negro\"}");
    assert_eq!(fs::read_to_string(archivo.with_extension("bak"))?, "{\"tema\":\"claro\"}");

    fs::remove_dir_all(&dir)?;
    println!("Guardado atómico con .bak verificado ✓");
    Ok(())
}
```

</details>

---

## Reto 3 · Descargador / Procesador cancelable con progreso y `AtomicBool` (Intermedio)

**Conceptos:** `Arc<AtomicBool>`, `Ordering::Relaxed`, estado `EstadoTarea`, detención limpia.

**Enunciado:**
1. Crea `enum ResultadoLote { Completado(usize), Cancelado { procesados: usize } }`.
2. Implementa `fn procesar_lote(total: usize, cancelar: &AtomicBool, mut on_paso: impl FnMut(usize)) -> ResultadoLote`.
3. Simula que al llegar al paso `3` de `10`, el callback activa `cancelar.store(true, Ordering::Relaxed)` y verifica que se devuelva `Cancelado { procesados: 3 }`.

<details>
<summary>💡 Ver pista</summary>

Comprueba `cancelar.load(Ordering::Relaxed)` al inicio de cada iteración del bucle `for i in 1..=total`.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
use std::sync::atomic::{AtomicBool, Ordering};

#[derive(Debug, PartialEq)]
enum ResultadoLote {
    Completado(usize),
    Cancelado { procesados: usize },
}

fn procesar_lote(
    total: usize,
    cancelar: &AtomicBool,
    mut on_paso: impl FnMut(usize),
) -> ResultadoLote {
    let mut hechos = 0;
    for paso in 1..=total {
        if cancelar.load(Ordering::Relaxed) {
            return ResultadoLote::Cancelado { procesados: hechos };
        }
        hechos = paso;
        on_paso(paso);
    }
    ResultadoLote::Completado(hechos)
}

fn main() {
    let cancelar = AtomicBool::new(false);
    let res = procesar_lote(10, &cancelar, |paso| {
        if paso == 3 {
            cancelar.store(true, Ordering::Relaxed);
        }
    });

    assert_eq!(res, ResultadoLote::Cancelado { procesados: 3 });
    println!("Cancelación cooperativa verificada -> {res:?} ✓");
}
```

</details>

---

## Reto 4 · Validador de manifiesto *Updater* (`latest.json`) con SemVer (Intermedio)

**Conceptos:** Seguridad de actualizaciones, validación de HTTPS + firma no vacía + versión superior.

**Enunciado:**
1. Crea `struct ManifiestoUpdate<'a> { version: &'a str, url: &'a str, firma: &'a str }`.
2. Implementa `fn validar_update(actual: (u32, u32, u32), m: &ManifiestoUpdate<'_>) -> Result<bool, &'static str>`:
   - Exige que `m.url` empiece por `"https://"`.
   - Exige que `m.firma.trim()` no esté vacía.
   - Parsea `m.version` (`"X.Y.Z"`) y devuelve `Ok(true)` solo si es estrictamente mayor que `actual`.

<details>
<summary>💡 Ver pista</summary>

En Rust, las tuplas `(u32, u32, u32)` implementan `Ord` lexicográficamente automáticamente: `(1, 3, 0) > (1, 2, 9)` es `true` sin escribir comparadores manuales!

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
struct ManifiestoUpdate<'a> {
    version: &'a str,
    url: &'a str,
    firma: &'a str,
}

fn parsear_tupla(v: &str) -> Result<(u32, u32, u32), &'static str> {
    let p: Vec<&str> = v.trim().trim_start_matches('v').split('.').collect();
    if p.len() != 3 {
        return Err("Formato SemVer inválido");
    }
    let a = p[0].parse().map_err(|_| "Major inválido")?;
    let b = p[1].parse().map_err(|_| "Minor inválido")?;
    let c = p[2].parse().map_err(|_| "Patch inválido")?;
    Ok((a, b, c))
}

fn validar_update(actual: (u32, u32, u32), m: &ManifiestoUpdate<'_>) -> Result<bool, &'static str> {
    if !m.url.starts_with("https://") {
        return Err("La URL de descarga debe usar HTTPS");
    }
    if m.firma.trim().is_empty() {
        return Err("Falta firma criptográfica del paquete");
    }
    let remota = parsear_tupla(m.version)?;
    Ok(remota > actual)
}

fn main() {
    let ok = ManifiestoUpdate { version: "1.3.0", url: "https://cdn.app/v1.3.0.AppImage", firma: "RWQ..." };
    let sin_https = ManifiestoUpdate { version: "1.3.0", url: "http://inseguro/app", firma: "RWQ..." };
    let sin_firma = ManifiestoUpdate { version: "1.3.0", url: "https://cdn.app/app", firma: "   " };

    assert_eq!(validar_update((1, 2, 9), &ok), Ok(true));
    assert_eq!(validar_update((1, 3, 0), &ok), Ok(false));
    assert!(validar_update((1, 2, 0), &sin_https).is_err());
    assert!(validar_update((1, 2, 0), &sin_firma).is_err());
    println!("Validador de Updater seguro verificado ✓");
}
```

</details>

---

## Reto 5 · Índice invertido de etiquetas para búsqueda instantánea en Desktop + Tests (Integrador Final)

**Conceptos:** `HashMap<String, Vec<u64>>`, deduplicación ordenada, búsqueda en memoria sub-milisegundo y `#[cfg(test)]`.

**Enunciado:**
Para que una app de escritorio con miles de notas filtre por etiqueta al instante:
1. Crea `pub struct IndiceEtiquetas` que mapee cada etiqueta normalizada (minúsculas) a los IDs de notas que la contienen.
2. Implementa `indexar(&mut self, nota_id: u64, etiquetas: &[&str])` (sin duplicar el mismo `nota_id` en una etiqueta) y `consultar(&self, etiqueta: &str) -> &[u64]`.
3. Implementa `consultar_todas(&self, etiquetas: &[&str]) -> Vec<u64>` que devuelva los IDs presentes en **todas** las etiquetas solicitadas (intersección).
4. Valida con 2 tests en `#[cfg(test)] mod tests`.

<details>
<summary>💡 Ver pista</summary>

En `consultar_todas`, parte de los IDs de la primera etiqueta y usa `.retain(|id| otros_ids.contains(id))` para cada etiqueta restante.

</details>

<details>
<summary>✅ Ver solución en Rust (ejecutable con `cargo test`)</summary>

```rust
use std::collections::HashMap;

#[derive(Default)]
pub struct IndiceEtiquetas {
    mapa: HashMap<String, Vec<u64>>,
}

impl IndiceEtiquetas {
    pub fn indexar(&mut self, nota_id: u64, etiquetas: &[&str]) {
        for raw in etiquetas {
            let tag = raw.trim().to_lowercase();
            if tag.is_empty() {
                continue;
            }
            let ids = self.mapa.entry(tag).or_default();
            if !ids.contains(&nota_id) {
                ids.push(nota_id);
                ids.sort_unstable();
            }
        }
    }

    pub fn consultar(&self, etiqueta: &str) -> &[u64] {
        let tag = etiqueta.trim().to_lowercase();
        self.mapa.get(&tag).map(Vec::as_slice).unwrap_or(&[])
    }

    pub fn consultar_todas(&self, etiquetas: &[&str]) -> Vec<u64> {
        let Some((primera, resto)) = etiquetas.split_first() else {
            return Vec::new();
        };
        let mut candidatos = self.consultar(primera).to_vec();
        for tag in resto {
            let lista = self.consultar(tag);
            candidatos.retain(|id| lista.contains(id));
        }
        candidatos
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn busca_por_una_y_multiples_etiquetas() {
        let mut idx = IndiceEtiquetas::default();
        idx.indexar(1, &["Rust", "Desktop", "SQLite"]);
        idx.indexar(2, &["rust", "Backend"]);
        idx.indexar(3, &["Rust", "Desktop"]);

        assert_eq!(idx.consultar("rust"), &[1, 2, 3]);
        assert_eq!(idx.consultar_todas(&["rust", "desktop"]), vec![1, 3]);
        assert_eq!(idx.consultar_todas(&["rust", "desktop", "sqlite"]), vec![1]);
    }

    #[test]
    fn etiqueta_inexistente_devuelve_vacio() {
        let idx = IndiceEtiquetas::default();
        assert!(idx.consultar("inexistente").is_empty());
        assert!(idx.consultar_todas(&["rust", "otra"]).is_empty());
    }
}
```

</details>

---

## Checklist de avance (Sección 9)

- [ ] Reto 1: Resolvedor portable de `app_data` por SO
- [ ] Reto 2: Guardado atómico con `.tmp` y `.bak`
- [ ] Reto 3: Worker cancelable con `AtomicBool`
- [ ] Reto 4: Validador HTTPS + firma + SemVer para *updater*
- [ ] Reto 5: Índice invertido de etiquetas con `cargo test`
