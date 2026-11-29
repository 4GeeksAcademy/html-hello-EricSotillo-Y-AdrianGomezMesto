# Plan: Vista de producto

**Versión:** 1.1 · **Estado:** en curso

## Problema y enfoque

Crear la vista de producto (`producto.html`) de Brume con un **diseño en dos columnas** (imagen a la izquierda, información a la derecha) que presenta la información principal del producto, un selector de cantidad y un botón "Añadir al carrito". Debajo, una sección de descripción detallada con materiales y uso recomendado.

**Requisitos clave:**
- Diseño responsive: 2 columnas en desktop, 1 en mobile.
- Navbar y footer idénticos a `_plantilla.html`.
- Formulario "Añadir al carrito" que navega a `carrito.html` con parámetros `producto`, `talla` y `cantidad`.
- SEO: metadatos únicos y breadcrumb visible. Se omite JSON-LD porque requiere `<script>`, prohibido por las reglas del proyecto.
- Accesibilidad WCAG 2.2 AA: foco visible, labels explícitos, zona clicable mínima 44×24 px.
- Tailwind CSS v4 sin valores arbitrarios, solo tokens.
- Mobile-first (sin scroll horizontal desde 320 px).

## Tareas

1. **Crear estructura base de `producto.html`**
   - Copiar navbar y footer de `_plantilla.html`.
   - Crear `<main>` con breadcrumb visible.
   - Usar 2 `<section>` para: (1) imagen + info, (2) descripción.
   - Aplicar responsive: `grid grid-cols-1 md:grid-cols-2 gap-8` o similar.

2. **Columna izquierda: imagen del producto**
   - Usar `img/products/camisas/camisa-lino-blanca.webp` como ejemplo (CAM-001).
   - Atributos obligatorios: `width`, `height`, `alt`, `loading="lazy"`.
   - Contenedor con aspecto 4:5 (proporciones de ropa).
   - En mobile: ancho 100 %; en desktop: ancho ≈ 50 % del contenedor.

3. **Columna derecha: información del producto**
   - `<h1>`: "Camisa de lino blanca" (único h1 de la página).
   - SKU/Código: "CAM-001" (texto más pequeño, `text-ink-muted`).
   - Selector de talla: `<fieldset>` + `<legend>` + radio buttons o `<select>`. Opciones: XS, S, M, L, XL.
   - Selector de cantidad: `<input type="number" min="1" max="10" value="1" required>`.
   - Precio: "59,90 €" (destacado, `font-display` o similar).
   - Botón "Añadir al carrito": `<form action="carrito.html" method="get">` con campos ocultos `producto="CAM-001"` y visibles `talla` y `cantidad`.
   - Contraste mínimo 4.5:1; labels visible y `for=""`.

4. **Sección de descripción**
   - Encabezado `<h2>`: "Descripción" o "Detalles del producto".
   - Subsecciones:
     - **Materiales:** Lino europeo (100 %).
     - **Uso recomendado:** Veranos frescos, oficina casual, paseos en la ciudad.
   - Usar `<dl>` (definition list) o `<section>` con `<h3>` para cada subsección.

5. **SEO y metadatos**
   - `<title>`: "Camisa de lino blanca | Brume"
   - `<meta name="description">`: "Camisa de lino europeo, cómoda y versátil. 59,90 €. Materiales naturales, hecha en Europa."
   - No añadir JSON-LD: su implementación requiere `<script>`, prohibido por `AGENTS.md`; usar breadcrumb visible.

6. **Accesibilidad**
   - Skip link "Saltar al contenido".
   - Único `<h1>`.
   - Foco visible en botones y formularios.
   - Labels visibles y asociados con `for=""` en talla y cantidad.
   - `alt` descriptivo en la imagen del producto.
   - Atributos `autocomplete` en el selector de talla (si es `<input>`).
   - Atributos `type`, `name`, `id` correctos.

7. **Validación y compilación**
   - Ejecutar `npm run build` y verificar que la compilación pase sin errores.
   - Revisar con la skill `revisar-vista` (semántica, accesibilidad, responsive, SEO, Tailwind, rendimiento).
   - No realizar prueba visual en navegador en este plan (se pospone a la implementación).

## Notas

- **Producto de ejemplo:** CAM-001 (Camisa de lino blanca, 59,90 €). Los datos se obtienen del `projectBrief.md` (tabla de catálogo).
- **Responsable:** Adrián (según AGENTS.md).
- **Rama:** `feature/producto` (sale de `develop`).
- **Sin JavaScript:** el formulario navega con GET, sin AJAX ni dinámicos.
- **Atributos `autocomplete`:** se añaden en talla si está en un `<input>` (p. ej., `autocomplete="section-shipping address-level3"`), o en un `<select>` directamente.
- **Breadcrumb visual:** incluir enlaces de navegación accesibles ("Inicio > Catálogo > Camisas > Camisa de lino blanca").
- **Versiones futuras:** si se decide ampliar, se pueden añadir imágenes adicionales del producto (galería), reviews, productos relacionados, etc. Pero no están en este plan v1.0.
- **Sin cambios a archivos compartidos:** navbar y footer se copian sin modificar de `_plantilla.html`. Si hay que cambiarlos, se hace en una PR propia.

## Criterio de aceptación

- `producto.html` existe, es válido HTML y compila CSS sin errores.
- Formulario "Añadir al carrito" está implementado y navega a `carrito.html` con parámetros.
- Diseño es responsive (2 columnas en desktop, 1 en mobile) sin scroll horizontal desde 320 px.
- SEO: `<title>`, `<meta name="description">` únicos y breadcrumb visible; JSON-LD se omite por la prohibición de `<script>`.
- Accesibilidad: skip link, h1 único, foco visible, labels y `alt`.
- Tailwind: solo tokens, sin valores arbitrarios.
- Revisión con skill `revisar-vista` pasada sin bloqueantes.

## Historial de cambios

| Versión | Fecha | Cambio |
|---|---|---|
| 1.0 | 2026-11-29 | Versión inicial del plan |
| 1.1 | 2026-11-29 | Omitir JSON-LD por la prohibición de `<script>` e incluir breadcrumb visible |
