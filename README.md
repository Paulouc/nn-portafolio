# NN — Diseño y fabricación 3D asistidos por IA

**Proyecto personal de Paulo Sánchez · Prototipo funcional en beta privada**

NN permite partir de una idea o una referencia visual, definir las medidas de un objeto y revisar su modelo 3D antes de solicitar fabricación. El proyecto integra la experiencia del cliente y la gestión del taller.

![Vista del estudio 3D de NN con un organizador modular](capturas/visor-3d.png)

## Qué desarrollé

- **Producto y documentación:** flujos de usuario, especificaciones de producto y fabricación, decisiones de arquitectura y guías de pruebas.
- **Diseño híbrido:** editores CAD de llaveros y bandejas para medidas precisas; reconstrucción con Meshy a partir de una imagen aprobada.
- **Validación y operación:** visor interactivo, revisión geométrica mediante herramientas locales y MCP, cotización y tablero Kanban de fabricación.
- **Integraciones:** inicio de sesión con Google y Mercado Pago Orders en entorno de prueba, con notificaciones firmadas y control de duplicados.

## Arquitectura

```mermaid
flowchart LR
    A[Idea o referencia] --> B[Ficha y aprobación]
    B --> C[CAD local]
    B --> D[Reconstrucción con Meshy]
    C --> E[Visor y revisión geométrica]
    D --> E
    E --> F[Pedido de prueba y gestión de taller]
```

| Capa | Tecnologías |
| --- | --- |
| Interfaz y visualización | Next.js, React, TypeScript, Three.js |
| API y datos | Python, FastAPI, SQLAlchemy, SQLite |
| IA y geometría | Gemini, Qwen en Replicate, Meshy, Trimesh, Shapely, MCP |
| Infraestructura y pruebas | Docker Compose, Caddy, pytest |

## Capturas

| Editor paramétrico | Gestión del taller |
| --- | --- |
| ![Editor de organizadores con medidas y diez módulos](capturas/editor-organizador.png) | ![Kanban de fabricación con pedidos de demostración](capturas/kanban-taller.png) |

El tablero usa datos de demostración. La aprobación visual de un diseño y la validación para fabricación son etapas distintas.

**[Descargar el caso de estudio en HTML](NN-Portafolio.html)** y abrirlo en el navegador para consultar capturas ampliables, arquitectura y texto para CV. El resumen también está disponible en [formato de texto](Texto-CV-NN.txt).
