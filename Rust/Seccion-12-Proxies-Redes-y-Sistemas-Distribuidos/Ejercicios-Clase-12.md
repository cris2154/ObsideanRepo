# 🧪 Ejercicios Prácticos · Sección 12: Proxies, Sharding y Consenso

Pon a prueba los algoritmos de infraestructura y sistemas distribuidos de la **Sección 12** (*Round-Robin* con pesos, *Consistent Hashing*, quórums `W + R > N`, replicación de log Raft y Gateway). Todas las soluciones compilan en **Rust puro**.

> ⬅️ **Volver al índice:** [[Clase-12-Proxies-Redes-y-Sistemas-Distribuidos.md|Clase 12 · Proxies y Sistemas Distribuidos]] · 🎨 **Mapa visual:** [[Clase-12-Mapa-de-Estudio.excalidraw]]

![Ruta de ejercicios de la Sección 12](img/ejercicios-clase-12.jpg)

---

## Reto 1 · Balanceador *Weighted Round-Robin* (Básico)

**Conceptos:** Tráfico ponderado (ej. nodo potente recibe 3× más tráfico que uno pequeño).

**Enunciado:**
Crea `struct WeightedPool { secuencia: Vec<&'static str>, idx: usize }` que reciba `[("srv-grande", 3), ("srv-chico", 1)]` y devuelva en ciclos repetidos `"srv-grande", "srv-grande", "srv-grande", "srv-chico"`.

<details>
<summary>💡 Ver pista</summary>

Expande cada nodo según su peso al construir el `Vec` y avanza `idx = (idx + 1) % secuencia.len()`.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
struct WeightedPool {
    secuencia: Vec<&'static str>,
    idx: usize,
}

impl WeightedPool {
    fn nuevo(pesos: &[(&'static str, usize)]) -> Self {
        let mut secuencia = Vec::new();
        for &(nombre, peso) in pesos {
            for _ in 0..peso {
                secuencia.push(nombre);
            }
        }
        Self { secuencia, idx: 0 }
    }

    fn siguiente(&mut self) -> Option<&'static str> {
        if self.secuencia.is_empty() {
            return None;
        }
        let elegido = self.secuencia[self.idx];
        self.idx = (self.idx + 1) % self.secuencia.len();
        Some(elegido)
    }
}

fn main() {
    let mut pool = WeightedPool::nuevo(&[("srv-grande", 3), ("srv-chico", 1)]);
    let lote: Vec<&str> = (0..4).map(|_| pool.siguiente().unwrap()).collect();
    assert_eq!(lote, vec!["srv-grande", "srv-grande", "srv-grande", "srv-chico"]);
    println!("Weighted Round-Robin verificado -> {lote:?} ✓");
}
```

</details>

---

## Reto 2 · Verificador de Quórum fuerte (`W + R > N`) (Básico)

**Conceptos:** Consistencia fuerte en replicación, tolerancia máxima a nodos caídos.

**Enunciado:**
Implementa `fn validar_quorum(n: usize, w: usize, r: usize) -> Result<bool, &'static str>`:
- Rechaza si `n == 0`, `w == 0`, `r == 0`, `w > n` o `r > n`.
- Devuelve `Ok(true)` si garantiza consistencia fuerte (`w + r > n`), o `Ok(false)` si solo es consistencia eventual.

<details>
<summary>💡 Ver pista</summary>

Comprueba primero los límites válidos (`1..=n`) y al final retorna `Ok(w + r > n)`.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
fn validar_quorum(n: usize, w: usize, r: usize) -> Result<bool, &'static str> {
    if n == 0 || w == 0 || r == 0 || w > n || r > n {
        return Err("Parámetros N, W, R fuera de rango");
    }
    Ok(w + r > n)
}

fn main() {
    assert_eq!(validar_quorum(3, 2, 2), Ok(true));  // Consistencia fuerte
    assert_eq!(validar_quorum(3, 1, 1), Ok(false)); // Eventual
    assert!(validar_quorum(3, 4, 1).is_err());
    println!("Validador de quórum W+R>N verificado ✓");
}
```

</details>

---

## Reto 3 · *Consistent Hashing* con replicación en `K` nodos distintos (Intermedio)

**Conceptos:** `BTreeMap`, elegir los primeros `K` nodos físicos **distintos** siguiendo el anillo para replicar un dato.

**Enunciado:**
Dado un anillo `BTreeMap<u64, String>`, implementa `fn nodos_replica(anillo: &BTreeMap<u64, String>, hash: u64, k: usize) -> Vec<String>` que camine desde `hash` en sentido horario (envolviendo al principio) hasta reunir `k` nombres de servidores físicos **sin duplicados**.

<details>
<summary>💡 Ver pista</summary>

Encadena `anillo.range(hash..).chain(anillo.iter())` para recorrer el anillo circular completo en un solo iterador sin código duplicado.

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
use std::collections::BTreeMap;

fn nodos_replica(anillo: &BTreeMap<u64, String>, hash: u64, k: usize) -> Vec<String> {
    let mut elegidos = Vec::new();
    for (_, nodo) in anillo.range(hash..).chain(anillo.iter()) {
        if !elegidos.contains(nodo) {
            elegidos.push(nodo.clone());
            if elegidos.len() == k {
                break;
            }
        }
    }
    elegidos
}

fn main() {
    let anillo = BTreeMap::from([
        (10, "n1".into()),
        (25, "n1".into()),
        (50, "n2".into()),
        (80, "n3".into()),
    ]);
    assert_eq!(nodos_replica(&anillo, 20, 2), vec!["n1", "n2"]);
    assert_eq!(nodos_replica(&anillo, 75, 2), vec!["n3", "n1"]); // Envuelve al inicio
    println!("Replicación en anillo Consistent Hashing verificada ✓");
}
```

</details>

---

## Reto 4 · Replicación y *commit* de log en Raft (Intermedio)

**Conceptos:** `commit_index` avanza solo cuando una mayoría (`> N / 2`) de réplicas confirmó el índice.

**Enunciado:**
Dado el arreglo `match_index: &[u64]` con el último índice confirmado por cada nodo del clúster (incluyendo al líder), implementa `fn calcular_commit_index(match_index: &[u64]) -> u64` que calcule el mayor índice confirmado por al menos `(n / 2) + 1` nodos.

<details>
<summary>💡 Ver pista</summary>

Ordena una copia en orden **descendente** (`b.cmp(a)`): el elemento en la posición `n / 2` (la mediana) es exactamente el mayor índice que tiene mayoría garantizada!

</details>

<details>
<summary>✅ Ver solución en Rust</summary>

```rust
fn calcular_commit_index(match_index: &[u64]) -> u64 {
    if match_index.is_empty() {
        return 0;
    }
    let mut ordenado = match_index.to_vec();
    ordenado.sort_unstable_by(|a, b| b.cmp(a));
    ordenado[ordenado.len() / 2]
}

fn main() {
    // 5 nodos: líder en 10, seguidores en 10, 9, 7, 2 -> mayoría (3 nodos) >= 9
    assert_eq!(calcular_commit_index(&[10, 10, 9, 7, 2]), 9);
    // 3 nodos: líder en 5, 1 seguidor en 5, 1 caído en 0 -> mayoría (2 nodos) >= 5
    assert_eq!(calcular_commit_index(&[5, 5, 0]), 5);
    println!("Cálculo de commit_index en Raft verificado ✓");
}
```

</details>

---

## Reto 5 · Enrutador de *Sticky Sessions* por IP con fallback + Tests (Integrador)

**Conceptos:** Combinar *hashing* por cliente con salto automático a otro nodo sano si el primario cae, `#[cfg(test)]`.

**Enunciado:**
Implementa `pub fn enrutar_sticky<'a>(nodos: &[(&'a str, bool)], cliente_ip: &str) -> Option<&'a str>` donde cada tupla es `(url, sano)`: calcula un índice inicial determinista desde `cliente_ip` y busca circularmente el primer nodo sano (o `None` si todos cayeron). Valida con 2 tests en `#[cfg(test)] mod tests`.

<details>
<summary>💡 Ver pista</summary>

Usa `(inicio + desplazamiento) % nodos.len()` para que la misma IP siempre caiga en el mismo servidor mientras siga sano y migre limpiamente si cae.

</details>

<details>
<summary>✅ Ver solución en Rust (ejecutable con `cargo test`)</summary>

```rust
pub fn enrutar_sticky<'a>(nodos: &[(&'a str, bool)], cliente_ip: &str) -> Option<&'a str> {
    if nodos.is_empty() {
        return None;
    }
    let hash = cliente_ip
        .bytes()
        .fold(0_usize, |acc, b| acc.wrapping_mul(31).wrapping_add(usize::from(b)));
    let inicio = hash % nodos.len();

    for offset in 0..nodos.len() {
        let (url, sano) = nodos[(inicio + offset) % nodos.len()];
        if sano {
            return Some(url);
        }
    }
    None
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn mantiene_afinidad_y_hace_fallback_si_cae() {
        let todos_sanos = [("n1", true), ("n2", true), ("n3", true)];
        let primario = enrutar_sticky(&todos_sanos, "190.12.45.8").unwrap();
        assert_eq!(enrutar_sticky(&todos_sanos, "190.12.45.8"), Some(primario));

        // Simulamos que el nodo primario cae
        let con_caida: Vec<(&str, bool)> = todos_sanos
            .iter()
            .map(|&(u, s)| (u, s && u != primario))
            .collect();
        let respaldo = enrutar_sticky(&con_caida, "190.12.45.8").unwrap();
        assert_ne!(respaldo, primario);
    }

    #[test]
    fn devuelve_none_si_todos_caen() {
        let caidos = [("n1", false), ("n2", false)];
        assert_eq!(enrutar_sticky(&caidos, "10.0.0.1"), None);
    }
}
```

</details>

---

## Checklist de avance (Sección 12)

- [ ] Reto 1: Balanceador *Weighted Round-Robin*
- [ ] Reto 2: Validador de Quórum `W + R > N`
- [ ] Reto 3: Réplicas en anillo *Consistent Hashing*
- [ ] Reto 4: Cálculo de `commit_index` mayoritario en Raft
- [ ] Reto 5: *Sticky Sessions* con fallback automático y `cargo test`
