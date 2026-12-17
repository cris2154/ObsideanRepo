# 🧪 Ejercicios Prácticos · Sección 6: Microservicios I (Axum y Capas)

Pon a prueba los fundamentos de diseño de microservicios vistos en la **Sección 6** (enrutamiento, DTOs y validación, `ApiError` con códigos HTTP, estado compartido `Arc<RwLock<...>>`, middlewares y pruebas). Todas las soluciones están escritas en **Rust puro sin dependencias externas** para que puedas compilarlas y correr `cargo test` de inmediato, listas para conectarlas a Axum.

> ⬅️ **Volver al índice:** [[Clase-06-Microservicios-Fundamentos-Axum.md|Clase 6 · Microservicios I (Axum)]] · 🎨 **Mapa visual:** [[Clase-06-Mapa-de-Estudio.excalidraw]]

![Ruta de ejercicios de la Sección 6](img/ejercicios-clase-06.jpg)

---

## Reto 1 · Enrutador HTTP mínimo con *path params* (Básico)

**Conceptos:** `enum Metodo`, matching de rutas `"/productos/{id}"`, extracción tipada de `u64`.

**Enunciado:**
1. Crea `enum Metodo { Get, Post }` y `fn despachar(metodo: Metodo, ruta: &str) -> (u16, String)`.
2. Soporta:
   - `GET /health` → `(200, "OK")`
   - `GET /productos/{id}` → si `{id}` es un `u64` válido devuelve `(200, "Producto #{id}")`; si no es número devuelve `(400, "ID inválido")`
   - cualquier otra ruta → `(404, "No encontrado")`

<details>
<summary>💡 Ver pista</summary>

Usa `ruta.strip_prefix("/productos/")` dentro del `match` para extraer el segmento `{id}` limpiamente sin crear vectores.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
enum Metodo {
    Get,
    Post,
}

fn despachar(metodo: Metodo, ruta: &str) -> (u16, String) {
    match (metodo, ruta) {
        (Metodo::Get, "/health") => (200, String::from("OK")),
        (Metodo::Get, r) if r.starts_with("/productos/") => {
            let raw_id = r.strip_prefix("/productos/").unwrap_or("");
            match raw_id.parse::<u64>() {
                Ok(id) => (200, format!("Producto #{id}")),
                Err(_) => (400, format!("ID inválido: '{raw_id}'")),
            }
        }
        (Metodo::Post, "/productos") => (201, String::from("Producto creado")),
        _ => (404, String::from("No encontrado")),
    }
}

fn main() {
    assert_eq!(despachar(Metodo::Get, "/health").0, 200);
    assert_eq!(despachar(Metodo::Get, "/productos/42"), (200, String::from("Producto #42")));
    assert_eq!(despachar(Metodo::Get, "/productos/abc").0, 400);
    assert_eq!(despachar(Metodo::Post, "/productos").0, 201);
    assert_eq!(despachar(Metodo::Get, "/desconocida").0, 404);
    println!("Router verificado ✓");
}
```

</details>

---

## Reto 2 · Validación de DTO y mapeo a `ApiError` (Básico)

**Conceptos:** DTOs, `ApiError` → código HTTP, protección contra filtración de errores internos.

**Enunciado:**
1. Crea `struct CrearItemDto { sku: String, precio: f64, stock: i32 }`.
2. Crea `enum ApiError { BadRequest(String), Conflict(String), Internal }` con `status(&self) -> u16`.
3. Implementa `fn validar_item(dto: &CrearItemDto) -> Result<(), ApiError>`:
   - `sku` no vacío y longitud `>= 3`
   - `precio > 0.0`
   - `stock >= 0`

<details>
<summary>💡 Ver pista</summary>

Aplica `.trim()` al `sku` antes de validar su longitud y devuelve `Err(ApiError::BadRequest(...))` con el primer fallo claro.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
struct CrearItemDto {
    sku: String,
    precio: f64,
    stock: i32,
}

#[derive(Debug, PartialEq)]
enum ApiError {
    BadRequest(String),
    Conflict(String),
    Internal,
}

impl ApiError {
    fn status(&self) -> u16 {
        match self {
            Self::BadRequest(_) => 400,
            Self::Conflict(_) => 409,
            Self::Internal => 500,
        }
    }
}

fn validar_item(dto: &CrearItemDto) -> Result<(), ApiError> {
    if dto.sku.trim().len() < 3 {
        return Err(ApiError::BadRequest(String::from("SKU debe tener al menos 3 caracteres")));
    }
    if dto.precio <= 0.0 {
        return Err(ApiError::BadRequest(String::from("El precio debe ser mayor a 0")));
    }
    if dto.stock < 0 {
        return Err(ApiError::BadRequest(String::from("El stock no puede ser negativo")));
    }
    Ok(())
}

fn main() {
    let ok = CrearItemDto { sku: String::from("LAP-01"), precio: 1200.0, stock: 5 };
    let bad = CrearItemDto { sku: String::from("AB"), precio: -10.0, stock: 1 };
    let dup = ApiError::Conflict(String::from("SKU duplicado"));

    assert!(validar_item(&ok).is_ok());
    assert_eq!(validar_item(&bad).unwrap_err().status(), 400);
    assert_eq!(dup.status(), 409);
    assert_eq!(ApiError::Internal.status(), 500);
    println!("DTOs y ApiError verificados ✓");
}
```

</details>

---

## Reto 3 · Estado compartido concurrente `AppState` con `Arc<RwLock<...>>` (Intermedio)

**Conceptos:** `AppState` clonable, `Arc<RwLock<HashMap>>`, prevención de duplicados (`409 Conflict`).

**Enunciado:**
1. Crea `struct AppState { usuarios: Arc<RwLock<HashMap<String, String>>> }` con `#[derive(Clone, Default)]`.
2. Implementa `registrar(&self, email: &str, nombre: &str) -> Result<(), &'static str>` que devuelva `Err("Email duplicado")` si ya existe.
3. Prueba registrando usuarios desde 2 clones del mismo `AppState` en 2 hilos distintos (`std::thread::spawn`).

<details>
<summary>💡 Ver pista</summary>

Normaliza el email a minúsculas y comprueba `guard.contains_key(&clave)` dentro del mismo `write()` lock para evitar condiciones de carrera entre comprobar e insertar.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
use std::collections::HashMap;
use std::sync::{Arc, RwLock};
use std::thread;

#[derive(Clone, Default)]
struct AppState {
    usuarios: Arc<RwLock<HashMap<String, String>>>,
}

impl AppState {
    fn registrar(&self, email: &str, nombre: &str) -> Result<(), &'static str> {
        let clave = email.trim().to_lowercase();
        let mut guard = self.usuarios.write().expect("RwLock envenenado");
        if guard.contains_key(&clave) {
            return Err("Email duplicado");
        }
        guard.insert(clave, nombre.to_string());
        Ok(())
    }

    fn total(&self) -> usize {
        self.usuarios.read().expect("RwLock envenenado").len()
    }
}

fn main() {
    let state = AppState::default();
    let s1 = state.clone();
    let s2 = state.clone();

    let h1 = thread::spawn(move || s1.registrar("ana@demo.com", "Ana"));
    let h2 = thread::spawn(move || s2.registrar("luis@demo.com", "Luis"));

    assert!(h1.join().unwrap().is_ok());
    assert!(h2.join().unwrap().is_ok());
    assert_eq!(state.registrar("ANA@demo.com", "Duplicada"), Err("Email duplicado"));
    assert_eq!(state.total(), 2);
    println!("AppState thread-safe verificado (total={}) ✓", state.total());
}
```

</details>

---

## Reto 4 · Cadena de middlewares: API Key + Límite de payload (Intermedio)

**Conceptos:** Composición de middlewares al estilo `tower`, *short-circuit* con `401` y `413`.

**Enunciado:**
1. Crea `struct Req<'a> { api_key: Option<&'a str>, body_len: usize, path: &'a str }`.
2. Escribe `fn aplicar_guardias(req: &Req<'_>, clave_valida: &str, max_bytes: usize) -> Result<&'static str, (u16, &'static str)>` que valide:
   - Si `req.path == "/health"`, permite sin API Key.
   - Si falta o no coincide `api_key`, devuelve `Err((401, "No autorizado"))`.
   - Si `body_len > max_bytes`, devuelve `Err((413, "Cuerpo demasiado grande"))`.
   - Si pasa todo, devuelve `Ok("Permitido")`.

<details>
<summary>💡 Ver pista</summary>

Evalúa primero la ruta pública `/health`, luego autenticación (`401`) y por último límite de tamaño (`413`).

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
struct Req<'a> {
    api_key: Option<&'a str>,
    body_len: usize,
    path: &'a str,
}

fn aplicar_guardias(
    req: &Req<'_>,
    clave_valida: &str,
    max_bytes: usize,
) -> Result<&'static str, (u16, &'static str)> {
    if req.path == "/health" {
        return Ok("Salud pública");
    }
    if req.api_key != Some(clave_valida) {
        return Err((401, "No autorizado"));
    }
    if req.body_len > max_bytes {
        return Err((413, "Cuerpo demasiado grande"));
    }
    Ok("Permitido")
}

fn main() {
    let pub_req = Req { api_key: None, body_len: 0, path: "/health" };
    let no_auth = Req { api_key: Some("mal"), body_len: 50, path: "/pedidos" };
    let grande = Req { api_key: Some("secret"), body_len: 9000, path: "/pedidos" };
    let ok = Req { api_key: Some("secret"), body_len: 200, path: "/pedidos" };

    assert!(aplicar_guardias(&pub_req, "secret", 1024).is_ok());
    assert_eq!(aplicar_guardias(&no_auth, "secret", 1024).unwrap_err().0, 401);
    assert_eq!(aplicar_guardias(&grande, "secret", 1024).unwrap_err().0, 413);
    assert!(aplicar_guardias(&ok, "secret", 1024).is_ok());
    println!("Middlewares verificados ✓");
}
```

</details>

---

## Reto 5 · Servicio CRUD completo desacoplado por capas + Tests (Integrador)

**Conceptos:** `trait Repositorio`, capa `Servicio`, errores tipados `ServiceError`, pruebas unitarias `#[cfg(test)]`.

**Enunciado:**
Construye un mini-servicio de **Notas** con separación estricta de capas:
1. `pub trait NotaRepo`: `insertar`, `listar`, `eliminar`.
2. `pub struct ServicioNotas<R: NotaRepo>`: valida que el título no esté vacío al crear y devuelve `Err(ServiceError::NoEncontrada(id))` al borrar un ID inexistente.
3. Agrega un `RepoMemoria` y 2 tests en `#[cfg(test)] mod tests`.

<details>
<summary>💡 Ver pista</summary>

`ServicioNotas<R>` es genérico sobre el repositorio: en producción recibiría `RepoPostgres`, y en tests recibe `RepoMemoria` sin tocar el servicio.

</details>

<details>
<summary>✅ Ver solución en Rust (ejecutable con `cargo test`)</summary>

```rust
#[derive(Debug, Clone, PartialEq)]
pub struct Nota {
    pub id: u64,
    pub titulo: String,
}

#[derive(Debug, PartialEq)]
pub enum ServiceError {
    TituloVacio,
    NoEncontrada(u64),
}

pub trait NotaRepo {
    fn insertar(&mut self, titulo: String) -> Nota;
    fn listar(&self) -> Vec<Nota>;
    fn eliminar(&mut self, id: u64) -> bool;
}

#[derive(Default)]
pub struct RepoMemoria {
    secuencia: u64,
    items: Vec<Nota>,
}

impl NotaRepo for RepoMemoria {
    fn insertar(&mut self, titulo: String) -> Nota {
        self.secuencia += 1;
        let nota = Nota { id: self.secuencia, titulo };
        self.items.push(nota.clone());
        nota
    }

    fn listar(&self) -> Vec<Nota> {
        self.items.clone()
    }

    fn eliminar(&mut self, id: u64) -> bool {
        let antes = self.items.len();
        self.items.retain(|n| n.id != id);
        self.items.len() < antes
    }
}

pub struct ServicioNotas<R: NotaRepo> {
    repo: R,
}

impl<R: NotaRepo> ServicioNotas<R> {
    pub fn nuevo(repo: R) -> Self {
        Self { repo }
    }

    pub fn crear(&mut self, titulo: &str) -> Result<Nota, ServiceError> {
        let limpio = titulo.trim();
        if limpio.is_empty() {
            return Err(ServiceError::TituloVacio);
        }
        Ok(self.repo.insertar(limpio.to_string()))
    }

    pub fn borrar(&mut self, id: u64) -> Result<(), ServiceError> {
        if self.repo.eliminar(id) {
            Ok(())
        } else {
            Err(ServiceError::NoEncontrada(id))
        }
    }

    pub fn todas(&self) -> Vec<Nota> {
        self.repo.listar()
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn crea_lista_y_elimina_notas() {
        let mut srv = ServicioNotas::nuevo(RepoMemoria::default());
        let n1 = srv.crear("  Diseñar API Axum ").unwrap();
        assert_eq!(n1.id, 1);
        assert_eq!(n1.titulo, "Diseñar API Axum");
        assert_eq!(srv.todas().len(), 1);

        srv.borrar(1).unwrap();
        assert!(srv.todas().is_empty());
    }

    #[test]
    fn valida_errores_de_negocio() {
        let mut srv = ServicioNotas::nuevo(RepoMemoria::default());
        assert_eq!(srv.crear("   "), Err(ServiceError::TituloVacio));
        assert_eq!(srv.borrar(99), Err(ServiceError::NoEncontrada(99)));
    }
}
```

</details>

---

## Checklist de avance (Sección 6)

- [ ] Reto 1: Enrutamiento y extracción tipada de *path params*
- [ ] Reto 2: Validación de DTOs y mapeo de `ApiError` a códigos HTTP
- [ ] Reto 3: `AppState` concurrente con `Arc<RwLock<...>>`
- [ ] Reto 4: Guardias de middleware (`401` y `413`)
- [ ] Reto 5: Servicio desacoplado por capas con `cargo test`
