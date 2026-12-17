# 01 · WebSockets y SSE en Tiempo Real con Axum

No toda interacción web es petición→respuesta. Cuando necesitas notificaciones en vivo, *streaming* de texto (como respuestas de IA) o chats multiusuario, Axum soporta nativamente **SSE (*Server-Sent Events*)** y **WebSockets**.

![Comparativa de SSE unidireccional vs WebSockets bidireccional en Axum](../img/01-websockets-sse-axum.jpg)

## 1. ¿SSE o WebSockets?

| Característica | SSE (`Server-Sent Events`) | WebSockets (`ws://` / `wss://`) |
|---|---|---|
| Dirección | **Servidor → Cliente** (unidireccional) | **Bidireccional** (full-duplex) |
| Protocolo | HTTP estándar (`text/event-stream`) | Upgrade de HTTP a socket binario/texto |
| Reconexión automática | Integrada en `EventSource` del navegador | Debes implementarla en el cliente |
| Casos ideales | Notificaciones, precios en vivo, *streaming* LLM, logs | Chats, edición colaborativa, juegos, trading |

## 2. WebSockets con difusión a salas (`tokio::sync::broadcast`)

```rust,ignore
use axum::{
    extract::{ws::{Message, WebSocket, WebSocketUpgrade}, State},
    response::IntoResponse,
};
use tokio::sync::broadcast;

#[derive(Clone)]
struct ChatState {
    tx: broadcast::Sender<String>, // Un mensaje se entrega a TODOS los clientes suscritos
}

async fn ws_handler(ws: WebSocketUpgrade, State(state): State<ChatState>) -> impl IntoResponse {
    ws.on_upgrade(move |socket| atender_socket(socket, state))
}

async fn atender_socket(mut socket: WebSocket, state: ChatState) {
    let mut rx = state.tx.subscribe();
    loop {
        tokio::select! {
            // Mensaje que llega desde este cliente -> difundir a la sala
            Some(Ok(Message::Text(txt))) = socket.recv() => {
                let _ = state.tx.send(txt.to_string());
            }
            // Mensaje difundido por otro cliente -> enviar a este socket
            Ok(msg) = rx.recv() => {
                if socket.send(Message::Text(msg.into())).await.is_err() {
                    break; // Cliente desconectado
                }
            }
            else => break,
        }
    }
}
```

## 3. Formato SSE en Rust puro (simple y sin librerías extra)

Un evento SSE es texto UTF-8 estructurado terminado en doble salto de línea (`\n\n`):

```rust
fn formatear_evento_sse(id: u64, tipo: &str, datos: &str) -> String {
    format!("id: {id}\nevent: {tipo}\ndata: {datos}\n\n")
}

fn main() {
    let frame = formatear_evento_sse(42, "pedido_actualizado", "{\"estado\":\"enviado\"}");
    assert!(frame.starts_with("id: 42\n"));
    assert!(frame.ends_with("\n\n"));
    print!("{frame}");
}
```

> ==**💡 Regla práctica:** si solo necesitas empujar datos del servidor al navegador (progreso, alertas, *streaming* de IA), elige **SSE** antes que WebSockets: atraviesa proxies corporativos sin fricción, soporta HTTP/2 y el navegador reconecta solo.==
