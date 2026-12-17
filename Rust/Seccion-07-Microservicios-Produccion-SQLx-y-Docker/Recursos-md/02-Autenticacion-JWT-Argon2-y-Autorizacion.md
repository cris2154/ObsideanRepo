# 02 · Autenticación JWT, Argon2 y Autorización (RBAC)

En microservicios *stateless*, el cliente se autentica una vez (validando su contraseña contra un hash **Argon2id**) y recibe un **JWT firmado**. En las peticiones siguientes, un **extractor `AuthUser`** valida el token automáticamente antes de entrar al handler.

![Flujo de autenticación Argon2, JWT y extractor AuthUser en Axum](../img/02-jwt-argon2-auth.jpg)

## 1. Dos reglas innegociables de seguridad

1. **Contraseñas:** nunca en texto plano ni SHA-256 rápido. Usa **`argon2`** (resistente a fuerza bruta en GPU) con *salt* aleatorio por usuario.
2. **Tokens JWT:** el payload solo está codificado en Base64 (**es legible por cualquiera**), lo que lo protege contra manipulación es la **firma criptográfica** con tu secreto en variables de entorno (`JWT_SECRET`). Nunca guardes secretos ni contraseñas dentro de los *claims*.

## 2. Extractor `AuthUser` en Axum (`FromRequestParts`)

Al implementar `FromRequestParts` para `AuthUser`, proteger una ruta consiste simplemente en agregar `auth: AuthUser` como parámetro del handler:

```rust,ignore
use axum::{extract::FromRequestParts, http::{header, request::Parts, StatusCode}};
use jsonwebtoken::{decode, DecodingKey, Validation};
use serde::{Deserialize, Serialize};

#[derive(Debug, Serialize, Deserialize)]
pub struct Claims {
    pub sub: u64,        // ID del usuario
    pub rol: String,     // "user" | "admin"
    pub exp: usize,      // Timestamp de expiración
}

pub struct AuthUser {
    pub user_id: u64,
    pub rol: String,
}

impl<S: Send + Sync> FromRequestParts<S> for AuthUser {
    type Rejection = StatusCode;

    async fn from_request_parts(parts: &mut Parts, _state: &S) -> Result<Self, Self::Rejection> {
        let header_val = parts
            .headers
            .get(header::AUTHORIZATION)
            .and_then(|v| v.to_str().ok())
            .ok_or(StatusCode::UNAUTHORIZED)?;

        let token = header_val.strip_prefix("Bearer ").ok_or(StatusCode::UNAUTHORIZED)?;
        let secreto = std::env::var("JWT_SECRET").map_err(|_| StatusCode::INTERNAL_SERVER_ERROR)?;

        let data = decode::<Claims>(
            token,
            &DecodingKey::from_secret(secreto.as_bytes()),
            &Validation::default(),
        )
        .map_err(|_| StatusCode::UNAUTHORIZED)?;

        Ok(AuthUser { user_id: data.claims.sub, rol: data.claims.rol })
    }
}

// Ruta protegida: Axum exige token válido automáticamente
async fn panel_admin(auth: AuthUser) -> Result<&'static str, StatusCode> {
    if auth.rol != "admin" {
        return Err(StatusCode::FORBIDDEN);
    }
    Ok("Bienvenido al panel admin")
}
```

## 3. Control de acceso por roles (RBAC) en Rust puro

Modelar roles con un `enum` (Sección 2) evita errores de tipeo como `"admn"` en toda tu base de código:

```rust
#[derive(Debug, Clone, Copy, PartialEq)]
enum Rol {
    Lector,
    Editor,
    Admin,
}

#[derive(Debug, Clone, Copy)]
enum Accion {
    Leer,
    Escribir,
    Eliminar,
}

fn puede_ejecutar(rol: Rol, accion: Accion) -> bool {
    match (rol, accion) {
        (Rol::Admin, _) => true,
        (Rol::Editor, Accion::Leer | Accion::Escribir) => true,
        (Rol::Lector, Accion::Leer) => true,
        _ => false,
    }
}

fn main() {
    assert!(puede_ejecutar(Rol::Admin, Accion::Eliminar));
    assert!(puede_ejecutar(Rol::Editor, Accion::Escribir));
    assert!(!puede_ejecutar(Rol::Editor, Accion::Eliminar));
    assert!(puede_ejecutar(Rol::Lector, Accion::Leer));
    assert!(!puede_ejecutar(Rol::Lector, Accion::Escribir));
    println!("Matriz RBAC verificada ✓");
}
```

> ==**💡 Regla práctica:** usa **access tokens cortos** (15–30 min) combinados con *refresh tokens* revocables en base de datos, y recuerda que el *hashing* de Argon2 consume CPU: ejecútalo siempre dentro de `tokio::task::spawn_blocking` para no bloquear el runtime async.==
