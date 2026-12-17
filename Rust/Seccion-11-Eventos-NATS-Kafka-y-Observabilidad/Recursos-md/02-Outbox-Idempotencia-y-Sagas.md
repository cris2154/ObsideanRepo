# 02 · *Transactional Outbox*, DLQ y Patrón *Saga*

¿Qué pasa si guardas un pedido en PostgreSQL (`COMMIT`) y justo un milisegundo después se cae la red antes de publicar el evento en NATS/Kafka? Ese fallo clásico se llama **problema del *dual-write*** y se resuelve con el patrón **Outbox**.

![Patrón Transactional Outbox, Dead Letter Queue y compensación Saga](../img/02-outbox-sagas-dlq.jpg)

## 1. Cómo elimina el *dual-write* el patrón Outbox

1. Dentro de la **misma transacción SQL** en PostgreSQL: insertas el pedido en `pedidos` **y** el evento en una tabla `outbox_eventos (id, topico, payload, publicado)`.
2. Si la transacción falla, no se guarda ni el pedido ni el evento.
3. Un worker en segundo plano (*relay*) lee filas con `publicado = false`, las envía a NATS/Kafka y las marca como enviadas.

## 2. *Dead Letter Queue* (DLQ) y *Sagas* con compensación

- **DLQ:** si un consumidor falla `N` veces procesando un mensaje corrupto, no bloquees toda la cola infinitamente: muévelo a una cola `*.dlq` para inspección manual y sigue procesando.
- **Saga:** cuando una operación cruza 3 microservicios (Reservar Stock → Cobrar Tarjeta → Enviar Pedido) y falla el paso 2, ejecutas la **acción compensatoria** del paso 1 (`Liberar Stock`).

## 3. Orquestador de *Saga* con compensación automática en Rust puro

```rust
#[derive(Debug, PartialEq)]
struct ResultadoSaga {
    completada: bool,
    log: Vec<&'static str>,
}

fn ejecutar_saga(fallar_en_pago: bool) -> ResultadoSaga {
    let mut log = Vec::new();
    let mut compensaciones: Vec<&'static str> = Vec::new();

    // Paso 1: Reservar stock
    log.push("1. Stock reservado");
    compensaciones.push("COMPENSAR: Stock liberado");

    // Paso 2: Cobrar tarjeta
    if fallar_en_pago {
        log.push("2. ERROR en cobro -> ejecutando rollback inverso");
        while let Some(comp) = compensaciones.pop() {
            log.push(comp);
        }
        return ResultadoSaga { completada: false, log };
    }
    log.push("2. Cobro aprobado");
    compensaciones.push("COMPENSAR: Reembolso emitido");

    // Paso 3: Despachar envío
    log.push("3. Envío programado");
    ResultadoSaga { completada: true, log }
}

fn main() {
    let ok = ejecutar_saga(false);
    assert!(ok.completada);

    let fallo = ejecutar_saga(true);
    assert!(!fallo.completada);
    assert_eq!(fallo.log.last(), Some(&"COMPENSAR: Stock liberado"));
    println!("Saga con compensación verificada -> {:?} ✓", fallo.log);
}
```

> ==**💡 Regla práctica:** nunca publiques eventos críticos *fuera* de la transacción de base de datos sin Outbox, y ordena siempre las compensaciones de una Saga en **orden inverso (LIFO)** usando una pila (`Vec::pop`).==
