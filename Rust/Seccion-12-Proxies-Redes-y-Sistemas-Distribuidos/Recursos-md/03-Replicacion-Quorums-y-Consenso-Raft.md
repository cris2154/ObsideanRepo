# 03 · Replicación, Quórums (`W + R > N`) y Consenso **Raft**

Cuando un servicio corre en varios nodos distribuidos, **una partición de red puede aislar a un nodo del resto**. Para no perder datos ni sufrir *split-brain* (dos líderes escribiendo datos contradictorios), los sistemas distribuidos usan **Quórums** y **Consenso (Raft)**.

![Quórums W+R>N, CAP y máquina de estados del algoritmo Raft](../img/03-replicacion-quorums-raft.jpg)

## 1. Quórums de lectura/escritura y teorema CAP

En un clúster de `N` réplicas (ej. `N = 3`):
- **Quórum estricto (`W + R > N`):** si escribes confirmando en `W = 2` nodos y lees de `R = 2` nodos, **al menos 1 nodo se solapa**, garantizando leer siempre la versión más reciente.
- **CAP en la práctica:** las particiones de red (**P**) siempre existen; ante un corte, eliges **Consistencia (CP)** —rechazar escrituras en la minoría (etcd, PostgreSQL síncrono, TiKV/Raft)— o **Disponibilidad (AP)** —aceptar escrituras con resolución posterior (cachés, Cassandra eventual).

## 2. Cómo funciona el consenso **Raft** (en 3 roles)

1. **`Seguidor` (*Follower*):** recibe *heartbeats* y entradas de log del líder. Si vence su *election timeout*, pasa a `Candidato`.
2. **`Candidato` (*Candidate*):** incrementa su `termino` (`term += 1`), vota por sí mismo y pide votos (`RequestVote`). Si obtiene mayoría (`> N / 2`), se vuelve `Líder`.
3. **`Líder` (*Leader*):** acepta escrituras, replica la entrada al log de los seguidores (`AppendEntries`) y solo confirma (*commit*) cuando una **mayoría** la ha persistido.

## 3. Regla de elección de líder y mayoría Raft en Rust puro

```rust
#[derive(Debug, PartialEq)]
enum RolRaft {
    Seguidor,
    Candidato,
    Lider,
}

struct NodoRaft {
    termino: u64,
    rol: RolRaft,
    votos_recibidos: usize,
    total_nodos: usize,
}

impl NodoRaft {
    fn nuevo(total_nodos: usize) -> Self {
        Self { termino: 0, rol: RolRaft::Seguidor, votos_recibidos: 0, total_nodos }
    }

    fn iniciar_eleccion(&mut self) {
        self.termino += 1;
        self.rol = RolRaft::Candidato;
        self.votos_recibidos = 1; // Vota por sí mismo
    }

    fn recibir_voto(&mut self, termino_voto: u64) {
        if self.rol == RolRaft::Candidato && termino_voto == self.termino {
            self.votos_recibidos += 1;
            if self.votos_recibidos > self.total_nodos / 2 {
                self.rol = RolRaft::Lider;
            }
        }
    }

    fn observar_termino_mayor(&mut self, termino_remoto: u64) {
        if termino_remoto > self.termino {
            self.termino = termino_remoto;
            self.rol = RolRaft::Seguidor;
            self.votos_recibidos = 0;
        }
    }
}

fn main() {
    let mut n = NodoRaft::nuevo(5); // Mayoría = 3 votos
    n.iniciar_eleccion();
    n.recibir_voto(1);
    assert_eq!(n.rol, RolRaft::Candidato); // 2/5 aún no es mayoría
    n.recibir_voto(1);
    assert_eq!(n.rol, RolRaft::Lider);     // 3/5 -> elegido líder ✓

    n.observar_termino_mayor(2);
    assert_eq!(n.rol, RolRaft::Seguidor);  // Un término mayor degrada al líder viejo (evita split-brain)
    println!("Elección de líder Raft verificada ✓");
}
```

> ==**💡 Regla práctica:** usa siempre un **número impar de nodos** (`3` o `5`) en clústeres Raft/etcd/NATS JetStream: un clúster de 4 nodos tolera los mismos 1 fallos que uno de 3, pero necesita 3 votos en vez de 2 (más lento sin ganar tolerancia a fallos).==
