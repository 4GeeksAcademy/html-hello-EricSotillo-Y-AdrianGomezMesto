# Plan: Catálogo

**Versión:** 1.1 · **Estado:** hecho
**Responsable:** Adrián · **Rama:** `feature/catalogo` · **Fecha:** 2026-11-29

## Objetivo
Crear la vista de catálogo de Brume con filtros aplicables de categoría y talla y una rejilla responsive que muestre los 20 productos definidos en el brief. Los filtros se implementan con HTML y variantes arbitrarias de Tailwind CSS que usan `:has()`, sin JavaScript ni cambios en CSS compartido. La navbar y el footer se mantienen idénticos a la plantilla.

## Referencias
- Brief: secciones 3.2 (catálogo), 4 (stack), 5 (diseño), 6 (navbar y footer), 7 (productos), 9 (accesibilidad), 10 (SEO) y 11 (rendimiento).
- Contratos afectados: cada card enlaza a `producto.html`; navbar/footer comunes sin cambios.

## Alcance
- Incluye:
  - Filtros nativos de categoría y talla que se aplican al seleccionar una opción y pueden combinarse.
  - Filtrado CSS-only con radios y selectores `:has()` expresados mediante clases Tailwind.
  - Rejilla con los 20 productos, imágenes WebP existentes y enlaces a `producto.html`.
  - SEO básico con título y descripción únicos.
- No incluye:
  - JavaScript ni edición de `src/input.css` o de otros archivos compartidos.
  - Cambios a navbar, footer, tokens CSS, componentes compartidos o vista de producto.
  - JSON-LD: el usuario priorizó la prohibición de etiquetas `<script>` de `AGENTS.md` frente al JSON-LD mencionado en el brief.

## Estructura HTML
```
html[lang=es]
  body
    skip link
    header + nav (copiados sin cambios de _plantilla.html)
    main#contenido
      h1 Catálogo
      section[aria-labelledby=filtros] > h2 + fieldset categoría + fieldset talla
      section[aria-labelledby=productos] > h2 + lista de 20 cards
    footer (copiado sin cambios de _plantilla.html)
```
Cada radio actualiza el filtro CSS; categoría y talla se pueden combinar. Cada card usa `article`, clases de categoría y grupo de tallas, una imagen decorativa con `alt=""`, el nombre como enlace y el precio.

## Diseño y responsive
- Mobile-first, sin scroll horizontal desde 320 px.
- Filtros apilados en móvil y en dos columnas cuando haya espacio; las opciones se ajustan en varias líneas.
- Productos en dos columnas en móvil, tres en `sm` y cuatro en `lg` (5 filas en escritorio).
- Cards, campos, colores y tipografía siguen los componentes y tokens de `@theme`.
- Miniaturas de producto 400×500 WebP, con dimensiones explícitas y carga diferida.
- El listado se filtra mediante variantes arbitrarias de Tailwind con `:has()`; no se añade CSS manual ni JavaScript.

## Accesibilidad
- `lang="es"`, skip link, landmarks y un único `<h1>`.
- `<fieldset>` y `<legend>` para cada grupo de radios, labels visibles y radios operables con teclado.
- Las opciones aplican el filtro sin recargar la página; una nota visible explica cómo combinarlos.
- Foco visible y enlaces con nombre accesible basado en el nombre del producto.
- Imágenes con `alt=""` porque el nombre aparece en el enlace de la card.

## SEO y Schema.org
- `<title>` y `<meta name="description">` únicos para el catálogo.
- Sin JSON-LD por la decisión documentada en Alcance.

## Pasos de implementación
1. [x] Crear la estructura de catálogo conservando exactamente navbar y footer.
2. [x] Actualizar los grupos de filtros para aplicar categoría y talla mediante CSS-only.
3. [x] Generar CSS con `npm run build` y comprobar combinaciones, estructura y rutas de imágenes.

## Criterios de aceptación
- [x] Se muestran los 20 productos, cada uno con su nombre, precio e imagen correspondiente.
- [x] La rejilla tiene cuatro columnas a partir de `lg` y cinco filas; se adapta a móvil y tablet.
- [x] Categoría y talla aplican filtros combinables sin JavaScript.
- [x] Navbar y footer son idénticos a `_plantilla.html`; no se añade JavaScript ni se cambia otro archivo compartido.
- [x] Título y descripción SEO únicos.
- [ ] Pasa la skill `revisar-vista` antes de abrir una PR.

Verificación de la versión 1.1: `npm run build` pasó. Se confirmó que Tailwind genera los 20 selectores de filtro, que los 20 productos están asignados a sus cuatro categorías y grupos de talla, y que los 22 radios tienen labels y una selección inicial por grupo. No se hizo prueba visual en navegador.

## Riesgos y limitaciones conocidas
- Los productos se agrupan por talla conforme a las tallas generales de cada categoría indicadas en el brief; no hay datos de disponibilidad por producto.
- El filtrado CSS-only depende del soporte del navegador para `:has()` y no puede actualizar un contador dinámico.
- Se omite BreadcrumbList JSON-LD debido a la prohibición de etiquetas `<script>` en `AGENTS.md`.

## Historial de cambios
| Versión | Fecha | Cambio |
|---|---|---|
| 1.0 | 2026-11-29 | Plan inicial aprobado para el catálogo |
| 1.1 | 2026-11-29 | Añadir filtrado aplicable de categoría y talla sin JavaScript |
