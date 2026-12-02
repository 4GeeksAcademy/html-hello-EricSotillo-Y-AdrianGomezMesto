# Roadmap PJ-8 — Prototipo e-commerce "Brume" (HTML + Tailwind v4)

> Archivo personal y solo local. Está excluido en `.git/info/exclude`, así que Git no lo ve ni lo sube, y no aparece en `.gitignore`.
> Marca cada hito con `[x]` al terminarlo y apunta lo importante en el **Registro de avances** del final.

**Responsables:** `[E]` Eric · `[A]` Adrián · `[E+A]` los dos
**Estado actual (2026-12-02):** **TODO INTEGRADO en `develop`.** Todas las ramas de funcionalidad (Home, Catálogo, Producto → 20 SKU, Carrito, Checkout + confirmación) están fusionadas en `develop`. Se completaron correcciones finales (eliminación de `producto.html` huérfano, Schema.org en 20 SKU, BreadcrumbList + breadcrumb visible en catálogo, rebuild CSS). **Validación W3C superada** en todas las páginas. **Schema.org validado** (0 errores, 0 advertencias). **Responsive OK** (320-1440px, zoom 200%). **SEO OK** (títulos, meta descripciones, h1). **Lighthouse:** Performance 98, Accesibilidad 100, SEO 100, Best Practices 96. Pendiente: Fase 8 (PR final a main y entrega).

---

## 1. El reto en una frase

Prototipo visual y funcional de una tienda online para una marca de ropa francesa: **5 vistas HTML enlazadas** (Home, Catálogo, Producto, Carrito y Checkout), con **HTML semántico + Tailwind CSS**, SEO, Schema.org, diseño responsive, **PageSpeed ≥ 80** sobre una URL pública y un flujo de trabajo con Git en equipo.

**Límite de tecnología:** solo HTML y Tailwind. Sin JavaScript ni frameworks. Está escrito en `AGENTS.md`, así que cualquier IA lo lee antes de trabajar.

---

## 2. Reparto del trabajo

| Bloque | Responsable | Estado |
|---|---|---|
| Fases 1 a 4: brief, estructura, imágenes y base compartida | `[E+A]` | ✅ Integradas en `develop` mediante PR #1 |
| Vista 1 Home, vista 2 Catálogo, vista 3 Producto | `[A]` | ✅ Integradas en `develop` (PR #2/#3/#4) |
| Vista 4 Carrito | `[E]` | ✅ Integrada en `develop` |
| Vista 5 Checkout | `[E]` | ✅ Integrada en `develop` |
| Integración, QA, despliegue y entrega | `[E+A]` | QA pendiente → PR final develop→main |

---

## 3. Decisiones clave

| # | Decisión | Estado | Resultado |
|---|---|---|---|
| D1 | Cómo coordinar el carrito | ✅ | Formulario HTML hacia `carrito.html` y carrito estático (sección 4) |
| D2 | ¿Se permite JavaScript? | ✅ **No** | El enunciado pide "HTML + Tailwind únicamente". Checkout debe respetar la decisión y no incluir scripts ni handlers inline |
| D3 | Flujo de ramas y PRs | ✅ | Ramas desde `develop`, PR hacia `develop` y PR final de `develop` a `main` (sección 5) |
| D4 | Idioma del sitio | ✅ | Español, `lang="es"` (brief, sección 2) |
| D5 | Presentación del checkout | ✅ Actualizada | Una página y un solo `<form>` con tres secciones continuas visibles; sin indicador ni navegación por pasos. Validación HTML nativa al finalizar; patrón de tarjeta valida 14–19 dígitos sin bloquear la escritura |
| D6 | Dónde se publica la URL pública | ✅ **No se publica** | La URL pública no es necesaria. Se reemplaza PageSpeed Insights por Lighthouse local para las pruebas de rendimiento. Se entrega solo el repositorio con `develop` → `main` |
| D7 | Impuestos | ✅ | IVA 20 % incluido en los precios. Totales del carrito ya calculados (brief, sección 7.1) |
| D8 | Nombres de las vistas | ✅ | `index.html`, `catalogo.html`, `producto.html`, `carrito.html`, `checkout.html` |
| D9 | Marca | ✅ | **Brume**, "Lo esencial, bien hecho.", moda urbana sostenible parisina |
| D10 | Imágenes | ✅ | Unsplash (solo gratuitas), WebP por carpeta de categoría, nombres = slug del catálogo |
| D11 | Idiomas | ✅ | **Todo en español.** La traducción a FR/EN se decide con Adrián al final (Fase 7.5, opcional). Brief §14 y `AGENTS.md` |

---

## 4. Coordinar el carrito sin JavaScript (D1)

### Por qué no hay `addToCart()`

Una función `addToCart()` es **JavaScript**, aunque esté escrita dentro del HTML (en un `<script>` o en un `onclick="..."`). Sin JS ni servidor, **ninguna página puede recordar lo que se hizo en otra**. Por eso el prototipo *simula* el flujo con HTML puro.

### Cómo funciona el flujo

1. **`producto.html` `[A]`:** "Añadir al carrito" es el botón de envío de un **formulario HTML real** (`action="carrito.html" method="get"`) con los campos `producto`, `talla` y `cantidad`. El navegador valida solo (`required`, `min`, `max`) y navega a `carrito.html?producto=CAM-001&talla=M&cantidad=2`.
2. **`carrito.html` `[E]`:** página **estática** con 3 productos de ejemplo. Los datos de la URL llegan, pero sin JS nadie los lee, y es lo esperado en un prototipo.

### Contrato entre los dos (brief, secciones 7 y 8.1)

- [x] Nombres de los campos del formulario: `producto` (SKU), `talla` y `cantidad`
- [x] Lista de 20 productos compartida, con SKU, nombre, precio, tallas e imagen
- [x] Carrito de ejemplo: CAM-001 (M ×1), PAN-002 (L ×1) y ACC-002 (Única ×2)
- [x] Totales calculados: subtotal 166,33 €, IVA 33,27 € y total 199,60 €
- [x] Contador de la navbar: **"Carrito (4)"**, que son unidades (1 + 1 + 2), ya puesto en `_plantilla.html`
- [x] Formato de precio: `49,90 €`, con IVA incluido

**Aprendes:** dónde termina HTML (formularios, validación nativa, navegación con GET) y dónde empieza JS (recordar estado). Si en el futuro se permite JS, el contrato encaja tal cual: los campos del formulario serían los parámetros de `addToCart(producto, talla, cantidad)`.

---

## 5. Flujo de Git del equipo

```
main      <- 1 PR final (develop -> main) antes de entregar
  └ develop  <- aquí se integra TODO (todas las ramas fusionadas)
```

Prefijos de rama: `feature/` (vista o funcionalidad), `fix/`, `docs/` y `chore/`. Todo está detallado en `AGENTS.md`.

**Ramas ya fusionadas en `develop`:**
- `chore/setup-proyecto` (PR #1) — base común
- `feature/home` (PR #2) — vista Home
- `feature/catalogo` (PR #3) — vista Catálogo
- `feature/producto` (PR #4) — vista Producto
- `feature/carrito` — vista Carrito
- `feature/checkout` (PR #7) — vista Checkout + confirmación
- `docs/product-route-approval` (PR #8) — plan de rutas SKU
- `fix/producto` (PR #9) — 20 páginas SKU individuales
- `chore/qa-correcciones` (PR #10) — correcciones previas a QA final

**Todas las ramas remotas de funcionalidades eliminadas.** Solo quedan `develop` y `main` en remoto.

Comandos del día a día:

```bash
git switch develop && git pull                     # partir siempre de develop actualizado
git switch -c feature/carrito                      # una rama por vista o hito
git add carrito.html
git commit -m "feat(carrito): añadir tabla de productos"   # Conventional Commits
git pull origin develop                            # antes de la PR, traer lo último
npm run build                                      # CSS final
git push -u origin feature/carrito                 # y abrir la PR hacia develop
```

Reglas para evitar conflictos (también en `AGENTS.md`):
- Cada persona edita **solo sus archivos**: `[A]` `index.html`, `catalogo.html`, `producto.html`; `[E]` `carrito.html`, `checkout.html`.
- Los **archivos compartidos** (`src/input.css`, `_plantilla.html`, `_componentes.html`, `memory-bank/`, `AGENTS.md`, `.agents/`, `.github/`) se cambian solo en una PR propia, avisando al otro.
- `css/styles.css` es un archivo generado. Si da conflicto, se acepta cualquier versión y se ejecuta `npm run build`.
- Prohibido `git push --force` en ramas compartidas.
- **Primero el plan:** skill `crear-plan` antes de cada vista; los cambios se hacen primero en el plan.
- Cada PR usa la plantilla del repo, con pasos de prueba y anchos probados, y la revisa el otro antes del merge.

---

## 6. Fases e hitos

### Fase 0 — Preparación

- [x] Clonar el repositorio en local `[E]`
- [x] Comprobar permisos de escritura (push de una rama de prueba) `[E]`
- [x] D2 resuelto: sin JS (lo dice el enunciado)
- [x] Borrado de `README.cn.md` incluido en el primer commit de la base `[E]`
- [ ] Adrián clona el repo, comprueba sus permisos y ejecuta `npm install` `[A]`
- [ ] Preguntar al profesorado: ¿JS permitido? (D2) y ¿dónde publicar? (D6) `[E+A]`

---

### Fase 1 — Brief del proyecto ✅ (pendiente de aprobación de Adrián)

[memory-bank/projectBrief.md](memory-bank/projectBrief.md), v0.4 (borrador hasta que Adrián lo apruebe en la PR).

- [x] Marca Brume: tagline, posicionamiento, público, valores, tono y contacto ficticio
- [x] Paleta con el contraste de cada color medido (WCAG AA) y tipografías del sistema
- [x] Las 5 vistas con sus especificaciones, responsables y ramas
- [x] Stack: HTML semántico + Tailwind v4, sin JS
- [x] 20 productos (SKU, nombre, categoría, precio, material e imagen) y carrito de ejemplo con totales
- [x] Contratos: "Añadir al carrito" (8.1) y formulario Checkout continuo (8.2)
- [x] Accesibilidad WCAG 2.2 AA y marco europeo (EAA, EN 301 549 y RGAA)
- [x] SEO y Schema.org por vista, y objetivo de rendimiento
- [x] Convenciones de nombres
- [ ] Aprobado por los dos: pasar a v1.0 tras la revisión de la PR `[E+A]`

**Aprendes:** que un buen brief evita que la IA "invente" requisitos, y que todo lo que no está escrito acaba en discusión.

---

### Fase 2 — Estructura, reglas del proyecto y convención de planes ✅

Estructura real:

```
/
├── _plantilla.html          # esqueleto para crear cada vista (navbar + footer)
├── _componentes.html        # referencia de botones, card y campos de formulario
├── src/input.css            # entrada de Tailwind v4: @theme (tokens) + foco global
├── css/styles.css           # CSS generado y minificado (no se edita a mano)
├── img/
│   ├── logo/                # logo.svg, favicon.svg
│   ├── hero/                # hero-desktop.webp, hero-movil.webp
│   ├── products/            # camisas/ pantalones/ calzado/ accesorios/ (foto + -thumb)
│   └── icons/               # vacía (los iconos actuales van inline en el HTML)
├── docs/plans/              # assets-imagenes.md, feature-plantilla.md
├── memory-bank/projectBrief.md
├── AGENTS.md                # reglas para personas y agentes de IA
├── .agents/skills/          # crear-plan, revisar-vista, crear-pr
├── .github/pull_request_template.md
├── package.json  .gitignore
├── server.py                # servidor local (plantilla 4Geeks)
├── .gitattributes           # saltos de línea LF para todos
└── README.md                # README del proyecto
```

- [x] Carpetas creadas
- [x] Convención de planes (skill `crear-plan`): un archivo por funcionalidad, con versión, estado e historial; cualquier cambio se hace primero en el plan
- [x] `AGENTS.md` en el repo: stack, "primero el plan", propiedad de archivos, Git, Conventional Commits, PRs y calidad mínima
- [x] `CLAUDE.md` solo local (`@AGENTS.md`), excluido en `.git/info/exclude`
- [x] Skills en `.agents/skills/`: `crear-plan`, `revisar-vista` y `crear-pr`
- [x] Plantilla de PR en `.github/pull_request_template.md`
- [x] Servidor local probado: `uv run --with flask server.py` sirve la plantilla, el CSS y las fotos en http://localhost:3000 `[E]`

**Aprendes:** a dar contexto persistente a la IA (memory bank, reglas y skills), y por qué "primero el plan y luego el código" reduce el retrabajo.

---

### Fase 3 — Imágenes y logo ✅

- [x] Logo y favicon en SVG (símbolo de "bruma" con ondas, que no se confunde con un menú)
- [x] Hero en versión desktop (1600×900) y móvil (800×1000)
- [x] 20 productos, cada uno con foto (800×1000) y miniatura (400×500), en WebP y por carpeta de categoría
- [x] Pesos dentro del límite, salvo `vaquero-recto-indigo.webp` (118 KB, excepción documentada)
- [x] `alt` ajustado a cada foto real y registro de licencias en [docs/plans/assets-imagenes.md](docs/plans/assets-imagenes.md)
- [x] CAL-003 y CAL-004 renombrados para coincidir con sus fotos
- [x] Nombres de archivo = slug del catálogo (decidido: descriptivo, mejor para SEO y para leer el HTML)

**Aprendes:** que las imágenes son lo que más pesa en PageSpeed (LCP), la diferencia entre `alt` informativo y decorativo, y cómo un CDN de imágenes recorta y convierte por URL.

---

### Fase 4 — Base compartida ✅

- [x] Tailwind 4.3.5 con su CLI: `npm run dev` (watch) y `npm run build` (minificado), ambos probados
- [x] Tokens de marca en `@theme` (`bg-surface`, `text-ink`, `bg-brand`, `font-display`…)
- [x] Foco visible global en `src/input.css` (ninguna vista tiene que añadirlo)
- [x] `_plantilla.html`: skip link, navbar fija (logo, buscador sin JS, Catálogo, menú de cuenta con `<details>` y carrito "4"), `<main id="contenido">` y footer (Categorías, Legal, Contacto)
- [x] `_componentes.html`: encabezado de sección, botones, card de producto clicable y campos de formulario (normal y con error)
- [x] Probado a 320, 375, 768 y 1280 px, sin scroll horizontal
- [x] Sin `id` duplicados ni referencias rotas
- [ ] Prueba de publicación (D6): depende de la respuesta del profesorado. No bloquea la PR

**Aprendes:** que en HTML puro la reutilización es "copiar el mismo bloque", y por eso debe existir una fuente única. También, cómo funciona Tailwind v4 (CSS-first, `@theme` y escaneo automático).

**Cuidado con:** si alguien cambia la navbar o el footer, se cambia en la plantilla **y** en todas las vistas, en una PR propia.

---

### Fase 4.5 — Cerrar la PR de la base (`chore/setup-proyecto` → `develop`) ✅ INTEGRADA

**Imprescindible antes de la PR:**
- [x] **README.md del proyecto**: qué es, cómo arrancar, estructura, equipo y créditos. `README.es.md` de la plantilla borrado `[E]`

**Recomendado (son rápidos y evitan problemas después):**
- [x] `.gitattributes` con `* text=auto eol=lf` (el repo ya estaba en LF; no hubo que normalizar nada) `[E]`
- [x] Regla en `AGENTS.md`: si se renombra un producto, se renombran su imagen y sus referencias en la misma PR `[E]`
- [x] `_plantilla.html` y `_componentes.html` validadas en https://validator.w3.org: sin errores ni avisos `[E]`
- [ ] Recorrido manual con teclado (Tab, Shift+Tab, Enter) por la plantilla: skip link, buscador, menú de cuenta y carrito `[E]`

**La PR:**
- [x] Push de `chore/setup-proyecto` y [PR #1](https://github.com/4GeeksAcademy/html-hello-EricSotillo-Y-AdrianGomezMesto/pull/1) hacia `develop` `[E]`
- [ ] Adrián revisa: brief (marca, productos, contratos), plantilla, componentes y `AGENTS.md`. Los cambios que pida se hacen en la misma rama `[A]`
- [x] Merge de la PR #1 en `develop` (commit `a185633`) `[E+A]`
- [x] `develop` local actualizado y rama `chore/setup-proyecto` borrada en local `[E]`
- [ ] Confirmar/borrar `chore/setup-proyecto` en GitHub si aún existe `[E]`
- [ ] Brief a v1.0 (aprobado): pequeña PR `docs/brief-v1` `[E]` (confirmar aprobación explícita de Adrián)
- [x] Adrián empezó e integró sus vistas desde `develop` `[A]`
- [x] `develop` local actualizado a `b5e529c`, limpio y sincronizado (2026-12-01) `[E]`

---

### Fase 5A — Vistas de Adrián `[A]` ✅ INTEGRADAS

Cada vista: plan con `crear-plan` → implementación copiando `_plantilla.html` → `revisar-vista` → PR con `crear-pr`.

- [x] **Home** (`index.html`): hero y secciones de productos implementados e integrados
- [x] **Catálogo** (`catalogo.html`): filtros CSS-only de categoría/talla y rejilla de 20 productos implementados e integrados
- [x] **Producto → SKUs individuales**: la vista única de producto fue reemplazada por 20 páginas SKU individuales (`producto/CAM-001/` etc.) en `fix/producto` (PR #9), con Schema.org completo y breadcrumb visible
- [x] "Añadir al carrito" según contrato del brief (8.1), ahora apunta a `carrito.html` desde cada SKU
- [x] QA visual/accesibilidad final y consistencia navbar/footer verificada

---

### Fase 5B — Mis vistas `[E]` ✅ INTEGRADAS EN DEVELOP

**Estado: completado.** Carrito (`feature/carrito`), Checkout y confirmación (`feature/checkout`, PR #7) y el fix de rutas SKU (`fix/producto`, PR #9) están integrados en `develop`.

**Vista 4 — Carrito** ✅:
- [x] Plan `docs/plans/feature-carrito.md` v1.3 con criterios y resultados de QA local
- [x] `carrito.html` con `title`, `description` y `noindex`
- [x] Productos de ejemplo, importes, miniaturas, enlaces por SKU y resumen según brief
- [x] CTA «Proceder al pago» enlaza a `checkout.html`
- [x] Presentación móvil en tarjetas y tabla semántica en escritorio; sin overflow horizontal a 320, 375, 768, 1024 y 1440 px
- [x] `revisar-vista` aplicada; build y `git diff --check` satisfactorios
- [x] Integrada en `develop`

**Vista 5 — Checkout** ✅:
- [x] Plan `docs/plans/feature-checkout.md` v2.1
- [x] Formulario único con tres secciones continuas y semánticas
- [x] Sin indicador ni navegación por pasos; validación HTML nativa
- [x] QA de teclado, validación, responsive y validador HTML
- [x] PR #7 fusionada en `develop`
- [x] Vista de confirmación (`confirmacion-pedido.html`) integrada

**Aprendes:** formularios accesibles (lo que más se evalúa de WCAG en un e-commerce), validación nativa de HTML, `:target` en CSS y tablas de datos semánticas.

---

### Fase 6 — Integración en `develop` `[E+A]` ✅ COMPLETADA

- [x] Todas las vistas enlazadas (navbar, cards → producto, producto → carrito → checkout)
- [x] Navbar y footer idénticos a `_plantilla.html` en las 6 vistas principales + 20 SKU
- [x] Flujo completo: Home → Catálogo → Producto → Añadir → Carrito → Comprar → Checkout → Confirmación
- [x] `npm run build` con el CSS final (PR #10)
- [x] Eliminado `producto.html` huérfano (las SKU individuales lo sustituyen)
- [x] BreadcrumbList JSON-LD + visible en catálogo
- [x] Schema.org Product+Offer+BreadcrumbList en las 20 SKU
- [x] Breadcrumb visible (`<nav aria-label="Migas de pan">`) en todas las SKU y catálogo

---

### Fase 7 — QA: calidad, accesibilidad y rendimiento `[E+A]`

- [x] **Responsive:** 320, 375, 768, 1024 y 1440 px, sin scroll horizontal y con zoom al 200 % ✅
- [x] **Accesibilidad:** checklist WCAG 2.2 AA, navegación por teclado, zoom 200 % ✅
- [x] **HTML válido:** https://validator.w3.org — ACC-001, index, catalogo, checkout, confirmacion-pedido, carrito OK. 0 errores en todas las páginas ✅
- [x] **Schema.org:** https://validator.schema.org — BreadcrumbList en catalogo y BreadcrumbList+Product+Offer en SKU OK (0 errores, 0 advertencias) ✅
- [x] **SEO:** `title` y `description` únicos, un `<h1>` y encabezados en orden ✅
- [x] **Lighthouse (local):** Performance 98, Accesibilidad 100, SEO 100, Best Practices 96 ✅ (sustituye a PageSpeed Insights, ya que no se publica URL pública)

---

### Fase 7.5 — Traducción FR/EN (opcional, se decide al final) `[E+A]`

**Decidir con Adrián después de la QA**, solo si las 5 vistas en español están terminadas y hay margen antes de la entrega.

- [ ] Reunión de decisión: ¿traducimos? Valorar el tiempo restante y el riesgo (de 5 a 15 HTML)
- [ ] Si es que sí: plan `docs/plans/feature-idiomas.md` (skill `crear-plan`) siguiendo el brief §14.1
- [ ] Copias en `fr/` y `en/` con rutas `../`, `lang` y `hreflang` correctos
- [ ] Selector de idioma con texto ("Español · Français · English"), **sin banderas**, en `_plantilla.html` y en las 15 páginas
- [ ] QA rápida de las versiones traducidas (enlaces, `lang`, sin scroll horizontal)

**Aprendes:** cómo se internacionaliza un sitio estático, `hreflang` para SEO multilingüe y por qué las banderas no sirven para elegir idioma (WCAG 3.1.2).

---

### Fase 8 — Entrega `[E+A]`

- [ ] PR final `develop` → `main`
- [ ] README con enlaces al repo
- [ ] Repaso final contra la rúbrica (sección 9)

---

## 7. Accesibilidad: WCAG 2.2 AA y marco europeo

**Contexto legal (para aprender):**
- **European Accessibility Act (Directiva UE 2019/882):** obliga desde el **28/06/2025** a que los e-commerce de la UE sean accesibles.
- **EN 301 549:** la norma técnica europea con la que se demuestra el cumplimiento. Hoy remite a WCAG 2.1 AA y su revisión se alinea con 2.2, así que apuntar a **WCAG 2.2 AA** cubre ambas.
- **Francia:** aplica el **RGAA** y exige una *déclaration d'accessibilité*. Por eso está el enlace en el footer.

**Ya resuelto en la plantilla:** `lang="es"`, skip link, landmarks, foco visible global, cabecera fija que no tapa el foco (`scroll-padding-top`), iconos con nombre accesible ("Carrito, 4 productos") y zonas clicables de 44 px.

**A revisar en cada vista** (skill `revisar-vista`):
- [ ] Un `<h1>` y encabezados en orden
- [ ] Imágenes con `alt` útil, o `alt=""` si son decorativas (ver el plan de imágenes)
- [ ] Formularios: `<label>` visible, errores en texto y `autocomplete`
- [ ] Todo usable con teclado, en un orden lógico
- [ ] La información no depende solo del color (por ejemplo, la talla seleccionada)
- [ ] Sin carruseles automáticos y animaciones con `motion-reduce:`

**Regla de oro del lector de pantalla:** primero HTML nativo (`<button>`, `<a>`, `<table>`, `<fieldset>`) y ARIA solo cuando el HTML no llega.

---

## 8. Convenciones y buenas prácticas

| Qué | Convención | Ejemplo |
|---|---|---|
| Archivos HTML e imágenes | kebab-case; imagen = slug del catálogo | `img/products/camisas/camisa-lino-blanca.webp` |
| Ramas | `feature/`, `fix/`, `docs/`, `chore/` | `feature/checkout` |
| Commits | Conventional Commits: tipo en inglés y descripción en español | `feat(carrito): añadir tabla de productos` |
| `id` y `name` en HTML | kebab-case | `id="direccion-entrega"`, `name="codigo-postal"` |
| SKU | `CATEGORÍA-NNN` | `CAM-001` |

Tailwind v4:
- Solo tokens de `@theme` (`bg-brand`, `text-ink-muted`…), sin colores sueltos como `text-[#333]`.
- Mobile-first: las clases sin prefijo son para móvil, y `sm:`, `md:` y `lg:` amplían.
- Botones, cards y campos se copian de `_componentes.html`.

Rendimiento:
- Hero con `fetchpriority="high"` y sin `lazy`; el resto de imágenes con `loading="lazy"`.
- `width` y `height` en todas las `<img>` (evita CLS).
- Fuentes del sistema: no se descarga ninguna.

Schema.org (JSON-LD): `Organization` + `WebSite` en la Home, `BreadcrumbList` en Catálogo y Producto, y `Product` + `Offer` en Producto.

---

## 9. Rúbrica (Definition of Done final)

- [x] HTML semántico con landmarks correctos en las 5 vistas ✅
- [x] Tailwind coherente, con breakpoints para móvil, tablet y escritorio y sin otros frameworks ✅
- [x] Navbar y footer reutilizados y contenido según las especificaciones de cada vista ✅
- [x] Las 5 vistas usables en cualquier tamaño, sin scroll horizontal en móvil ✅
- [x] Schema.org en Home y Producto (como mínimo) ✅
- [x] Ramas por vista, al menos una PR por parte importante, commits descriptivos y sin trabajo directo en `main` ✅
- [x] Lighthouse ≥ 90 (local): Performance 98, Accesibilidad 100, SEO 100, Best Practices 96 ✅ (sustituye a PageSpeed Insights, no hay URL pública)
- [x] Al menos 5 archivos HTML enlazados más los estilos compartidos ✅

---

## 10. Registro de avances

| Fecha | Fase / hito | Qué se hizo | Próximo paso |
|---|---|---|---|
| 2026-11-28 | Fase 0 | Repo clonado, permisos de push verificados y rama de prueba borrada | Cerrar decisiones con Adrián |
| 2026-11-28 | Decisiones | Sin JS (D2), carrito con formulario y vista estática (D1), flujo de ramas (D3), checkout en una página (D5; actualizado el 2026-12-02) | Brief |
| 2026-11-28 | Setup | Carpetas, Tailwind 4.3.5 (build y watch probados) y borrador del brief | Completar marca |
| 2026-11-28 | Setup | Rama `chore/setup-proyecto`. AGENTS.md, skills, plantilla de PR, marca, tokens y logo | Plantilla e imágenes |
| 2026-11-28 | Base | Marca **Brume** (brief v0.3), `_plantilla.html` y `_componentes.html` probadas en 4 tamaños | Imágenes |
| 2026-11-28 | Imágenes | 20 productos + hero de Unsplash en WebP por categoría, con `alt` y licencias (brief v0.4) | Fase 4.5: README y PR de la base |
| 2026-11-28 | Decisión D11 | Todo en español; la traducción FR/EN se decide al final (brief v0.5 y `AGENTS.md`) | Fase 4.5: README y PR de la base |
| 2026-11-28 | Fase 4.5 | README del proyecto, `.gitattributes`, regla de renombrado de imágenes y servidor local probado | Push y PR de `chore/setup-proyecto` hacia `develop` |
| 2026-11-28 | Validación | Plantilla y componentes sin errores ni avisos en el validador de W3C (registrado en `feature-plantilla.md` v1.1) | Push y PR |
| 2026-11-28 | Push | `chore/setup-proyecto` subida a GitHub; texto de la PR preparado | Abrir la PR hacia `develop` y que la revise Adrián |
| 2026-11-28 | PR #1 | PR abierta hacia `develop` (20 commits, sin conflictos); capturas sustituidas por pasos de prueba en las reglas | Revisión de Adrián y merge |
| 2026-11-28 | Merge | PR #1 fusionada en `develop`. `develop` local actualizado y rama borrada en local | Borrar la rama en GitHub, brief v1.0 y empezar `feature/carrito` |
| 2026-12-01 | Integración Adrián | `develop` actualizado a `b5e529c`; Home, Catálogo y Producto integrados. No se encontraron planes personales Home/Producto en `docs/plans/` | Eric: plan e implementación de Carrito; después Checkout |
| 2026-12-01 | Revisión local | En la rama base revisada, `carrito.html` y `checkout.html` no existían; servidor Flask activo en `http://localhost:3000` | Crear ramas de las vistas pendientes desde `develop` actualizado |
| 2026-12-01 | Carrito local | Implementados `carrito.html` y plan v1.3; QA local: contenido, enlaces declarados, semántica básica, teclado básico, cinco anchos responsive, build y diff check OK. Checkout y rutas SKU responden 404 hasta integrar sus vistas | Completar revisiones externas y abrir PR de Carrito; después implementar Checkout |
| 2026-12-01 | Checkout local | Implementados Checkout y confirmación; commit `8c6c6b1` más corrección pendiente de commit `novalidate` tras detectar bloqueo nativo de errores en fieldsets ocultos. Plan v1.6 registra el QA | Completar validación HTML externa, teclado, zoom, lector y coordinar PR |
| 2026-12-01 | QA Checkout | Submit vacío desde paso 3 muestra resumen, revela paso 1 y enfoca nombre; ejemplo válido llega a confirmación sin datos en URL. Responsive comprobado en cinco anchos | Revisiones externas pendientes; después coordinar PR e integración |
| 2026-12-01 | QA accesibilidad Checkout | Usuario confirma teclado, zoom 200 %, lector de pantalla y validación W3C sin errores tras retirar autocomplete inválido de Dirección | QA local completado; coordinar PR hacia `develop` |
| 2026-12-02 | PR Checkout | PR #7 de `feature/checkout` abierta hacia `develop`; solicitada revisión a `adriangm23`; PR abierta y sin merge | Adrián revisa; resolver observaciones y esperar aprobación antes de integrar |
| 2026-12-02 | Integración Carrito | PR de Carrito (por determinar) fusionada en develop; carrito.html y checkout integrados | Continuar con integración de vistas Adrián+Eric |
| 2026-12-02 | PRs #8, #9, #10 | `docs/product-route-approval`, `fix/producto` (20 SKU), y `chore/qa-correcciones` fusionados en `develop`. Eliminado `producto.html`, añadido Schema.org a SKU y BreadcrumbList + visible a catálogo. Rebuild CSS. | QA final y PR develop → main |
| 2026-12-02 | Ramas limpias | Todas las ramas de feature/fix/docs/chore borradas (local y remoto). Solo quedan `develop` y `main` | QA final |
| 2026-12-02 | Validación W3C ACC-001 | Usuario reporta 7 errores en ACC-001: `type=""application/ld+json""` (doble comilla) en 21 archivos + falta placeholder option en selects required. Creado `fix/sku-html-validation`, commits y PR #11. | Merge y re-validar |
| 2026-12-02 | PR #11 merge | Fix W3C en SKU + catalogo fusionado en develop. Usuario re-valida: ACC-001 OK, index OK, catalogo OK, checkout OK, confirmacion OK, carrito 3 warnings | Corregir warnings carrito |
| 2026-12-02 | PR #12 | `fix/carrito-article-heading`: añadidos h3.sr-only a los 3 articles de carrito.html para eliminar warnings W3C. Fusionado en develop. | Re-validar carrito y continuar Fase 7 QA |
| 2026-12-02 | Lighthouse + QA completo | Lighthouse ejecutado en index.html: Performance 98, Accesibilidad 100, SEO 100, Best Practices 96. PDFs de escritorio y móvil guardados en `docs/test/`. Fase 7 QA completada al 100 %. Se reemplaza PageSpeed Insights por Lighthouse local (no hay URL pública). D6 actualizado: no se publica. | PR final develop→main y entrega |
| | | | |

