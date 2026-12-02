# Brume — Prototipo de tienda online

Prototipo visual y funcional de la tienda online de **Brume**, una marca ficticia de moda urbana sostenible con sede en París ("Lo esencial, bien hecho.").

5 vistas enlazadas (Home, Catálogo, Producto, Carrito y Checkout) con **HTML semántico y Tailwind CSS v4**, sin JavaScript, accesible (WCAG 2.2 AA) y responsive.

**Estado:** en desarrollo; Checkout está en revisión (PR #7) y Carrito está implementado en una rama pendiente de PR · **URL pública:** pendiente

## Arrancar el proyecto

Requisitos: [Node.js](https://nodejs.org) 20 o superior.

```bash
npm install        # una vez, tras clonar
npm run dev        # recompila css/styles.css al guardar
npm run build      # CSS final minificado (antes de cada commit con cambios de estilo)
```

Para ver las páginas, en otra terminal:

```bash
uv run --with flask server.py      # o: pip install flask && python server.py
```

Y abre http://localhost:3000. Sirve cualquier servidor estático, por ejemplo Live Server de VS Code.

## Estructura

| Ruta | Contenido |
|---|---|
| `index.html`, `catalogo.html`, `producto.html`, `carrito.html`, `checkout.html` | Las 5 vistas; Carrito y Checkout están pendientes de integrar en `develop` |
| `_plantilla.html` | Esqueleto para crear cada vista, con la navbar y el footer comunes |
| `_componentes.html` | Referencia de botones, card de producto y campos de formulario |
| `src/input.css` | Entrada de Tailwind: tokens de marca (`@theme`) y foco global |
| `css/styles.css` | CSS generado (no se edita a mano) |
| `img/` | Logo, hero y productos (`img/products/<categoría>/`) |
| `memory-bank/projectBrief.md` | Brief: marca, alcance, productos y contratos entre vistas |
| `docs/plans/` | Planes versionados de cada funcionalidad |

## Cómo trabajamos

Las reglas del equipo (Git, Conventional Commits, pull requests, "primero el plan" y calidad mínima de cada vista) están en [AGENTS.md](AGENTS.md). Las siguen tanto las personas como los agentes de IA.

## Equipo

| Persona | Vistas |
|---|---|
| Adrián Gómez Mesto | Home, Catálogo, Producto |
| Eric Sotillo | Carrito, Checkout |

## Créditos

- Fotografías de [Unsplash](https://unsplash.com), bajo la [Licencia Unsplash](https://unsplash.com/license). Autoría de cada foto en [docs/plans/assets-imagenes.md](docs/plans/assets-imagenes.md).
- Basado en la plantilla [html-hello](https://github.com/4GeeksAcademy/html-hello) de 4Geeks Academy (`server.py`).
