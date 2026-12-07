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
    A[Repositorio de notas] --> B[Tema 1]
    A --> C[Tema 2]

    B --> S1[Sección A]
    B --> S2[Sección B]

    S1 --> R[Recursos md]
    R --> RA[Recurso A.md]
    R --> RB[Recurso B.md]
    S1 --> G[grafico.excalidraw]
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
