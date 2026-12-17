# 02 · *Consistent Hashing* y *Sharding* en Rust

Si repartes claves entre `N` servidores con `hash(clave) % N` y mañana agregas 1 servidor (`N + 1`), **casi el 90% de tus claves cambian de dueño**, vaciando toda tu caché de golpe. **Consistent Hashing** arregla esto colocando nodos y claves en un **anillo (`BTreeMap<u64, String>`)**: al añadir o quitar 1 nodo, solo se mueve `~1/N` de las claves.

![Anillo de Consistent Hashing con nodos virtuales en BTreeMap](../img/02-consistent-hashing-sharding.jpg)

## 1. Anillo de *Consistent Hashing* con nodos virtuales (`BTreeMap`)

Usar **nodos virtuales (*vnodes*)** —varias posiciones por servidor físico— evita puntos calientes (*hot spots*) y logra una distribución muy uniforme:

```rust
use std::collections::BTreeMap;

fn hash_estable(datos: &[u8]) -> u64 {
    let mut h: u64 = 0xcbf29ce484222325;
    for &b in datos {
        h ^= u64::from(b);
        h = h.wrapping_mul(0x100000001b3);
    }
    // Mezcla final (SplitMix64) para excelente avalancha y distribución uniforme en el anillo
    h ^= h >> 30;
    h = h.wrapping_mul(0xbf58476d1ce4e5b9);
    h ^= h >> 27;
    h = h.wrapping_mul(0x94d049bb133111eb);
    h ^ (h >> 31)
}

struct AnilloHash {
    replicas: usize,
    anillo: BTreeMap<u64, String>,
}

impl AnilloHash {
    fn nuevo(replicas: usize) -> Self {
        Self { replicas: replicas.max(1), anillo: BTreeMap::new() }
    }

    fn agregar_nodo(&mut self, nodo: &str) {
        for r in 0..self.replicas {
            let clave_vnode = format!("{nodo}#{r}");
            self.anillo.insert(hash_estable(clave_vnode.as_bytes()), nodo.to_string());
        }
    }

    fn quitar_nodo(&mut self, nodo: &str) {
        self.anillo.retain(|_, v| v != nodo);
    }

    fn localizar(&self, clave: &str) -> Option<&str> {
        let h = hash_estable(clave.as_bytes());
        // Busca el primer nodo en sentido horario >= h; si no hay, envuelve al inicio del anillo
        self.anillo
            .range(h..)
            .next()
            .or_else(|| self.anillo.iter().next())
            .map(|(_, nodo)| nodo.as_str())
    }
}

fn main() {
    let mut anillo = AnilloHash::nuevo(50);
    for n in ["cache-a", "cache-b", "cache-c"] {
        anillo.agregar_nodo(n);
    }

    let antes: Vec<String> = (0..100)
        .map(|i| anillo.localizar(&format!("user:{i}")).unwrap().to_string())
        .collect();

    anillo.agregar_nodo("cache-d");
    let movidas = (0..100)
        .filter(|&i| anillo.localizar(&format!("user:{i}")).unwrap() != antes[i])
        .count();

    // Con modulo clásico se moverían ~75; con Consistent Hashing solo ~25 (1/4)
    assert!(movidas < 45);
    anillo.quitar_nodo("cache-d");
    println!("Consistent Hashing verificado: solo {movidas}/100 claves se movieron al escalar ✓");
}
```

> ==**💡 Regla práctica:** `std::collections::BTreeMap::range(h..).next()` hace búsquedas en el anillo en **`O(log V)`** nativo y sin crates externos. Usa entre 50 y 150 *vnodes* por servidor físico para equilibrar la carga.==
