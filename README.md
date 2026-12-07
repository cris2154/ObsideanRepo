# 📚 Mis Notas de Aprendizaje

Aquí vas a encontrar las **notas que voy tomando** a lo largo de mis repasos y de mi **aprendizaje autodidacta**.

Todo está organizado en **temas**, cada tema en **secciones**, y cada sección en **subcarpetas**.
Las notas combinan:

- ✍️ **Texto** en Markdown (`.md`)
- 🎨 **Dibujos y gráficos** hechos en Excalidraw (`.excalidraw`)
- 📊 **Diagramas** con Mermaid, directo dentro de las notas

---

## ¿Cómo está organizado?

```mermaid
flowchart TD
    A@{ shape: cyl, label: "Repositorio de notas" }
    B@{ shape: st-rect, label: "Tema 1" }
    C@{ shape: st-rect, label: "Tema 2" }
    S1@{ shape: fr-rect, label: "Sección A" }
    S2@{ shape: fr-rect, label: "Sección B" }
    R@{ shape: docs, label: "Recursos md" }
    RA@{ shape: doc, label: "Recurso A.md" }
    RB@{ shape: doc, label: "Recurso B.md" }
    G@{ shape: notch-rect, label: "grafico.excalidraw" }

    A --> B & C
    B --> S1 & S2
    S1 --> R & G
    R --> RA & RB

    classDef repo fill:#1e3a5f,stroke:#0f1f33,color:#fff
    classDef tema fill:#2e7d32,stroke:#1b4d1e,color:#fff
    classDef seccion fill:#f9a825,stroke:#a86f00,color:#000
    classDef recurso fill:#e3f2fd,stroke:#1e88e5,color:#000
    classDef dibujo fill:#fce4ec,stroke:#d81b60,color:#000

    class A repo
    class B,C tema
    class S1,S2 seccion
    class R,RA,RB recurso
    class G dibujo
```

Ejemplo de carpetas:

```
Repositorio/
├── Tema 1/
│   ├── Sección A/
│   │   ├── Recursos md/
│   │   │   ├── Recurso A.md
│   │   │   └── Recurso B.md
│   │   └── grafico.excalidraw
│   └── Sección B/
└── README.md
```

---

## 🔄 ¿Cómo tomo las notas?

```mermaid
flowchart LR
    A[📖 Estudio un tema] --> B[✍️ Escribo la nota]
    B --> C[🎨 Dibujo en Excalidraw]
    C --> D[📊 Agrego diagramas Mermaid]
    D --> E[🔁 Repaso]
    E --> A
```

---

## 🧭 Tipos de contenido

```mermaid
mindmap
  root((Notas))
    Texto
      Resúmenes
      Conceptos clave
    Gráficos
      Excalidraw
      Dibujos a mano
    Diagramas
      Flujos
      Mapas mentales
```

---

## 🛠️ ¿Cómo verlas?

1. Abre la carpeta con **[Obsidian](https://obsidian.md)**.
2. Instala el plugin **Excalidraw** para ver y editar los dibujos.
3. Los diagramas **Mermaid** se ven solos en Obsidian y en GitHub.

---

> 💡 Estas notas son personales y están en constante cambio: se van completando a medida que aprendo.
