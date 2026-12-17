# 01 · Reactividad de Grano Fino en Rust con **Leptos**

**Leptos** adopta el modelo reactivo moderno de SolidJS (sin *Virtual DOM*): tu función componente se ejecuta **una sola vez** para construir el árbol DOM, y cada **Señal (`signal`)** actualiza directamente el nodo de texto exacto que depende de ella.

![Reactividad de grano fino con señales, Memo y Effect en Leptos](../img/01-leptos-reactividad-senales.jpg)

## 1. Componente Leptos con `signal`, estado derivado y `view!`

```rust,ignore
use leptos::prelude::*;

#[component]
pub fn Contador() -> impl IntoView {
    let (cuenta, set_cuenta) = signal(0_i32);
    // Estado derivado: se recalcula solo cuando cambia `cuenta`
    let doble = move || cuenta.get() * 2;

    view! {
        <section>
            <p>"Cuenta: " {cuenta} " · Doble: " {doble}</p>
            <button on:click=move |_| *set_cuenta.write() += 1>
                "+1"
            </button>
        </section>
    }
}
```

## 2. Cómo funciona una señal reactiva por dentro (en 30 líneas de Rust puro)

Entender el grafo de suscriptores quita toda la "magia" de Leptos / SolidJS:

```rust
struct Senal<T> {
    valor: T,
    suscriptores: Vec<Box<dyn FnMut(&T)>>,
}

impl<T> Senal<T> {
    fn nueva(inicial: T) -> Self {
        Self { valor: inicial, suscriptores: Vec::new() }
    }

    fn suscribir(&mut self, cb: impl FnMut(&T) + 'static) {
        self.suscriptores.push(Box::new(cb));
    }

    fn actualizar(&mut self, nuevo: T) {
        self.valor = nuevo;
        for cb in &mut self.suscriptores {
            cb(&self.valor);
        }
    }

    fn leer(&self) -> &T {
        &self.valor
    }
}

fn main() {
    use std::cell::RefCell;
    use std::rc::Rc;

    let renders = Rc::new(RefCell::new(Vec::new()));
    let r_clon = Rc::clone(&renders);

    let mut contador = Senal::nueva(0_i32);
    contador.suscribir(move |v| r_clon.borrow_mut().push(format!("DOM<-{v}")));

    contador.actualizar(1);
    contador.actualizar(2);

    assert_eq!(*contador.leer(), 2);
    assert_eq!(renders.borrow().as_slice(), &["DOM<-1", "DOM<-2"]);
    println!("Señal reactiva mínima verificada ✓");
}
```

> ==**💡 Regla práctica:** en Leptos, envuelve las expresiones dinámicas dentro de `view!` en un *closure* (`move || cuenta.get() * 2`). Si lees `.get()` fuera del *closure*, solo se evalúa una vez al montar y nunca reacciona a cambios futuros.==
