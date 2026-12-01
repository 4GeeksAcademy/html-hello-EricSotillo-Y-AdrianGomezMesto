# Plan: Checkout

**Versión:** 1.1 · **Estado:** aprobado
**Responsable:** Eric Sotillo · **Rama:** `feature/checkout` · **Fecha:** 2026-12-01

## Objetivo
Crear la vista de checkout de Brume como prototipo estático responsive y accesible, con un formulario HTML único dividido en tres pasos para recoger datos personales, dirección de entrega y datos de pago de prueba.

## Referencias
- Brief: secciones 3.4 (transición del carrito), 3.5 y 8.2 (checkout opción B), 5 (diseño), 6 (navbar/footer), 9 (accesibilidad), 10 (SEO) y 11 (rendimiento).
- Contratos afectados: CTA del carrito a `checkout.html`; formulario único con tres fieldsets; navbar/footer comunes.
- Plantilla/componentes: `_plantilla.html` y `_componentes.html`.

## Alcance
- Incluye:
  - `checkout.html` con un único `<form>` y tres `<fieldset>` con `legend`: datos personales, dirección de entrega y pago con tarjeta.
  - Navegación entre pasos con enlaces de anclaje y CSS `:target`, sin JavaScript; paso 1 visible sin fragmento.
  - Indicador de progreso semántico con `<ol>`.
  - Campos según brief §8.2, con labels visibles, tipos, `autocomplete`, restricciones nativas e `inputmode="numeric"` para tarjeta y CVC.
  - Resumen estático del pedido igual al carrito de ejemplo y aviso de no introducir datos reales.
  - Un flujo de confirmación estático en `confirmacion-pedido.html`, accesible desde «Finalizar compra», con agradecimiento, aviso de tramitación simulada y un número ficticio de pedido (por ejemplo, `BR-2026-0042`).
  - Mensaje que explique que en una compra real se enviaría un correo al email indicado, aclarando que este prototipo no envía correos ni tramita pedidos reales.
  - Metadatos propios y `noindex`.
- No incluye:
  - Procesamiento real del pedido, servidor de pago ni almacenamiento de datos.
  - Integración dinámica con el carrito: el carrito es fijo, no transmite artículos y no hay JavaScript.
  - Validación de cada paso al pulsar «Siguiente»: con CSS/HTML únicamente no se puede validar un paso oculto antes de navegar.
  - Recogida o transmisión de datos bancarios reales; el formulario es una maqueta educativa.
  - Generación dinámica del número de pedido, envío real del email de confirmación o tramitación real del pedido.
  - Transmisión de campos del formulario a la página de confirmación: no se incluirán datos personales ni de tarjeta en la URL ni se simulará que el servidor los ha recibido.

## Estructura HTML
```text
html[lang=es]
  body
    a.skip-link -> #contenido
    header + nav (idénticos a _plantilla.html)
    main#contenido
      h1 Finalizar compra
      ol[aria-label="Pasos de compra"]
      p aviso de prototipo/no introducir datos reales
      form
        fieldset#datos-personales
          legend + campos personales
          enlace a #direccion-entrega
        fieldset#direccion-entrega
          legend + campos de dirección
          enlaces a #datos-personales y #pago-tarjeta
        fieldset#pago-tarjeta
          legend + campos de pago
          enlaces a #direccion-entrega + enlace «Finalizar compra» a confirmacion-pedido.html
      section resumen del pedido
    footer (idéntico a _plantilla.html)
  confirmacion-pedido.html (vista estática de confirmación simulada)
```

La confirmación es una página estática de demostración. No confirma que el formulario se haya validado o enviado; el texto debe decirlo claramente para no afirmar una operación inexistente.

## Diseño y responsive
- Mobile-first, usable desde 320 px sin scroll horizontal; verificar también 375, 768, 1024 y 1440 px.
- Pasos apilados dentro de un layout legible; resumen debajo en móvil y en columna lateral en escritorio si el espacio lo permite.
- Paso activo controlado por `:target`, usando variantes `target:` de Tailwind. Sin fragmento visible únicamente el paso 1.
- Usar tokens `@theme` y componentes existentes; no editar CSS compartido ni `css/styles.css` manualmente.

## Accesibilidad
- Mantener `lang="es"`, skip link, landmarks, foco visible y navbar/footer de plantilla.
- Un único `<h1>`, encabezados jerárquicos, `<ol>` para los pasos y un solo `<form>`.
- Cada fieldset tendrá `<legend>`; cada input tendrá `<label>` visible asociado.
- Aplicar `autocomplete` del brief: `given-name`, `family-name`, `email`, `tel`, `street-address`, `postal-code`, `address-level2`, `country-name`, `cc-name`, `cc-number`, `cc-exp` y `cc-csc`.
- `inputmode="numeric"` en número de tarjeta y CVC; `autocomplete="cc-number"` y `autocomplete="cc-csc"` respectivamente.
- No pedir dos veces la misma información (WCAG 3.3.7).
- Botones y enlaces con foco visible y área clicable mínima de 24×24 px (preferible 44×44 px).
- Texto de aviso claro: prototipo sin procesamiento; no introducir datos reales.
- En la confirmación, agradecer la compra y mostrar el número ficticio `BR-2026-0042`; indicar que el email es un comportamiento previsto para una tienda real y que este prototipo no lo envía.

## SEO y Schema.org
- `<title>` y `<meta name="description">` únicos en español.
- `<meta name="robots" content="noindex">`.
- No se requiere JSON-LD para esta vista según el brief.

## Pasos de implementación
1. Obtener aprobación del plan antes de crear la vista.
2. Crear la rama `feature/checkout` desde `develop` actualizado.
3. Copiar `_plantilla.html` a `checkout.html`, ajustar title/description/noindex y mantener navbar/footer sin cambios.
4. Crear indicador de pasos, aviso, formulario único y los tres fieldsets con campos especificados.
5. Implementar navegación CSS `:target`, verificando que los valores escritos se conservan al cambiar de hash.
6. Añadir resumen estático y el enlace «Finalizar compra» a la confirmación estática; no enviar datos del formulario en URL ni afirmar que el pago se procesa.
7. Crear `confirmacion-pedido.html` con agradecimiento, aviso de tramitación simulada, número inventado y aclaración de que no se envía email real.
8. Verificar el comportamiento de required cuando campos de pasos ocultos están vacíos y documentar la limitación; explicar que la confirmación no valida ni procesa los datos.
9. Ejecutar `npm run build`, `git diff --check` y skill `revisar-vista`; probar teclado y anchos acordados.
10. Abrir PR hacia `develop`, sin fusionar hasta revisión.

## Criterios de aceptación
- [ ] Existe un único formulario con tres fieldsets y legends, con IDs `datos-personales`, `direccion-entrega` y `pago-tarjeta`.
- [ ] Sin fragmento se muestra el paso 1; enlaces «Siguiente»/«Atrás» llevan al paso correcto con `:target`.
- [ ] El indicador de pasos usa una lista ordenada.
- [ ] Los campos requeridos corresponden al brief y cada uno tiene label visible, autocomplete y tipo apropiado.
- [ ] Tarjeta y CVC incluyen `inputmode="numeric"`; no se solicita dos veces ningún dato.
- [ ] El aviso de prototipo indica no introducir datos reales; «Finalizar compra» navega a la confirmación de demostración sin transmitir los campos del formulario.
- [ ] `confirmacion-pedido.html` agradece la compra, muestra el número ficticio `BR-2026-0042` y explica que no se ha tramitado ningún pedido ni se envía correo real.
- [ ] Resumen estático: subtotal 166,33 €, IVA 33,27 €, total 199,60 €.
- [ ] La vista incluye metadatos propios y `noindex`; navbar/footer coinciden con `_plantilla.html`.
- [ ] Sin JavaScript; navegable con teclado y sin scroll horizontal en 320, 375, 768, 1024 y 1440 px.
- [ ] `npm run build`, `git diff --check` y la skill `revisar-vista` pasan; queda documentado el límite de validación de campos ocultos.

## Riesgos y limitaciones conocidas
- Sin JavaScript, los enlaces de paso con `:target` cambian visibilidad pero no validan el paso previo. El envío nativo puede bloquearse por un `required` vacío de un fieldset oculto sin llevar el foco al paso correcto; debe probarse y explicarse claramente.
- No existe backend de pago. Los campos de tarjeta solo son maqueta y no deben recibir datos reales.
- Sin backend no es posible generar un número único, tramitar el pedido ni enviar un correo. La pantalla de confirmación es fija y simulada; el texto no debe inducir a creer que esas acciones ocurrieron.
- Checkout no puede conectarse a un carrito dinámico mientras sigan vigentes las restricciones del brief.
- La revisión completa debe incluir lector de pantalla, zoom al 200 % y validación HTML; si no se dispone de esos medios, se registrará como pendiente.

## Historial de cambios
| Versión | Fecha | Cambio |
|---|---|---|
| 1.0 | 2026-12-01 | Borrador inicial según el brief §8.2 opción B |
| 1.1 | 2026-12-01 | Añadir confirmación estática con número ficticio y aclarar que no se tramita el pedido ni se envía email sin backend |
