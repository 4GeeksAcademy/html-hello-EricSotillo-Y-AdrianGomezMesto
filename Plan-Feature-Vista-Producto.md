# Plan: Vista de producto

**Versión:** 1.2 · **Estado:** en curso

## Problema y enfoque

Mantener el diseño de producto definido en `producto.html` y ofrecer una ficha estática específica para cada uno de los 20 SKU, bajo `producto/<SKU>/index.html`. Las tarjetas deben abrir la ficha de la prenda seleccionada; no se usarán parámetros de consulta para cambiar una página HTML estática.

**Requisitos clave:**
- Diseño responsive: 2 columnas en desktop, 1 en mobile.
- Cada SKU debe mostrar sus propios nombre, imagen, precio, material y metadatos SEO, de acuerdo con `memory-bank/projectBrief.md`.
- Los textos solo incluirán información respaldada por el brief; no se inventarán características ni usos recomendados.
- Los enlaces de Inicio, Catálogo y Carrito deben apuntar a la ruta del SKU mostrado; los cambios en vistas de otros responsables se coordinan por separado.
- Navbar y footer idénticos a `_plantilla.html`.
- Formulario "Añadir al carrito" que navega a `carrito.html` con parámetros `producto`, `talla` y `cantidad`.
- SEO: metadatos únicos y breadcrumb visible. Se omite JSON-LD porque requiere `<script>`, prohibido por las reglas del proyecto.
- Accesibilidad WCAG 2.2 AA: foco visible, labels explícitos, zona clicable mínima 44×24 px.
- Tailwind CSS v4 sin valores arbitrarios, solo tokens.
- Mobile-first (sin scroll horizontal desde 320 px).

## Tareas

1. **Actualizar los enlaces a las rutas canónicas**
   - Usar `/producto/<SKU>/` materializada como `producto/<SKU>/index.html`, según la sección 8.3 del brief.
   - Actualizar las tarjetas de Inicio y Catálogo bajo la responsabilidad de Adrián.
   - Coordinar con Eric el enlace de Carrito, sin editar su vista en esta rama.

2. **Crear una ficha por cada SKU**
   - Reutilizar la estructura y diseño de la ficha existente de CAM-001.
   - Mantener la navegación y recursos funcionando desde directorios anidados.
   - Obtener nombre, SKU, precio, material y slug de imagen de la tabla de productos del brief.
   - Usar datos factuales y metadatos propios del SKU; no copiar CAM-001 como contenido de otras fichas.

3. **Preservar la estructura y el formulario de producto**
   - Mantener el diseño en dos columnas en escritorio y una en móvil, la navegación, el breadcrumb y las secciones semánticas.
   - El formulario enviará el SKU correspondiente en `producto`, además de `talla` y `cantidad`.

4. **Verificar**
   - Comprobar el mapeo de los 20 SKU a sus directorios, datos y enlaces.
   - Ejecutar `npm run build` y revisar la vista con la skill `revisar-vista`.

## Notas

- **Ficha existente:** `producto.html` presenta CAM-001 y sirve como base visual. Cada SKU tendrá su propia ruta según la sección 8.3 del brief.
- Los datos de producto se obtienen de `memory-bank/projectBrief.md`; no se añaden descripciones ni usos no respaldados por esa fuente.
- **Responsable:** Adrián (según AGENTS.md).
- **Rama:** `feature/producto` (sale de `develop`).
- **Sin JavaScript:** el formulario navega con GET, sin AJAX ni dinámicos.
- **Atributos `autocomplete`:** se añaden en talla si está en un `<input>` (p. ej., `autocomplete="section-shipping address-level3"`), o en un `<select>` directamente.
- **Breadcrumb visual:** incluir enlaces de navegación accesibles ("Inicio > Catálogo > Camisas > Camisa de lino blanca").
- **Versiones futuras:** si se decide ampliar, se pueden añadir imágenes adicionales del producto (galería), reviews, productos relacionados, etc. Pero no están en este plan v1.0.
- **Sin cambios a archivos compartidos:** navbar y footer se copian sin modificar de `_plantilla.html`. Si hay que cambiarlos, se hace en una PR propia.

## Criterio de aceptación

- Cada uno de los 20 SKU tiene una página `producto/<SKU>/index.html` con contenido específico y enlazable.
- Las tarjetas de Inicio, Catálogo y Carrito apuntan al SKU que presentan (el enlace de Carrito se coordina con su responsable).
- El formulario "Añadir al carrito" envía el SKU de esa ficha a `carrito.html` junto con talla y cantidad.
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
| 1.2 | 2026-12-02 | Añadir fichas estáticas y enlaces específicos para los 20 SKU |
