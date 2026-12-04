# Plan: Página de inicio (Home)

**Versión:** 1.1 · **Estado:** aprobado  
**Responsable:** Adrián Gómez Mesto · **Rama:** `feature/home` · **Fecha:** 2026-11-28

## Objetivo
Crear la página de inicio de Brume con una campaña destacada y dos listados de productos que faciliten descubrir los nuevos lanzamientos y los artículos más vendidos.

## Referencias
- Brief: secciones 3.1, 5, 6, 7 y 10.
- Contratos afectados: navbar y footer comunes; enlaces a catálogo y producto.

## Alcance
- Incluye: hero de campaña, sección «Nuevos lanzamientos», sección «Más vendidos», navbar y footer del proyecto.
- No incluye: vistas de catálogo, producto, cuenta o páginas legales; interacciones dinámicas ni JavaScript.
- Productos: cuatro cards por sección. «Nuevos lanzamientos»: CAM-001, CAM-003, PAN-003 y CAL-005. «Más vendidos»: CAL-001, PAN-001, ACC-001 y CAM-002. Selección editorial para el prototipo; el brief no incluye datos reales de ventas ni fechas de lanzamiento.

## Estructura HTML
- `<header>` y `<nav aria-label="Principal">`: copiar sin cambios desde `_plantilla.html`.
- `<main id="contenido">`:
	- Un único `<h1>` para la página.
	- Sección hero con imagen de campaña, mensaje en HTML y enlace al catálogo.
	- Sección «Nuevos lanzamientos», encabezado `<h2>` y lista horizontal de cards.
	- Sección «Más vendidos», encabezado `<h2>` y lista horizontal de cards.
- `<footer>`: copiar sin cambios desde `_plantilla.html`.

## Diseño y responsive
- Usar los tokens y componentes definidos en `src/input.css` y `_componentes.html`.
- Hero con `img/hero/hero-desktop.webp` y `img/hero/hero-movil.webp`; texto y llamada a la acción en HTML.
- Listados en una fila desplazable horizontalmente en móvil, con cards adaptadas a tablet y escritorio.
- Mobile-first, sin scroll horizontal de página desde 320 px.

## Accesibilidad
- Mantener el skip link, landmarks y foco visible del proyecto.
- Usar un único `<h1>` y mantener el orden de encabezados.
- Imagen del hero decorativa (`alt=""`); cargar con `fetchpriority="high"` y declarar sus dimensiones.
- Cards basadas en el componente común; imagen con `alt=""` si el enlace ya proporciona el nombre del producto.
- Enlaces descriptivos y operables con teclado.

## SEO y Schema.org
- Definir un `<title>` y una descripción únicos para Home, en español.
- Incluir los datos estructurados `Organization` y `WebSite`, según el brief.

## Pasos de implementación
1. Seleccionar cuatro productos para cada listado, identificándolos como selección editorial estática.
2. Copiar `_plantilla.html` a `index.html` y conservar navbar y footer sin cambios.
3. Añadir el hero con las imágenes disponibles y un enlace al catálogo.
4. Añadir ambas secciones con cards copiadas del componente común y enlaces a `producto.html`.
5. Añadir metadatos SEO y JSON-LD para `Organization` y `WebSite`.
6. Revisar accesibilidad y responsive según `revisar-vista`; compilar CSS si hay cambios de estilo.

## Criterios de aceptación
- [ ] La Home incluye navbar y footer idénticos a `_plantilla.html`.
- [ ] El hero destaca una campaña y enlaza al catálogo.
- [ ] Hay dos listados horizontales titulados «Nuevos lanzamientos» y «Más vendidos».
- [ ] Las cards usan los datos e imágenes de productos del brief y enlazan a `producto.html`.
- [ ] El diseño funciona desde 320 px sin scroll horizontal de página.
- [ ] Cumple las pautas de accesibilidad, SEO y datos estructurados del proyecto.
- [ ] Pasa la skill `revisar-vista`.

## Riesgos y limitaciones conocidas
- Los productos destacados son una selección editorial estática, no datos reales de ventas o fechas de lanzamiento.
- Sin JavaScript, los carruseles no tendrán controles dinámicos; se plantea desplazamiento horizontal nativo.

## Historial de cambios
| Versión | Fecha | Cambio |
|---|---|---|
| 1.0 | 2026-11-28 | Versión inicial |
| 1.1 | 2026-11-28 | Aprobación y selección de cuatro productos por sección |
