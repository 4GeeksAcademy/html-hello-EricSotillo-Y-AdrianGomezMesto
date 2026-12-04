# Plan: Catálogo

**Versión:** 1.1 · **Estado:** hecho

## Problema y enfoque
Crear la vista de catálogo de Brume con filtros aplicables de categoría y talla y una rejilla responsive con 20 productos, manteniendo intactos la navbar y el footer. El filtrado se implementará con HTML y Tailwind CSS v4 usando `:has()`, sin JavaScript ni cambios de CSS compartido. El plan versionado es `docs/plans/feature-catalogo.md`.

## Tareas
1. [x] Crear `catalogo.html` con navbar y footer idénticos a `_plantilla.html`.
2. [x] Aplicar los filtros de categoría y talla, permitiendo combinarlos.
3. [x] Validar el filtrado, la estructura, las imágenes y la compilación CSS.

## Notas
- Los filtros deben aplicarse sin JavaScript; las categorías y tallas se pueden combinar.
- Se omite JSON-LD para cumplir la prohibición de etiquetas `<script>` en `AGENTS.md`.
- Rama: `feature/catalogo`; responsable: Adrián.
- Tallas disponibles por grupo: ropa XS–XL, calzado 36–45 y accesorios talla única.
- Verificado: `npm run build` pasó; Tailwind generó los selectores de filtrado y se comprobaron las asignaciones de categoría y talla de los 20 productos. No se hizo prueba visual en navegador.