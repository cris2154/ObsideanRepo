# 02 · Interfaces Multiplataforma con **Dioxus** (y Cuándo Elegir Cada Opción)

Si vienes de React, **Dioxus** te resultará familiar en 5 minutos: usa una macro `rsx!` muy parecida a JSX, hooks (`use_signal`, `use_resource`) y compila la **misma base de código Rust** para **Web (WASM), Escritorio y Móvil**.

![Dioxus multiplataforma con rsx! y matriz de decisión Frontend Rust](../img/02-dioxus-multiplataforma.jpg)

## 1. Componente Dioxus (`rsx!` + `use_signal`)

```rust,ignore
use dioxus::prelude::*;

#[component]
pub fn BuscadorNotas() -> Element {
    let mut filtro = use_signal(String::new);
    let notas = ["Rust Ownership", "Axum Microservicios", "Leptos & Dioxus"];

    let filtradas: Vec<&&str> = notas
        .iter()
        .filter(|n| n.to_lowercase().contains(&filtro().to_lowercase()))
        .collect();

    rsx! {
        div {
            input {
                placeholder: "Filtrar notas...",
                value: "{filtro}",
                oninput: move |ev| filtro.set(ev.value()),
            }
            ul {
                for nota in filtradas {
                    li { "{nota}" }
                }
            }
        }
    }
}
```

## 2. Matriz honesta de decisión: ¿React/Astro+WASM, Leptos o Dioxus?

| Opción | Mejor para… | Ventaja principal | Contrapartida |
|---|---|---|---|
| **React / Astro + Rust WASM** | Equipos web existentes, SEO, sitios con ecosistema UI gigante (Tailwind, Radix, shadcn) | Ecosistema JS enorme + velocidad Rust solo donde duele | Mantienes 2 lenguajes (TS + Rust) |
| **Leptos** | Web Apps full-stack 100% Rust con SSR rápido sobre Axum | Rendimiento extremo (sin Virtual DOM) + `#[server]` functions integradas | Ecosistema de librerías UI más pequeño que React |
| **Dioxus** | Apps 100% Rust que apuntan a **Web + Desktop + Mobile** | Sintaxis familiar tipo React (`rsx!`) + CLI `dx` con hot-reload | Ecosistema aún en rápida evolución |

## 3. Árbol declarativo minimalista en Rust puro (cómo funciona `rsx!` / `view!`)

```rust
#[derive(Debug)]
enum NodoUi {
    Texto(String),
    Elemento { tag: &'static str, hijos: Vec<NodoUi> },
}

fn render_html(nodo: &NodoUi) -> String {
    match nodo {
        NodoUi::Texto(t) => t.replace('&', "&amp;").replace('<', "&lt;").replace('>', "&gt;"),
        NodoUi::Elemento { tag, hijos } => {
            let interno: String = hijos.iter().map(render_html).collect();
            format!("<{tag}>{interno}</{tag}>")
        }
    }
}

fn main() {
    let vista = NodoUi::Elemento {
        tag: "div",
        hijos: vec![NodoUi::Elemento {
            tag: "h1",
            hijos: vec![NodoUi::Texto("Rust <WASM>".into())],
        }],
    };
    assert_eq!(render_html(&vista), "<div><h1>Rust &lt;WASM&gt;</h1></div>");
    println!("Renderizador declarativo seguro contra XSS verificado ✓");
}
```

> ==**💡 Regla práctica:** si ya tienes un frontend complejo en React o Astro, **no lo reescribas** — acelera solo los cuellos de botella con **WASM (Sección 13)**. Elige **Leptos** o **Dioxus** para proyectos nuevos donde el equipo domina Rust y quiere 1 solo lenguaje full-stack.==
