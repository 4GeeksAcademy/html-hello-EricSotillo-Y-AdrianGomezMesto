# Brume — Prototipo de tienda online

Prototipo visual y funcional de la tienda online de **Brume**, una marca ficticia de moda urbana sostenible con sede en París ("Lo esencial, bien hecho.").

5 vistas enlazadas (Home, Catálogo, Producto, Carrito y Checkout) con **HTML semántico y Tailwind CSS v4**, sin JavaScript, accesible (WCAG 2.2 AA) y responsive.

**Estado:** ✅ Finalizado. Todo integrado en `develop`. QA superado — HTML válido (W3C 0 errores), Schema.org validado, responsive, Lighthouse Performance 98, Accesibilidad 100, SEO 100, Best Practices 96.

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
| `index.html`, `catalogo.html`, `carrito.html`, `checkout.html`, `confirmacion-pedido.html` | Las 5 vistas + página de confirmación |
| `producto/<sku>/index.html` | 20 páginas de producto (SKU) con Schema.org Product+Offer+BreadcrumbList |
| `_plantilla.html` | Esqueleto para crear cada vista, con la navbar y el footer comunes |
| `_componentes.html` | Referencia de botones, card de producto y campos de formulario |
| `src/input.css` | Entrada de Tailwind: tokens de marca (`@theme`) y foco global |
| `css/styles.css` | CSS generado (no se edita a mano) |
| `img/` | Logo, hero y productos (`img/products/<categoría>/`) |
| `docs/test/` | Resultados de Lighthouse (desktop y mobile) |
| `memory-bank/projectBrief.md` | Brief: marca, alcance, productos y contratos entre vistas |
| `docs/plans/` | Planes versionados de cada funcionalidad |

## Cómo trabajamos

Las reglas del equipo (Git, Conventional Commits, pull requests, "primero el plan" y calidad mínima de cada vista) están en [AGENTS.md](AGENTS.md). Las siguen tanto las personas como los agentes de IA.

## Equipo

| Persona | Vistas |
|---|---|
| Adrián Gómez Mesto | Home, Catálogo, Producto |
| Eric Sotillo | Carrito, Checkout, Confirmación |

## QA / Lighthouse

| Categoría | Score |
|---|---|
| **Performance** | 98/100 🟢 |
| **Accessibility** | 100/100 🟢 |
| **Best Practices** | 96/100 🟢 |
| **SEO** | 100/100 🟢 |

Resultados completos en [`docs/test/`](docs/test/).

## Créditos

- Fotografías de [Unsplash](https://unsplash.com), bajo la [Licencia Unsplash](https://unsplash.com/license). Autoría de cada foto en [docs/plans/assets-imagenes.md](docs/plans/assets-imagenes.md).
- Basado en la plantilla [html-hello](https://github.com/4GeeksAcademy/html-hello) de 4Geeks Academy (`server.py`).
