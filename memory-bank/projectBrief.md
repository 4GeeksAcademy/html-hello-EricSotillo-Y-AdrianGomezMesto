# Project Brief — Prototipo de tienda online

> Fuente de verdad del proyecto, para el equipo y para los agentes de IA.
> Cualquier cambio en este documento se hace en una PR propia y la aprueban los dos.
> Los campos `[POR DEFINIR]` se completan antes de empezar las vistas.

**Versión:** 0.1 (borrador) · **Equipo:** Eric Sotillo, Adrián Gómez Mesto

---

## 1. Contexto

Una marca de ropa con sede en Francia necesita un **prototipo visual y funcional** de su tienda online antes del desarrollo completo. Requisitos del cliente:

- **SEO bien trabajado:** estructura semántica, contenido indexable y buenas prácticas.
- **Diseño moderno** y consistente.
- **Responsive completo:** móvil, tablet y escritorio.

---

## 2. Marca

| Campo | Valor |
|---|---|
| Nombre | `[POR DEFINIR]` (inventado; ninguna marca real) |
| Tagline | `[POR DEFINIR]` |
| Posicionamiento | `[POR DEFINIR]` (por ejemplo: ropa urbana sostenible, gama media-alta) |
| Público objetivo | `[POR DEFINIR]` |
| Tono de los textos | `[POR DEFINIR]` (por ejemplo: cercano, elegante, directo) |
| Idioma del sitio | Español (`<html lang="es">`) |
| Moneda | Euro, con formato `49,90 €` |

---

## 3. Alcance: las 5 vistas

| Vista | Archivo | Responsable | Rama |
|---|---|---|---|
| 1. Home | `index.html` | Adrián | `feature/home` |
| 2. Catálogo | `catalogo.html` | Adrián | `feature/catalogo` |
| 3. Vista de producto | `producto.html` | Adrián | `feature/producto` |
| 4. Carrito | `carrito.html` | Eric | `feature/carrito` |
| 5. Checkout | `checkout.html` | Eric | `feature/checkout` |

Todas las vistas incluyen la **misma navbar y el mismo footer** (sección 6) y están enlazadas entre sí.

### 3.1 Home
- Hero que destaca productos especiales o campañas de la marca.
- Dos listados horizontales de cards de producto: **Nuevos lanzamientos** y **Más vendidos**.

### 3.2 Catálogo
- Barra de filtros antes del listado: **categoría** y **talla**.
- Rejilla de productos **4×5** (20 productos visibles).
- Cada card enlaza a `producto.html`. En el prototipo hay una sola vista de producto representativa.

### 3.3 Vista de producto
- Dos columnas:
  - Izquierda: foto del producto, ocupando aproximadamente la mitad del ancho.
  - Derecha: nombre, código de referencia (SKU), talla, precio, selector de cantidad y botón **"Añadir al carrito"**.
- Debajo, una descripción detallada: **materiales** y **uso recomendado** (escenarios donde usar la prenda).

### 3.4 Carrito
- Página completa, no un panel lateral.
- Listado de productos con **miniatura, precio unitario, cantidad y total por producto**.
- Cuadro de totales con **subtotal, impuestos, total** y botón **"Comprar"**, que lleva a `checkout.html`.
- **3 productos de ejemplo estáticos**, con tallas y cantidades distintas (al menos uno con cantidad mayor que 1).

### 3.5 Checkout
- Flujo en **3 pasos**: (1) Datos personales, (2) Dirección de entrega, (3) Pago con tarjeta.
- Detalle técnico en la sección 8.2.

---

## 4. Stack y restricciones

- **HTML semántico + Tailwind CSS v4.** Nada más.
- **Sin JavaScript** (a la espera de que el profesorado lo confirme). Sin React ni ningún otro framework.
- Tailwind se compila con su CLI (`npm run dev` / `npm run build`). **No se usa el CDN** de Tailwind, porque penaliza el rendimiento.
- `css/styles.css` es un archivo generado: **no se edita a mano**.
- La configuración del diseño vive en `src/input.css` (bloque `@theme`). No hay `tailwind.config.js`.

---

## 5. Lineamientos de diseño (comunes)

### 5.1 Tokens (se trasladan 1:1 a `@theme` en `src/input.css`)

| Token | Uso | Valor |
|---|---|---|
| `--color-brand-*` | Color principal (botones, enlaces, foco) | `[POR DEFINIR]` |
| `--color-accent-*` | Acento (etiquetas "Nuevo", ofertas) | `[POR DEFINIR]` |
| `--color-ink` | Texto principal | `[POR DEFINIR]` |
| `--color-surface` | Fondo | `[POR DEFINIR]` |
| `--color-error` | Errores de formulario | `[POR DEFINIR]` |
| `--font-display` | Títulos | `[POR DEFINIR]` |
| `--font-sans` | Texto | `[POR DEFINIR]` |

Reglas:
- **Contraste mínimo:** 4.5:1 en texto normal y 3:1 en texto grande, iconos y bordes de controles. Se comprueba antes de aprobar la paleta.
- Nada de colores sueltos (`text-[#333]`): siempre tokens.
- Como máximo 2 familias tipográficas, con `font-display: swap`.

### 5.2 Breakpoints

Mobile-first con los de Tailwind por defecto: `sm` 640 px · `md` 768 px · `lg` 1024 px · `xl` 1280 px.
Las vistas deben funcionar desde **320 px** de ancho sin scroll horizontal.

### 5.3 Componentes compartidos

Se definen una vez en `_plantilla.html` y se copian tal cual:
- Botón primario y botón secundario (zona clicable mínima de 44×44 px).
- Card de producto: imagen, nombre, precio y enlace.
- Campo de formulario: `<label>` visible, control, texto de ayuda y mensaje de error.
- Estilo de foco visible común (`focus-visible:`).

---

## 6. Navbar y footer (comunes en las 5 vistas)

**Navbar** (`<header>` + `<nav aria-label="Principal">`):
- Logo, que enlaza a `index.html`.
- Barra de búsqueda: `<form role="search" action="catalogo.html" method="get">` con un campo `name="q"` y su `<label>`.
- Menú de cuenta de usuario (enlaces de prototipo).
- Enlace al carrito con contador fijo: "Carrito (3)".
- En móvil, un menú desplegable sin JS (`<details>` / `<summary>`).

**Footer** (`<footer>`):
- **Categorías:** calzado, camisas, pantalones, accesorios.
- **Legal:** términos y condiciones, política de privacidad, sobre la marca, declaración de accesibilidad.
- **Contacto.**

**Regla:** la navbar y el footer se cambian primero en `_plantilla.html` y después en las 5 páginas, en una PR propia.

---

## 7. Catálogo de productos (datos compartidos)

Convención de SKU: `CATEGORÍA-NNN`, con CAL (calzado), CAM (camisas), PAN (pantalones) y ACC (accesorios).
Precios con **IVA incluido** (20 %). Imágenes en `img/products/<slug>.webp` y `<slug>-thumb.webp`.

| SKU | Nombre | Categoría | Precio | Tallas | Imagen (slug) | En carrito |
|---|---|---|---|---|---|---|
| `[POR DEFINIR]` | | | | | | |

Mínimo 20 productos para la rejilla del catálogo. **Los 3 productos del carrito salen de esta tabla**, con el mismo nombre, precio e imagen.

---

## 8. Contratos entre vistas

### 8.1 "Añadir al carrito" (producto → carrito)

Es un formulario HTML que navega al carrito:

```html
<form action="carrito.html" method="get">
  <input type="hidden" name="producto" value="CAM-001">
  <label for="talla">Talla</label>
  <select id="talla" name="talla" required>...</select>
  <label for="cantidad">Cantidad</label>
  <input id="cantidad" name="cantidad" type="number" min="1" max="10" value="1" required>
  <button type="submit">Añadir al carrito</button>
</form>
```

- Los nombres de los campos son fijos: `producto`, `talla` y `cantidad`.
- El carrito es estático: no lee esos datos (limitación aceptada del prototipo sin JS).

### 8.2 Checkout en 3 pasos (opción B)

- Una sola página `checkout.html` con **un único `<form>`** y 3 `<fieldset>` (con su `<legend>`): `#datos-personales`, `#direccion-entrega` y `#pago-tarjeta`.
- Solo se ve un paso cada vez, usando **CSS `:target`** (variante `target:` de Tailwind). "Siguiente" y "Atrás" son enlaces a los anclajes de los pasos. Los datos escritos se mantienen porque la página no se recarga.
- Sin `#` en la URL se ve el paso 1.
- Indicador de pasos con `<ol>`.
- Atributos `autocomplete` en todos los campos (WCAG 1.3.5).
- **Limitaciones conocidas (sin JS):** "Siguiente" no valida el paso actual, y si al pulsar "Pagar" falta un campo obligatorio de un paso oculto, el navegador bloquea el envío sin mostrar el error. Se documenta y se prueba en el plan `docs/plans/feature-checkout.md`.

---

## 9. Accesibilidad

**Objetivo: WCAG 2.2 nivel AA** y compatibilidad con lectores de pantalla (NVDA y VoiceOver). Cubre el marco europeo: European Accessibility Act (Directiva UE 2019/882, en vigor desde el 28/06/2025), la norma EN 301 549 y, en Francia, el RGAA.

Obligatorio en todas las vistas:
- `lang="es"`, un skip link "Saltar al contenido" y los landmarks `<header>`, `<nav>`, `<main>` y `<footer>`.
- Un único `<h1>` y encabezados sin saltos de nivel.
- Foco siempre visible y nunca tapado por elementos fijos (2.4.11).
- Zonas clicables de mínimo 24×24 px (2.5.8); recomendado 44×44 px.
- Todo usable solo con teclado.
- `alt` descriptivo en las imágenes informativas y `alt=""` en las decorativas.
- Formularios con `<label>` visible, errores en texto (no solo en color) y `autocomplete`.
- La información no depende solo del color. Las animaciones respetan `prefers-reduced-motion`.
- Primero HTML nativo; ARIA solo cuando el HTML no basta.

---

## 10. SEO y datos estructurados

- `<title>` y `<meta name="description">` únicos por página.
- Enlaces con texto descriptivo. URLs y nombres de archivo en kebab-case.
- `carrito.html` y `checkout.html` llevan `<meta name="robots" content="noindex">`.
- **Schema.org en JSON-LD:**

| Vista | Tipos |
|---|---|
| Home | `Organization`, `WebSite` |
| Catálogo | `BreadcrumbList` (opcional: `ItemList`) |
| Producto | `Product` + `Offer` (`priceCurrency: "EUR"`), `BreadcrumbList` |

---

## 11. Rendimiento

- **PageSpeed Insights ≥ 80** sobre la URL pública (objetivo: 90 o más).
- Imágenes en WebP o AVIF, del tamaño en que se muestran, con `width` y `height`.
- Imagen del hero con `fetchpriority="high"`; el resto con `loading="lazy"`.
- CSS minificado (`npm run build`) antes de cada merge a `develop`.

---

## 12. Convenciones

| Qué | Convención | Ejemplo |
|---|---|---|
| Archivos HTML e imágenes | kebab-case y minúsculas | `camisa-lino-blanca.webp` |
| `id` y `name` en HTML | kebab-case | `id="direccion-entrega"`, `name="codigo-postal"` |
| Ramas | `feature/<funcionalidad>` | `feature/carrito` |
| Commits | imperativo, un cambio lógico por commit | "Añadir rejilla y filtros al catálogo" |

---

## 13. Flujo de trabajo

Las reglas de trabajo (Git, Conventional Commits, pull requests, propiedad de archivos, "primero el plan" y skills) están en **`AGENTS.md`**, en la raíz del repositorio. Resumen:

- Todo parte de `develop`. Cada hito va en su rama (`feature/`, `fix/`, `docs/`, `chore/`), con PR hacia `develop`. Al terminar, PR de `develop` a `main`.
- Cada funcionalidad tiene un plan versionado en `docs/plans/` antes de implementarse.

---

## 14. Decisiones abiertas

| # | Decisión | Estado |
|---|---|---|
| 1 | ¿Se permite JavaScript? | Esperando la respuesta del profesorado. Mientras tanto, sin JS |
| 2 | Dónde se publica la URL pública | `[POR DEFINIR]` (GitHub Pages, Netlify o Vercel) |
| 3 | Nombre, posicionamiento y paleta de la marca | `[POR DEFINIR]` |

---

## Historial de cambios

| Versión | Fecha | Cambio |
|---|---|---|
| 0.1 | 2026-11-28 | Borrador inicial con estructura, contratos y lineamientos comunes |
