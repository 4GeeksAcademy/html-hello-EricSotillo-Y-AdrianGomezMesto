---
name: revisar-vista
description: Checklist de calidad de una vista HTML (semántica, accesibilidad WCAG 2.2 AA, responsive, SEO, Schema.org, Tailwind y rendimiento). Usar antes de hacer commit del trabajo terminado de una vista o de abrir su pull request.
---

# Revisar una vista

Revisa el archivo HTML indicado punto por punto. Para cada punto que falle, indica la línea y la corrección propuesta. **No corrijas nada sin confirmarlo**, salvo que te lo pidan.

## 1. Estructura y semántica
- [ ] `<!doctype html>`, `<html lang="es">`, `<meta charset="utf-8">` y `<meta name="viewport" content="width=device-width, initial-scale=1">`
- [ ] Skip link "Saltar al contenido" como primer elemento enfocable, apuntando a `<main id="contenido">`
- [ ] Landmarks `<header>`, `<nav aria-label="...">`, `<main>` y `<footer>`. Si hay varios `<nav>`, cada uno con su `aria-label` distinto
- [ ] Un único `<h1>` y encabezados sin saltar niveles
- [ ] Navbar y footer idénticos a `_plantilla.html`
- [ ] Listas con `<ul>`/`<ol>`, formularios con `<form>`/`<fieldset>`/`<legend>` y datos tabulares con `<table>`/`<caption>`/`<th scope>`
- [ ] Sin JavaScript (`<script>` que no sea JSON-LD, ni atributos `on*`)

## 2. Accesibilidad (WCAG 2.2 AA)
- [ ] Imágenes informativas con `alt` descriptivo y decorativas con `alt=""`
- [ ] Botones e iconos sin texto con nombre accesible (texto `sr-only` o `aria-label`)
- [ ] Cada control de formulario tiene un `<label for>` visible y `autocomplete` cuando corresponda
- [ ] Mensajes de ayuda y error asociados con `aria-describedby`, y errores en texto (no solo en color)
- [ ] Foco visible (`focus-visible:`) y no tapado por elementos fijos (2.4.11)
- [ ] Zonas clicables de 24×24 px como mínimo (2.5.8)
- [ ] Contraste: 4.5:1 en texto y 3:1 en texto grande, iconos y bordes de controles
- [ ] Recorrido completo solo con teclado (Tab, Shift+Tab, Enter, Espacio) en un orden lógico
- [ ] Animaciones con `motion-reduce:`

## 3. Responsive
- [ ] Sin scroll horizontal a 320, 375, 768, 1024 y 1440 px
- [ ] Mobile-first: clases base para móvil y prefijos `sm:`/`md:`/`lg:` para ampliar
- [ ] Usable con zoom al 200 %

## 4. SEO y Schema.org
- [ ] `<title>` y `<meta name="description">` únicos y descriptivos
- [ ] JSON-LD según la tabla del brief, válido en https://validator.schema.org
- [ ] `noindex` en el carrito y el checkout
- [ ] Enlaces con texto descriptivo (nada de "haz clic aquí")

## 5. Tailwind y rendimiento
- [ ] Colores y fuentes solo desde los tokens de `@theme`, sin valores arbitrarios de color
- [ ] `npm run build` ejecutado y `css/styles.css` actualizado
- [ ] Imágenes WebP con `width` y `height`, `loading="lazy"` excepto en el hero (`fetchpriority="high"`)
- [ ] HTML válido en https://validator.w3.org

## Resultado
Termina con una tabla `Punto | Estado (OK / Falla) | Detalle` y la lista de correcciones pendientes.
