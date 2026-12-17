# 🧪 Ejercicios Prácticos · Sección 7: Microservicios II (Producción)

Pon a prueba los patrones de microservicios en producción de la **Sección 7** (transacciones atómicas en centavos, autenticación Bearer + RBAC, reintentos con *backoff*, claves de idempotencia y configuración *fail-fast* + `/ready`). Todas las soluciones compilan en **Rust puro sin dependencias externas**.

> ⬅️ **Volver al índice:** [[Clase-07-Microservicios-Produccion-SQLx-y-Docker.md|Clase 7 · Microservicios II]] · 🎨 **Mapa visual:** [[Clase-07-Mapa-de-Estudio.excalidraw]]

![Ruta de ejercicios de la Sección 7](img/ejercicios-clase-07.jpg)

---

## Reto 1 · Transacción atómica de transferencia en centavos (Básico)

**Conceptos:** Dinero en `i64` (centavos), validación previa, rollback lógico en caso de error.

**Enunciado:**
1. Implementa `fn transferir(cuentas: &mut HashMap<u64, i64>, desde: u64, hacia: u64, centavos: i64) -> Result<(), &'static str>`.
2. Rechaza si `desde == hacia`, `centavos <= 0`, alguna cuenta no existe o falta saldo.
3. Garantiza que si falla, ninguna cuenta cambia de valor.

<details>
<summary>💡 Ver pista</summary>

Valida las 4 reglas **antes** de realizar la primera mutación en el `HashMap` para garantizar comportamiento atómico.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
use std::collections::HashMap;

fn transferir(
    cuentas: &mut HashMap<u64, i64>,
    desde: u64,
    hacia: u64,
    centavos: i64,
) -> Result<(), &'static str> {
    if desde == hacia {
        return Err("Origen y destino no pueden ser iguales");
    }
    if centavos <= 0 {
        return Err("El monto debe ser mayor a 0");
    }
    let saldo_desde = *cuentas.get(&desde).ok_or("Cuenta origen no existe")?;
    if !cuentas.contains_key(&hacia) {
        return Err("Cuenta destino no existe");
    }
    if saldo_desde < centavos {
        return Err("Fondos insuficientes");
    }

    *cuentas.get_mut(&desde).unwrap() -= centavos;
    *cuentas.get_mut(&hacia).unwrap() += centavos;
    Ok(())
}

fn main() {
    let mut c = HashMap::from([(1, 50_000), (2, 10_000)]);
    assert_eq!(transferir(&mut c, 1, 99, 5_000), Err("Cuenta destino no existe"));
    assert_eq!(c[&1], 50_000);

    transferir(&mut c, 1, 2, 15_000).unwrap();
    assert_eq!((c[&1], c[&2]), (35_000, 25_000));
    println!("Transferencia atómica OK -> {c:?}");
}
```

</details>

---

## Reto 2 · Extractor `Bearer` + validación de expiración y rol (Básico)

**Conceptos:** `Authorization: Bearer <token>`, expiración `exp`, códigos `401` vs `403`.

**Enunciado:**
1. Simula un token con formato `"sub:rol:exp"` (ej. `"42:admin:2000"`).
2. Crea `fn autenticar(header: &str, ahora: u64) -> Result<(u64, String), u16>`:
   - Sin prefijo `"Bearer "` o formato inválido → `Err(401)`
   - Si `exp <= ahora` (expirado) → `Err(401)`
   - Si es válido → `Ok((sub, rol))`
3. Crea `fn exigir_admin(header: &str, ahora: u64) -> Result<u64, u16>` que devuelva `Err(403)` si el rol no es `"admin"`.

<details>
<summary>💡 Ver pista</summary>

Separa claramente **autenticación** (`401`: no sé quién eres o tu token venció) de **autorización** (`403`: sé quién eres, pero no tienes permiso).

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
fn autenticar(header: &str, ahora: u64) -> Result<(u64, String), u16> {
    let token = header.strip_prefix("Bearer ").ok_or(401_u16)?;
    let partes: Vec<&str> = token.split(':').collect();
    if partes.len() != 3 {
        return Err(401);
    }
    let sub: u64 = partes[0].parse().map_err(|_| 401_u16)?;
    let rol = partes[1].to_string();
    let exp: u64 = partes[2].parse().map_err(|_| 401_u16)?;
    if exp <= ahora {
        return Err(401);
    }
    Ok((sub, rol))
}

fn exigir_admin(header: &str, ahora: u64) -> Result<u64, u16> {
    let (sub, rol) = autenticar(header, ahora)?;
    if rol != "admin" {
        return Err(403);
    }
    Ok(sub)
}

fn main() {
    assert_eq!(exigir_admin("Bearer 7:admin:5000", 1000), Ok(7));
    assert_eq!(exigir_admin("Bearer 7:user:5000", 1000), Err(403));
    assert_eq!(exigir_admin("Bearer 7:admin:900", 1000), Err(401));
    assert_eq!(exigir_admin("Basic abc", 1000), Err(401));
    println!("Auth Bearer + RBAC verificado ✓");
}
```

</details>

---

## Reto 3 · Tienda de *Idempotency-Key* para evitar pagos duplicados (Intermedio)

**Conceptos:** Claves de idempotencia (`HashMap<String, String>`), protección ante reintentos de red.

**Enunciado:**
1. Crea `struct ProcesadorPagos { historial: HashMap<String, String>, secuencia: u64 }`.
2. Implementa `cobrar(&mut self, idempotency_key: &str, monto: i64) -> String`:
   - Si la `idempotency_key` ya fue procesada, devuelve **exactamente el mismo comprobante** sin incrementar `secuencia`.
   - Si es nueva, incrementa `secuencia`, genera `"PAGO-{seq}-{monto}"`, lo guarda y lo devuelve.

<details>
<summary>💡 Ver pista</summary>

Verifica primero `if let Some(previo) = self.historial.get(idempotency_key)` para retornar el comprobante cacheado de inmediato.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
use std::collections::HashMap;

#[derive(Default)]
struct ProcesadorPagos {
    historial: HashMap<String, String>,
    secuencia: u64,
}

impl ProcesadorPagos {
    fn cobrar(&mut self, idempotency_key: &str, monto: i64) -> String {
        if let Some(previo) = self.historial.get(idempotency_key) {
            return previo.clone();
        }
        self.secuencia += 1;
        let comprobante = format!("PAGO-{}-{monto}", self.secuencia);
        self.historial
            .insert(idempotency_key.to_string(), comprobante.clone());
        comprobante
    }
}

fn main() {
    let mut pagos = ProcesadorPagos::default();
    let r1 = pagos.cobrar("ord-001", 9900);
    let r2 = pagos.cobrar("ord-001", 9900); // Reintento tras timeout
    let r3 = pagos.cobrar("ord-002", 4500);

    assert_eq!(r1, "PAGO-1-9900");
    assert_eq!(r1, r2); // Mismo comprobante, cero cobro doble
    assert_eq!(r3, "PAGO-2-4500");
    println!("Idempotencia verificada -> {r1} | {r3} ✓");
}
```

</details>

---

## Reto 4 · Reintento con *backoff* exponencial y tope máximo (Intermedio)

**Conceptos:** Reintentos solo en errores transitorios, `min(techo_ms)` para evitar esperas infinitas.

**Enunciado:**
1. Crea `fn calcular_backoff(intento: u32, base_ms: u64, techo_ms: u64) -> u64` que calcule `base_ms * 2^(intento - 1)` limitado a `techo_ms` (usando aritmética saturada `saturating_mul` / `checked_shl` para evitar *overflow*).
2. Pruébalo con `base = 100`, `techo = 1000` para los intentos `1, 2, 3, 4, 5, 100`.

<details>
<summary>💡 Ver pista</summary>

`1_u64.checked_shl(intento.saturating_sub(1))` devuelve `None` si el desplazamiento excede 63 bits, momento en que simplemente retornas `techo_ms`.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
fn calcular_backoff(intento: u32, base_ms: u64, techo_ms: u64) -> u64 {
    let exp = intento.saturating_sub(1);
    match 1_u64.checked_shl(exp) {
        Some(mult) => base_ms.saturating_mul(mult).min(techo_ms),
        None => techo_ms,
    }
}

fn main() {
    assert_eq!(calcular_backoff(1, 100, 1000), 100);
    assert_eq!(calcular_backoff(2, 100, 1000), 200);
    assert_eq!(calcular_backoff(3, 100, 1000), 400);
    assert_eq!(calcular_backoff(4, 100, 1000), 800);
    assert_eq!(calcular_backoff(5, 100, 1000), 1000);
    assert_eq!(calcular_backoff(100, 100, 1000), 1000); // Sin overflow
    println!("Backoff seguro sin overflow verificado ✓");
}
```

</details>

---

## Reto 5 · Evaluador de *Readiness* (`/ready`) + Tests de producción (Integrador)

**Conceptos:** Chequeo de dependencias críticas (`db`, `cache`), código `200` vs `503`, `#[cfg(test)]`.

**Enunciado:**
1. Crea `pub struct Chequeo { pub nombre: &'static str, pub critico: bool, pub ok: bool }`.
2. Implementa `pub fn evaluar_readiness(chequeos: &[Chequeo]) -> (u16, Vec<&'static str>)`:
   - Si algún chequeo **crítico** tiene `ok == false`, devuelve `(503, lista_de_nombres_caidos)`.
   - Si todos los críticos están `ok` (aunque uno no crítico esté caído), devuelve `(200, lista_de_advertencias)`.
3. Agrega 3 tests en `#[cfg(test)] mod tests`.

<details>
<summary>💡 Ver pista</summary>

Usa iteradores (`.iter().filter(...)`) para detectar si falla algún crítico y recolectar todos los nombres con `ok == false`.

</details>

<details>
<summary>✅ Ver solución en Rust (ejecutable con `cargo test`)</summary>

```rust
pub struct Chequeo {
    pub nombre: &'static str,
    pub critico: bool,
    pub ok: bool,
}

pub fn evaluar_readiness(chequeos: &[Chequeo]) -> (u16, Vec<&'static str>) {
    let fallo_critico = chequeos.iter().any(|c| c.critico && !c.ok);
    let caidos: Vec<&'static str> = chequeos
        .iter()
        .filter(|c| !c.ok)
        .map(|c| c.nombre)
        .collect();

    let status = if fallo_critico { 503 } else { 200 };
    (status, caidos)
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn todo_ok_devuelve_200() {
        let ch = [
            Chequeo { nombre: "postgres", critico: true, ok: true },
            Chequeo { nombre: "redis", critico: false, ok: true },
        ];
        assert_eq!(evaluar_readiness(&ch), (200, vec![]));
    }

    #[test]
    fn fallo_no_critico_sigue_listo_con_advertencia() {
        let ch = [
            Chequeo { nombre: "postgres", critico: true, ok: true },
            Chequeo { nombre: "redis", critico: false, ok: false },
        ];
        assert_eq!(evaluar_readiness(&ch), (200, vec!["redis"]));
    }

    #[test]
    fn fallo_critico_devuelve_503() {
        let ch = [
            Chequeo { nombre: "postgres", critico: true, ok: false },
            Chequeo { nombre: "redis", critico: false, ok: true },
        ];
        assert_eq!(evaluar_readiness(&ch), (503, vec!["postgres"]));
    }
}
```

</details>

---

## Checklist de avance (Sección 7)

- [ ] Reto 1: Transferencia atómica en centavos (`i64`)
- [ ] Reto 2: Extractor `Bearer` + RBAC (`401` vs `403`)
- [ ] Reto 3: Procesador de pagos idempotente
- [ ] Reto 4: *Backoff* exponencial sin *overflow*
- [ ] Reto 5: Evaluador `/ready` (`200` / `503`) con `cargo test`
