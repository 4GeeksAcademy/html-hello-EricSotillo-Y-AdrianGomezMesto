# Project Brief — Prototipo de tienda online

> Fuente de verdad del proyecto, para el equipo y para los agentes de IA.
> Cualquier cambio en este documento se hace en una PR propia y la aprueban los dos.
> Los campos `[POR DEFINIR]` se completan antes de empezar las vistas.

**Versión:** 0.5 (borrador) · **Equipo:** Eric Sotillo, Adrián Gómez Mesto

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
| Nombre | **Brume** (marca ficticia) |
| Tagline | "Lo esencial, bien hecho." |
| Posicionamiento | Moda urbana sostenible de inspiración parisina, gama media-alta. Básicos atemporales en materiales naturales (lino, algodón orgánico, lana merino, piel de curtido vegetal) con producción europea |
| Público objetivo | Personas de 25 a 40 años, urbanas, que compran menos pero mejor y valoran la calidad y el origen de lo que visten |
| Valores | Calidad duradera, transparencia de materiales y diseño sin estridencias |
| Tono de los textos | Sereno, elegante y cercano. Frases cortas, sin tecnicismos ni exclamaciones |
| Idioma del sitio | **Solo español** (`<html lang="es">`). Sin selector de idioma durante el desarrollo. La traducción a francés e inglés es una mejora opcional que se decide al final (decisión 5 de la sección 14) |
| Moneda | Euro, con formato `49,90 €` |
| Contacto (ficticio) | `hola@brume.example` · +33 1 00 00 00 00 · París, Francia |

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
- Cada card enlaza a la ruta individual definida en el contrato de la sección 8.3. En el prototipo, cada SKU tendrá su propio `index.html` estático bajo `producto/<SKU>/`, compartiendo el diseño de la vista de producto.

### 3.3 Vista de producto
- Cada producto se sirve bajo una URL estable con formato `/producto/<SKU>/` (por ejemplo, `/producto/PAN-002/`). Para hosting estático, la ruta corresponde a `producto/<SKU>/index.html`; no se interpretan parámetros de consulta para cambiar el producto.
- Las fichas comparten la misma estructura y diseño, pero contienen datos específicos del SKU (nombre, imágenes, precio, talla, material, descripción y datos SEO).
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

| Token | Clase de ejemplo | Uso | Valor | Contraste (fondo `surface` / `surface-raised`) |
|---|---|---|---|---|
| `--color-surface` | `bg-surface` | Fondo general (crema) | `#F7F4EF` | — |
| `--color-surface-raised` | `bg-surface-raised` | Cards, formularios y resumen del carrito | `#FFFFFF` | — |
| `--color-ink` | `text-ink` | Texto principal | `#1F1D1B` | 15.3 / 16.8 |
| `--color-ink-muted` | `text-ink-muted` | Texto secundario (SKU, ayudas) | `#5C5752` | 6.5 / 7.1 |
| `--color-line` | `border-line` | Bordes de campos y separadores | `#8A847D` | 3.4 / 3.7 (mínimo de controles: 3:1) |
| `--color-brand` | `bg-brand`, `text-brand` | Color principal (verde bosque): botones, enlaces y foco | `#2F4A3A` | 8.9 / 9.7 |
| `--color-brand-strong` | `hover:bg-brand-strong` | Hover y activo del color principal | `#22362A` | 11.8 / 12.9 |
| `--color-accent` | `text-accent` | Acento (terracota): etiquetas "Nuevo" y destacados | `#A8532D` | 4.9 / 5.3 |
| `--color-error` | `text-error` | Errores de formulario | `#B42318` | 6.0 / 6.6 |
| `--color-success` | `text-success` | Confirmaciones | `#2E6B3F` | 5.8 / 6.4 |
| `--font-display` | `font-display` | Títulos | `ui-serif, Georgia, "Times New Roman", serif` | — |
| `--font-sans` | `font-sans` | Texto | `system-ui, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif` | — |

El texto blanco sobre `brand` (9.7:1) y sobre `accent` (5.3:1) también cumple.

Reglas:
- **Contraste mínimo:** 4.5:1 en texto normal y 3:1 en texto grande, iconos y bordes de controles. Toda la paleta está comprobada.
- Nada de colores sueltos (`text-[#333]`): siempre tokens.
- **Fuentes del sistema:** no se descarga ninguna fuente, lo que mejora PageSpeed. La serif da el tono editorial a los títulos.

### 5.2 Breakpoints

Mobile-first con los de Tailwind por defecto: `sm` 640 px · `md` 768 px · `lg` 1024 px · `xl` 1280 px.
Las vistas deben funcionar desde **320 px** de ancho sin scroll horizontal.

### 5.3 Componentes compartidos

Se definen una vez en `_componentes.html` (página de referencia) y se copian tal cual. La navbar y el footer están en `_plantilla.html`:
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
- Enlace al carrito con contador fijo: "Carrito (4)" (las unidades del carrito de ejemplo, sección 7.1). El nombre accesible es completo: "Carrito, 4 productos".
- En móvil, un menú desplegable sin JS (`<details>` / `<summary>`).

**Footer** (`<footer>`):
- **Categorías:** calzado, camisas, pantalones, accesorios.
- **Legal:** términos y condiciones, política de privacidad, sobre la marca, declaración de accesibilidad.
- **Contacto.**

**Regla:** la navbar y el footer se cambian primero en `_plantilla.html` y después en las 5 páginas, en una PR propia.

---

## 7. Catálogo de productos (datos compartidos)

Convención de SKU: `CATEGORÍA-NNN`, con CAL (calzado), CAM (camisas), PAN (pantalones) y ACC (accesorios).
Precios con **IVA incluido** (20 %). Imágenes en `img/products/<categoría>/<slug>.webp` y `<slug>-thumb.webp`, con las carpetas `camisas`, `pantalones`, `calzado` y `accesorios`.

Tallas: ropa `XS S M L XL`; calzado `36` a `45`; accesorios `Única`.

| SKU | Nombre | Categoría | Precio | Material | Imagen (slug) |
|---|---|---|---|---|---|
| CAM-001 | Camisa de lino blanca | Camisas | 59,90 € | Lino europeo | `camisa-lino-blanca` |
| CAM-002 | Camisa Oxford azul cielo | Camisas | 54,90 € | Algodón orgánico | `camisa-oxford-azul` |
| CAM-003 | Sobrecamisa de pana caramelo | Camisas | 79,90 € | Pana de algodón orgánico | `sobrecamisa-pana-caramelo` |
| CAM-004 | Camiseta básica cruda | Camisas | 29,90 € | Algodón orgánico | `camiseta-basica-cruda` |
| CAM-005 | Camisa de popelín a rayas | Camisas | 49,90 € | Popelín de algodón | `camisa-popelin-rayas` |
| PAN-001 | Pantalón chino arena | Pantalones | 64,90 € | Sarga de algodón | `pantalon-chino-arena` |
| PAN-002 | Vaquero recto índigo | Pantalones | 79,90 € | Denim orgánico | `vaquero-recto-indigo` |
| PAN-003 | Pantalón de lino oliva | Pantalones | 69,90 € | Lino europeo | `pantalon-lino-oliva` |
| PAN-004 | Pantalón de pinzas antracita | Pantalones | 74,90 € | Lana y algodón | `pantalon-pinzas-antracita` |
| PAN-005 | Jogger de punto negro | Pantalones | 49,90 € | Felpa de algodón orgánico | `jogger-punto-negro` |
| CAL-001 | Zapatillas de piel blancas | Calzado | 99,90 € | Piel de curtido vegetal | `zapatillas-piel-blancas` |
| CAL-002 | Mocasines de ante marrón | Calzado | 119,90 € | Ante | `mocasines-ante-marron` |
| CAL-003 | Botines Chelsea marrones | Calzado | 139,90 € | Piel de curtido vegetal | `botines-chelsea-marrones` |
| CAL-004 | Alpargatas de lona mostaza | Calzado | 39,90 € | Lona y yute | `alpargatas-lona-mostaza` |
| CAL-005 | Zapatillas de lona verde | Calzado | 69,90 € | Lona de algodón | `zapatillas-lona-verde` |
| ACC-001 | Bolso tote de lona | Accesorios | 34,90 € | Lona de algodón | `bolso-tote-lona` |
| ACC-002 | Gorro de lana merino gris | Accesorios | 29,90 € | Lana merino | `gorro-merino-gris` |
| ACC-003 | Cinturón de piel marrón | Accesorios | 39,90 € | Piel de curtido vegetal | `cinturon-piel-marron` |
| ACC-004 | Bufanda de cachemira camel | Accesorios | 89,90 € | Cachemira | `bufanda-cachemira-camel` |
| ACC-005 | Gafas de sol carey | Accesorios | 79,90 € | Acetato | `gafas-sol-carey` |

### 7.1 Carrito de ejemplo (fijo)

| Producto | Talla | Precio unitario | Cantidad | Total |
|---|---|---|---|---|
| CAM-001 Camisa de lino blanca | M | 59,90 € | 1 | 59,90 € |
| PAN-002 Vaquero recto índigo | L | 79,90 € | 1 | 79,90 € |
| ACC-002 Gorro de lana merino gris | Única | 29,90 € | 2 | 59,80 € |

| Resumen | Importe |
|---|---|
| Subtotal (sin IVA) | 166,33 € |
| IVA (20 %) | 33,27 € |
| **Total** | **199,60 €** |

Cálculo: los precios incluyen IVA, así que IVA = 199,60 × 20 / 120 = 33,27 € y subtotal = 199,60 − 33,27 = 166,33 €.
El contador de la navbar muestra **"Carrito (4)"**: es el número de unidades (1 + 1 + 2).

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

### 8.3 Rutas de detalle de producto
- Cada SKU tiene una ruta canónica `/producto/<SKU>/`, usando el SKU del catálogo (p. ej., `/producto/CAM-001/`, `/producto/PAN-002/`, `/producto/ACC-002/`).
- En el prototipo estático, cada ruta se materializa como `producto/<SKU>/index.html`. No se usa `producto.html?producto=<SKU>`: HTML estático no cambia sus datos según query string y el proyecto no permite JavaScript.
- Todos los enlaces de Home, Catálogo y Carrito deben apuntar a la ruta del SKU mostrado.
- Cada página mantiene la plantilla común, pero expone contenido real del SKU enlazado; no se permite que todas las rutas muestren CAM-001.
- Esta convención es para el prototipo estático. Una futura migración a CMS/backend puede resolver las mismas URLs mediante una plantilla dinámica, sin cambiar los enlaces públicos.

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
| 3 | Nombre, posicionamiento y paleta de la marca | ✅ Brume (secciones 2 y 5) |
| 4 | Origen de las imágenes | ✅ Unsplash (gratuitas). Archivos, `alt` y licencias en `docs/plans/assets-imagenes.md` |
| 5 | Traducción a francés e inglés | ✅ **Todo el desarrollo en español.** Al terminar la QA, Eric y Adrián deciden si se añade como mejora opcional antes de la entrega |

### 14.1 Si se aprueba la traducción (referencia para entonces)

- El español sigue en la raíz; las traducciones van en `fr/` y `en/`, con las mismas 5 páginas y rutas `../` hacia `css/` e `img/`.
- Selector en la navbar con **texto, no banderas** (las banderas representan países, no idiomas): `<a href="fr/index.html" lang="fr" hreflang="fr">Français</a>`.
- Cada página indica sus versiones con `<link rel="alternate" hreflang="…">` y lleva el `lang` de su idioma.
- Antes de traducir se crea el plan `docs/plans/feature-idiomas.md`.

---

## Historial de cambios

| Versión | Fecha | Cambio |
|---|---|---|
| 0.1 | 2026-11-28 | Borrador inicial con estructura, contratos y lineamientos comunes |
| 0.2 | 2026-11-28 | Marca Atelier Brume, tokens con contraste verificado, 20 productos y carrito de ejemplo |
| 0.3 | 2026-11-28 | Marca renombrada a Brume; imágenes de producto organizadas por carpeta de categoría |
| 0.4 | 2026-11-28 | CAL-003 y CAL-004 renombrados para coincidir con sus fotos |
| 0.5 | 2026-11-28 | Decisión de idioma: desarrollo solo en español; la traducción a FR/EN se decide al final |
| 0.6 | 2026-12-01 | Definir rutas canónicas `/producto/<SKU>/` y materialización estática por SKU; sustituir la vista representativa en los enlaces de producto |
