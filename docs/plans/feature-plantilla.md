# Plan: Plantilla base (navbar, footer y componentes)

**Versión:** 1.0 · **Estado:** hecho
**Responsable:** Eric (revisa Adrián) · **Rama:** `chore/setup-proyecto` · **Fecha:** 2026-11-28

## Objetivo
Una plantilla HTML común que se copia para crear cada vista, con la misma navbar y el mismo footer, y una página de referencia con los componentes compartidos, para que las 5 vistas sean consistentes.

## Referencias
- Brief: secciones 5 (diseño), 6 (navbar y footer), 9 (accesibilidad) y 10 (SEO)

## Alcance
- Incluye:
  - `_plantilla.html`: esqueleto con `<head>`, skip link, navbar, `<main>` vacío y footer.
  - `_componentes.html`: los mismos navbar y footer, con ejemplos de botón primario y secundario, card de producto, campo de formulario (normal y con error) y encabezado de sección.
  - Estilo de foco global en `src/input.css`.
- No incluye: contenido de ninguna vista.

## Estructura HTML
```
html[lang=es]
  body
    a.skip-link -> #contenido
    header (sticky)
      a > img logo -> index.html
      form[role=search] -> catalogo.html?q=
      nav[aria-label=Principal] > ul: Catálogo · Mi cuenta (details) · Carrito (4)
    main#contenido > h1
    footer
      marca + tagline
      nav[aria-label=Categorías]: calzado, camisas, pantalones, accesorios
      nav[aria-label=Legal]: términos, privacidad, sobre la marca, accesibilidad
      section Contacto > address
      copyright
```

## Diseño y responsive
- Móvil: fila 1 con logo, Catálogo, cuenta y carrito; fila 2 con el buscador a todo el ancho.
- Desde `md`, una sola fila: logo, buscador y nav.
- Footer: 1 columna en móvil, 2 en `sm` y 4 en `lg`.
- Header fijo (`sticky`) y `scroll-padding-top` en `<html>` para que el foco y los anclajes no queden tapados.

## Accesibilidad
- Skip link visible al recibir el foco.
- Iconos con `aria-hidden="true"` y nombre accesible en texto `sr-only` ("Mi cuenta", "Carrito, 4 productos").
- Menú de cuenta con `<details>`/`<summary>` (sin JS).
- Zonas clicables de 44×44 px en los iconos.
- Foco global: `outline` de 3 px en color `brand` (contraste mayor de 3:1 sobre los fondos).

## SEO
- `<title>` con el patrón `Página | Brume` y `<meta name="description">` a sustituir en cada vista.
- Favicon SVG.

## Pasos de implementación
1. Estilo de foco global en `src/input.css`.
2. `_plantilla.html` y comprobación visual a 320, 768 y 1280 px.
3. `_componentes.html` y comprobación visual.
4. Actualizar el brief y AGENTS.md con `_componentes.html`.

## Criterios de aceptación
- [x] Sin scroll horizontal a 320 px (probado a 320, 375, 768 y 1280 px)
- [ ] Todo accesible con teclado y foco visible: el foco global está definido; falta un recorrido manual con Tab
- [x] HTML válido: `_plantilla.html` y `_componentes.html` sin errores ni avisos en el [validador de W3C](https://validator.w3.org/nu/) (2026-11-28)
- [x] Sin JavaScript

## Riesgos y limitaciones conocidas
- El menú `<details>` no se cierra al hacer clic fuera (habría que usar JS). Se cierra al volver a pulsar "Mi cuenta".
- Los enlaces de cuenta y legales apuntan a `#` porque esas páginas no existen en el prototipo.

## Historial de cambios
| Versión | Fecha | Cambio |
|---|---|---|
| 1.0 | 2026-11-28 | Versión inicial |
| 1.1 | 2026-11-28 | Registro de verificaciones: responsive y validación W3C superadas |
