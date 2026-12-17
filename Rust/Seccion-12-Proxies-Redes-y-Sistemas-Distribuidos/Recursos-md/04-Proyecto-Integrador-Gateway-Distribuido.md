# 04 · Proyecto Integrador: API Gateway y Balanceador Distribuido

Cerramos el bloque **Backend, Cloud y Sistemas Distribuidos (Secciones 10–12)** integrando un núcleo de **API Gateway** en Rust puro: enrutamiento por prefijo de ruta, balanceo *Round-Robin* con *health-checks*, degradación automática por fallos consecutivos y pruebas automatizadas.

![Arquitectura del API Gateway Distribuido con health-checks y enrutamiento](../img/04-proyecto-gateway-distribuido.jpg)

## Núcleo completo `gateway.rs` (100% compilable y probado con `cargo test`)

```rust
use std::collections::HashMap;

#[derive(Debug, Clone)]
pub struct Upstream {
    pub url: String,
    pub sano: bool,
    pub fallos_seguidos: u32,
}

#[derive(Default)]
pub struct PoolServicio {
    nodos: Vec<Upstream>,
    cursor: usize,
    umbral_fallos: u32,
}

impl PoolServicio {
    pub fn nuevo(urls: &[&str], umbral_fallos: u32) -> Self {
        let nodos = urls
            .iter()
            .map(|u| Upstream { url: (*u).to_string(), sano: true, fallos_seguidos: 0 })
            .collect();
        Self { nodos, cursor: 0, umbral_fallos: umbral_fallos.max(1) }
    }

    pub fn siguiente_sano(&mut self) -> Option<String> {
        let total = self.nodos.len();
        for _ in 0..total {
            let idx = self.cursor % total;
            self.cursor = self.cursor.wrapping_add(1);
            if self.nodos[idx].sano {
                return Some(self.nodos[idx].url.clone());
            }
        }
        None
    }

    pub fn reportar_fallo(&mut self, url: &str) {
        if let Some(n) = self.nodos.iter_mut().find(|n| n.url == url) {
            n.fallos_seguidos += 1;
            if n.fallos_seguidos >= self.umbral_fallos {
                n.sano = false;
            }
        }
    }

    pub fn marcar_recuperado(&mut self, url: &str) {
        if let Some(n) = self.nodos.iter_mut().find(|n| n.url == url) {
            n.sano = true;
            n.fallos_seguidos = 0;
        }
    }
}

#[derive(Default)]
pub struct ApiGateway {
    rutas: HashMap<String, PoolServicio>,
}

impl ApiGateway {
    pub fn registrar_ruta(&mut self, prefijo: &str, pool: PoolServicio) {
        self.rutas.insert(prefijo.to_string(), pool);
    }

    pub fn resolver(&mut self, path: &str) -> Result<String, (u16, &'static str)> {
        // Elige el prefijo registrado más largo que coincida con `path`
        let clave = self
            .rutas
            .keys()
            .filter(|prefijo| path.starts_with(prefijo.as_str()))
            .max_by_key(|p| p.len())
            .cloned()
            .ok_or((404, "Ruta no registrada en Gateway"))?;

        let pool = self.rutas.get_mut(&clave).unwrap();
        pool.siguiente_sano()
            .ok_or((503, "Todos los backends están no disponibles"))
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn balancea_y_aisla_nodos_caidos() {
        let mut gw = ApiGateway::default();
        gw.registrar_ruta("/api/pedidos", PoolServicio::nuevo(&["http://p1:3000", "http://p2:3000"], 2));

        assert_eq!(gw.resolver("/api/pedidos/10"), Ok("http://p1:3000".into()));
        assert_eq!(gw.resolver("/api/pedidos/11"), Ok("http://p2:3000".into()));

        // `p1` falla 2 veces -> aislado automáticamente
        let pool = gw.rutas.get_mut("/api/pedidos").unwrap();
        pool.reportar_fallo("http://p1:3000");
        pool.reportar_fallo("http://p1:3000");

        assert_eq!(gw.resolver("/api/pedidos/12"), Ok("http://p2:3000".into()));
        assert_eq!(gw.resolver("/api/pedidos/13"), Ok("http://p2:3000".into()));

        // Recuperación por health-check
        gw.rutas.get_mut("/api/pedidos").unwrap().marcar_recuperado("http://p1:3000");
        assert_eq!(gw.resolver("/api/pedidos/14"), Ok("http://p1:3000".into()));
    }

    #[test]
    fn devuelve_404_y_503_correctamente() {
        let mut gw = ApiGateway::default();
        gw.registrar_ruta("/api/pagos", PoolServicio::nuevo(&["http://pay1:3000"], 1));
        assert_eq!(gw.resolver("/desconocida"), Err((404, "Ruta no registrada en Gateway")));

        gw.rutas.get_mut("/api/pagos").unwrap().reportar_fallo("http://pay1:3000");
        assert_eq!(gw.resolver("/api/pagos/1"), Err((503, "Todos los backends están no disponibles")));
    }
}
```

> ==**💡 Bloque Cloud/Distribuido completado (Secciones 10–12):** ahora comprendes de extremo a extremo el stack backend de alta escala en Rust (Axum + WebSockets + gRPC + NATS/Kafka + Outbox/Sagas + OpenTelemetry + Pingora/Consistent Hashing/Raft). En la **Sección 13** cruzamos al navegador y al Edge con **WebAssembly**.==
