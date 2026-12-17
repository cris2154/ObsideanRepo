# 02 · DTOs con Serde, Validación y Errores HTTP (`IntoResponse`)

Nunca expongas tus tablas internas ni tus errores crudos al cliente HTTP. En un microservicio profesional separas **DTOs** (contrato externo) del **dominio** (reglas de negocio) y traduces tu `enum AppError` a un JSON uniforme.

![DTOs, validación y mapeo de AppError a respuestas HTTP](../img/02-dtos-validacion-errores.jpg)

## 1. Validar DTOs antes de construir entidades de dominio

Este patrón compila 100% en Rust puro (lo puedes testear sin levantar ningún servidor HTTP):

```rust
#[derive(Debug, PartialEq)]
pub struct CrearUsuarioDto {
    pub email: String,
    pub edad: u8,
}

#[derive(Debug, PartialEq)]
pub struct UsuarioValido {
    pub email: String,
    pub edad: u8,
}

#[derive(Debug, PartialEq)]
pub enum ApiError {
    Validacion(String),
    NoEncontrado(u64),
    Conflicto(String),
    Interno,
}

impl ApiError {
    pub fn codigo_http(&self) -> u16 {
        match self {
            Self::Validacion(_) => 400,
            Self::NoEncontrado(_) => 404,
            Self::Conflicto(_) => 409,
            Self::Interno => 500,
        }
    }

    pub fn mensaje_cliente(&self) -> String {
        match self {
            Self::Validacion(msg) => msg.clone(),
            Self::NoEncontrado(id) => format!("Recurso #{id} no encontrado"),
            Self::Conflicto(msg) => msg.clone(),
            // Nunca filtres detalles internos de SQL o stack traces al cliente
            Self::Interno => String::from("Error interno del servidor"),
        }
    }
}

pub fn validar_usuario(dto: CrearUsuarioDto) -> Result<UsuarioValido, ApiError> {
    let email = dto.email.trim().to_lowercase();
    if !email.contains('@') || email.len() < 5 {
        return Err(ApiError::Validacion(String::from("Email inválido")));
    }
    if dto.edad < 18 {
        return Err(ApiError::Validacion(String::from("Debe ser mayor de edad")));
    }
    Ok(UsuarioValido { email, edad: dto.edad })
}

fn main() {
    let malo = CrearUsuarioDto { email: String::from("sin-arroba"), edad: 25 };
    let err = validar_usuario(malo).unwrap_err();
    println!("HTTP {} -> {}", err.codigo_http(), err.mensaje_cliente());

    let bueno = CrearUsuarioDto { email: String::from(" Ana@Demo.com "), edad: 24 };
    println!("Válido -> {:?}", validar_usuario(bueno).unwrap());
}
```

## 2. Conectar `ApiError` con Axum vía `IntoResponse`

Implementando `IntoResponse` **una sola vez**, todos tus handlers pueden usar el operador `?` libremente:

```rust,ignore
use axum::{http::StatusCode, response::{IntoResponse, Response}, Json};
use serde::Serialize;

#[derive(Serialize)]
struct ErrorBody {
    codigo: u16,
    error: String,
}

impl IntoResponse for ApiError {
    fn into_response(self) -> Response {
        let status = StatusCode::from_u16(self.codigo_http())
            .unwrap_or(StatusCode::INTERNAL_SERVER_ERROR);
        let cuerpo = ErrorBody {
            codigo: status.as_u16(),
            error: self.mensaje_cliente(),
        };
        (status, Json(cuerpo)).into_response()
    }
}

// Ahora cualquier handler es limpio y declarativo:
async fn registrar(Json(dto): Json<CrearUsuarioDto>) -> Result<(StatusCode, Json<UsuarioValido>), ApiError> {
    let usuario = validar_usuario(dto)?; // Si falla -> 400 JSON automáticamente
    Ok((StatusCode::CREATED, Json(usuario)))
}
```

### Mapa rápido de códigos HTTP esenciales

| Código | Constante Axum | Cuándo devolverlo |
|---|---|---|
| `200` | `StatusCode::OK` | Consulta o actualización exitosa |
| `201` | `StatusCode::CREATED` | Recurso nuevo creado (`POST`) |
| `204` | `StatusCode::NO_CONTENT` | Eliminación exitosa (`DELETE`) sin cuerpo |
| `400` | `StatusCode::BAD_REQUEST` | JSON inválido o regla de validación incumplida |
| `401` / `403` | `UNAUTHORIZED` / `FORBIDDEN` | Falta token válido / sin permisos para la acción |
| `404` | `StatusCode::NOT_FOUND` | El recurso solicitado no existe |
| `409` | `StatusCode::CONFLICT` | Duplicado (ej. email ya registrado) o estado incompatible |
| `500` | `StatusCode::INTERNAL_SERVER_ERROR` | Fallo inesperado (loguea en servidor, responde genérico) |

> ==**💡 Regla práctica:** implementa `IntoResponse` en tu error central desde el primer día. Evitas `match` repetidos en cada endpoint y garantizas que tu frontend reciba siempre el mismo formato JSON de error.==
