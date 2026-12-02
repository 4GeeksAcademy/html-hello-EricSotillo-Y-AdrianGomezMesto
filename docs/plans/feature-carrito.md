# Plan: Carrito

**Versión:** 1.3 · **Estado:** implementado; revisión local superada, pendiente de PR e integración
**Responsable:** Eric Sotillo · **Rama:** `feature/carrito` · **Fecha:** 2026-12-01

## Objetivo
Crear la vista completa del carrito de Brume como página HTML estática, accesible y responsive, que muestre los tres productos de ejemplo, sus importes y el total del pedido, y permita continuar al checkout.

## Referencias
- Brief: secciones 3.4 (Carrito), 5 (diseño), 6 (navbar/footer), 7.1 (carrito de ejemplo), 8.1 (contrato producto→carrito), 8.3 (rutas de detalle por SKU), 9 (accesibilidad), 10 (SEO) y 11 (rendimiento).
- Contratos afectados: formulario GET desde las fichas de producto (`producto`, `talla`, `cantidad`); rutas canónicas `/producto/<SKU>/`; CTA «Proceder al pago» a `checkout.html`; navbar/footer comunes.
- Plantilla/componentes: `_plantilla.html` y `_componentes.html`.

## Alcance
- Incluye:
  - `carrito.html` con los tres artículos estáticos definidos en el brief: CAM-001 (M ×1), PAN-002 (L ×1) y ACC-002 (Única ×2).
  - Miniatura, nombre, talla, precio unitario, cantidad y total por línea.
  - Resumen de importes según el brief: subtotal sin IVA 166,33 €, IVA (20 %) 33,27 € y total 199,60 €.
  - Botón/enlace «Proceder al pago» que lleva a `checkout.html`.
  - Enlaces de cada producto dirigidos a la ruta canónica de su SKU: `/producto/CAM-001/`, `/producto/PAN-002/` y `/producto/ACC-002/`.
  - Metadatos SEO únicos y `noindex`.
  - Navbar y footer copiados sin cambios de `_plantilla.html`.
- No incluye:
  - Persistencia ni modificación dinámica del carrito; sin JavaScript, los parámetros GET no se leen y el carrito permanece estático.
  - Eliminación efectiva de artículos: el stack aprobado prohíbe JavaScript y no hay backend/servidor de carrito. No se añadirá un botón falso que aparente funcionar. Se reconsiderará si se aprueba un cambio de stack y contrato en un plan compartido.
  - Modificar productos, precios, totales o contratos definidos en el brief.
  - Implementar el checkout (es una vista y plan separados).

## Estructura HTML
```text
html[lang=es]
  body
    a.skip-link -> #contenido
    header + nav (idénticos a _plantilla.html)
    main#contenido
      h1 Carrito
      section[aria-labelledby=articulos-titulo]
        h2
        tabla de productos (caption, thead, tbody, th[scope])
          miniatura, producto/talla, precio unitario, cantidad, total por línea
      section[aria-labelledby=resumen-titulo]
        h2
        lista descriptiva o tabla de importes: subtotal, IVA, total
        enlace/botón «Proceder al pago» -> checkout.html
    footer (idéntico a _plantilla.html)
```

La tabla tendrá una alternativa de presentación en móvil como tarjetas apiladas mediante CSS/Tailwind, sin scroll horizontal; se conserva una estructura semántica de tabla siempre que la presentación y lectura resulten comprensibles.

## Diseño y responsive
- Mobile-first, sin scroll horizontal desde 320 px; verificar también 375, 768, 1024 y 1440 px.
- En escritorio, tabla con columnas legibles y resumen destacado; en móvil, filas presentadas como bloques/tarjetas apiladas.
- Usar tokens `@theme` y componentes de `_componentes.html`; no introducir colores arbitrarios ni editar `src/input.css` salvo que un plan compartido aprobado lo requiera.
- Usar las miniaturas WebP existentes:
  - `img/products/camisas/camisa-lino-blanca-thumb.webp` (CAM-001)
  - `img/products/pantalones/vaquero-recto-indigo-thumb.webp` (PAN-002)
  - `img/products/accesorios/gorro-merino-gris-thumb.webp` (ACC-002)
- Todas las imágenes con `width`, `height`, `loading="lazy"` y `alt` descriptivo o vacío si son decorativas y el producto ya está nombrado junto a ellas.

## Accesibilidad
- Conservar `lang="es"`, skip link, landmarks y foco visible de la plantilla.
- Un solo `<h1>` y encabezados jerárquicos.
- Tabla con `<caption>` y encabezados de columna `<th scope="col">`; asociar correctamente datos de cada fila con su producto.
- Nombres de producto enlazados de forma descriptiva a la ruta canónica del SKU, conforme al brief §8.3.
- No ofrecer control de eliminación no funcional. La eliminación real queda fuera de alcance por la prohibición de JavaScript y la ausencia de backend.
- Contraste de texto mínimo 4.5:1 y zonas clicables mínimas de 24×24 px (preferible 44×44 px).
- La información de talla y cantidad debe estar disponible como texto, no depender del color.

## SEO y Schema.org
- `<title>` y `<meta name="description">` únicos, en español.
- Incluir `<meta name="robots" content="noindex">` según el brief.
- No se requiere JSON-LD para esta vista en el brief.

## Pasos de implementación
1. Aprobar este plan antes de escribir el HTML.
2. Copiar `_plantilla.html` a `carrito.html`, ajustar título/description/noindex y conservar navbar/footer sin cambios.
3. Implementar la tabla semántica con los artículos, cantidades, tallas y miniaturas del brief.
4. Añadir el resumen exacto de subtotal, IVA y total y el CTA «Proceder al pago» a `checkout.html`.
5. Enlazar cada artículo a `/producto/<SKU>/` según el brief §8.3. Las rutas se sirven como `producto/<SKU>/index.html`; su implementación corresponde a Adrián y se integra por separado.
6. Ajustar presentación responsive para móvil sin scroll horizontal, manteniendo semántica y accesibilidad.
7. Ejecutar `npm run build` y revisar la vista con la skill `revisar-vista`; corregir cualquier incumplimiento y abrir PR hacia `develop`.

## Criterios de aceptación
- [x] `carrito.html` incluye los tres artículos exactos y sus miniaturas correctas; los tres archivos WebP existen.
- [x] Cada artículo muestra producto, talla, precio unitario, cantidad y total por línea en móvil y escritorio.
- [x] El resumen muestra 166,33 € de subtotal, 33,27 € de IVA y 199,60 € de total.
- [x] El CTA «Proceder al pago» enlaza a `checkout.html` (la vista existe en `feature/checkout`; la integración funcional depende de fusionar la PR #7).
- [x] El CTA «Proceder al pago» enlaza a `checkout.html` (el destino aún no está implementado y responde 404 en el servidor local; integración funcional pendiente).
- [x] CAM-001, PAN-002 y ACC-002 enlazan respectivamente a `/producto/CAM-001/`, `/producto/PAN-002/` y `/producto/ACC-002/` tanto en móvil como en escritorio (destinos de Adrián, aún no implementados y responden 404 en el servidor local).
- [x] No se presenta un botón para eliminar artículos que no pueda funcionar; cualquier soporte futuro requiere aprobar primero el cambio de stack/contrato.
- [x] Navbar y footer copiados de `_plantilla.html`; incluye `noindex`, título y descripción propios.
- [x] Estructura semántica y accesibilidad básica comprobadas: landmarks, único H1, tabla con caption y scopes, imágenes con dimensiones y alt vacío por ser decorativas junto al nombre enlazado, skip link primero y foco visible en recorrido de teclado básico.
- [x] Sin scroll horizontal en 320, 375, 768, 1024 y 1440 px; se verificó el cambio de tarjetas móviles a tabla de escritorio.
- [x] `npm run build` termina correctamente, `git diff --check` no reporta errores y el editor no detecta errores en el HTML ni en el plan.
- [ ] Revisión completa con lector de pantalla, zoom al 200 % y validador HTML externo; no realizada en esta comprobación local.
- [ ] Revisión funcional end-to-end con checkout y rutas SKU después de integrar las PR correspondientes.

### Registro de verificación local (2026-12-01)
- Verificación local de esta rama, 2026-12-01: `carrito.html` y `catalogo.html` respondían 200; Checkout y rutas SKU aún no estaban integrados en la rama probada. Checkout ya está implementado en `feature/checkout` y su PR #7 sigue abierta; rutas SKU dependen de sus propias vistas.
- [ ] Revisión funcional end-to-end con checkout y rutas SKU una vez integrados sus destinos.

### Registro de verificación local (2026-12-01)
- Servidor local: `carrito.html` y `catalogo.html` responden 200; `checkout.html` y las tres rutas SKU responden 404 porque sus vistas aún no existen.
- No se creó botón de eliminación ni se probaron acciones dinámicas: el carrito es intencionalmente estático según el alcance.
- La aprobación de estos criterios acredita la vista de carrito; no acredita la integración end-to-end del flujo de compra.

## Riesgos y limitaciones conocidas
- Es un carrito de ejemplo estático: no incorpora los parámetros GET de `producto.html`, no cambia cantidades y no mantiene estado entre páginas, por la prohibición de JavaScript.
- La petición de quitar artículos no es implementable dentro de las restricciones vigentes (HTML + Tailwind, sin JS ni backend). No simular su funcionamiento con un botón sin efecto.
- El contrato de rutas está integrado, pero las fichas por SKU todavía dependen de la implementación/integración de Adrián. Los enlaces podrían responder 404 hasta que esas páginas se integren; no crear esas páginas dentro de la tarea de carrito de Eric.
- El contrato de rutas está integrado, pero las fichas por SKU todavía dependen de la implementación de Adrián. Los enlaces quedarán establecidos conforme al contrato y podrían responder 404 hasta que esas páginas se integren; no crear esas páginas dentro de la tarea de carrito de Eric.
- La presentación de tabla como tarjetas en móvil debe verificarse con lector de pantalla para evitar perder asociaciones entre celdas y encabezados.
- Los precios unitarios incluyen IVA; los totales del resumen separan el IVA incluido según el cálculo establecido en el brief.

## Historial de cambios
| Versión | Fecha | Cambio |
|---|---|---|
| 1.0 | 2026-12-01 | Versión inicial del plan |
| 1.1 | 2026-12-01 | Cambiar CTA; aclarar límites de eliminación sin JavaScript y dependencia de fichas individuales antes de enlazarlas |
| 1.2 | 2026-12-01 | Actualizar el contrato y los enlaces del carrito a las rutas canónicas `/producto/<SKU>/` |
| 1.3 | 2026-12-01 | Registrar implementación, marcar criterios verificados y documentar dependencias 404 y pruebas todavía pendientes |
