# 04 · Proyecto Integrador Final: Plataforma de Monitoreo Cloud + WASM

Cerramos las **15 secciones** con un motor completo en **Rust puro** (100% compilable tanto para tu servidor Axum como para tu módulo WASM en el navegador): ingesta idempotente de telemetría, agregación por servicio (`total`, `errores`, `p95`), detección automática de alertas y búsqueda *fuzzy* instantánea, cubierto por pruebas unitarias.

![Arquitectura del Proyecto Integrador Final: Plataforma Cloud + WASM](../img/04-proyecto-final-plataforma.jpg)

## Núcleo completo `plataforma.rs` (ejecutable con `cargo test`)

```rust
use std::collections::{HashMap, HashSet};

#[derive(Debug, Clone, PartialEq)]
pub struct Evento {
    pub id: String,
    pub servicio: String,
    pub status: u16,
    pub latencia_ms: u32,
}

#[derive(Debug, PartialEq)]
pub struct ResumenServicio {
    pub total: usize,
    pub errores_5xx: usize,
    pub p95_ms: u32,
    pub en_alerta: bool,
}

#[derive(Default)]
pub struct PlataformaMonitor {
    ids_vistos: HashSet<String>,
    eventos: Vec<Evento>,
}

impl PlataformaMonitor {
    /// Ingesta idempotente (soporta entregas at-least-once de NATS/Kafka)
    pub fn ingerir(&mut self, ev: Evento) -> Result<bool, &'static str> {
        if ev.id.trim().is_empty() || ev.servicio.trim().is_empty() {
            return Err("Evento inválido: id y servicio son obligatorios");
        }
        if !self.ids_vistos.insert(ev.id.clone()) {
            return Ok(false); // Duplicado ignorado limpiamente
        }
        self.eventos.push(ev);
        Ok(true)
    }

    /// Calcula métricas RED (Rate, Errors, Duration p95) por servicio
    pub fn resumen_por_servicio(&self, umbral_p95_ms: u32) -> HashMap<String, ResumenServicio> {
        let mut agrupado: HashMap<&str, Vec<&Evento>> = HashMap::new();
        for ev in &self.eventos {
            agrupado.entry(ev.servicio.as_str()).or_default().push(ev);
        }

        let mut salida = HashMap::new();
        for (srv, lista) in agrupado {
            let total = lista.len();
            let errores_5xx = lista.iter().filter(|e| e.status >= 500).count();
            let mut lats: Vec<u32> = lista.iter().map(|e| e.latencia_ms).collect();
            lats.sort_unstable();
            let idx = ((total as f64 * 0.95).ceil() as usize).saturating_sub(1).min(total - 1);
            let p95_ms = lats[idx];
            let en_alerta = errores_5xx > 0 || p95_ms > umbral_p95_ms;

            salida.insert(
                srv.to_string(),
                ResumenServicio { total, errores_5xx, p95_ms, en_alerta },
            );
        }
        salida
    }

    /// Búsqueda rápida pensada para UI WASM (React/Astro/Leptos)
    pub fn buscar_servicios(&self, consulta: &str) -> Vec<String> {
        let q = consulta.trim().to_lowercase();
        let mut unicos: Vec<String> = self
            .eventos
            .iter()
            .map(|e| e.servicio.clone())
            .filter(|s| q.is_empty() || s.to_lowercase().contains(&q))
            .collect();
        unicos.sort();
        unicos.dedup();
        unicos
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn ingesta_idempotente_metricas_red_y_alertas() {
        let mut mon = PlataformaMonitor::default();
        assert_eq!(mon.ingerir(Evento { id: "1".into(), servicio: "pagos".into(), status: 200, latencia_ms: 40 }), Ok(true));
        assert_eq!(mon.ingerir(Evento { id: "1".into(), servicio: "pagos".into(), status: 200, latencia_ms: 40 }), Ok(false));
        assert_eq!(mon.ingerir(Evento { id: "2".into(), servicio: "pagos".into(), status: 503, latencia_ms: 350 }), Ok(true));
        assert_eq!(mon.ingerir(Evento { id: "3".into(), servicio: "catalogo".into(), status: 200, latencia_ms: 15 }), Ok(true));

        let resumen = mon.resumen_por_servicio(200);
        assert_eq!(resumen["pagos"], ResumenServicio { total: 2, errores_5xx: 1, p95_ms: 350, en_alerta: true });
        assert_eq!(resumen["catalogo"], ResumenServicio { total: 1, errores_5xx: 0, p95_ms: 15, en_alerta: false });
        assert_eq!(mon.buscar_servicios("pag"), vec!["pagos"]);
    }

    #[test]
    fn rechaza_eventos_sin_campos_obligatorios() {
        let mut mon = PlataformaMonitor::default();
        let res = mon.ingerir(Evento { id: " ".into(), servicio: "pagos".into(), status: 200, latencia_ms: 10 });
        assert!(res.is_err());
    }
}
```

> ==**🏆 ¡Curso Maestro de Rust Completado (Secciones 1 a 15)!** Tienes una biblioteca personal completa y verificada que cubre desde `cargo new` hasta **Microservicios (Axum/SQLx/gRPC/NATS)**, **Cloud y Sistemas Distribuidos (OpenTelemetry/Pingora/Raft)**, **Escritorio Multiplataforma (Tauri v2)** y **Web / Frontend Acelerado (WASM + React/Astro + Leptos/Dioxus)**.==
