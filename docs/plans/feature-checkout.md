# Plan: Checkout

**Versión:** 1.7 · **Estado:** implementado (QA comprobado por el usuario; PR pendiente)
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

## Correcciones v1.2 solicitadas
- Confirmar la dependencia de rama: Checkout parte de `develop`, donde `carrito.html` aún no está integrado. La barra de navegación enlaza a `carrito.html`, pero esa vista solo existe en `feature/carrito`; integrar/carpetear rama requiere coordinación separada y no se debe cambiar de rama ni mezclar commits sin aprobación.
- Aplicar el fondo de página uniforme en la confirmación y las superficies de resumen/controles según el diseño; campos de entrada con fondo blanco.
- Alinear a la derecha «Siguiente: dirección»; mantener «Atrás» a la izquierda con padding horizontal/vertical y separación visual de los botones contiguos.
- Añadir validación nativa HTML visible mediante mensajes del navegador: `required`, tipos adecuados, `pattern`, `minlength`/`maxlength` y ayudas `title` cuando corresponda. Email debe ser `type=email` y el navegador comprobar formato.
- Tarjeta, caducidad y CVC solo dígitos: patrones y longitudes definidos, entrada numérica con `inputmode`; usar tipo `text` para poder aplicar patrón (no se afirma validación bancaria real).
- La navegación CSS no valida un paso al pulsar el enlace; dejarlo explicado para no prometer comprobación por paso. No transmitir datos al confirmar.

## Correcciones v1.3 solicitadas
- Eliminar bordes y fondos diferenciados de los contenedores de pasos y del resumen; unificar el fondo al color de página. Quitar borde del fieldset «Datos personales» y presentar los pasos como pestañas con el activo resaltado.
- Añadir separación consistente entre todos los controles de entrada.
- Asegurar que email inválido muestra validación nativa al abandonar el campo y que no se puede finalizar si cualquier campo del formulario es inválido; no depender solo del patrón para detectar `@`.
- Normalizar los botones «Atrás» y «Siguiente» en todos los pasos: padding visible y «Siguiente» alineado a la derecha.

## Correcciones v1.4 solicitadas
- Al finalizar, detectar todos los errores y llevar al primer campo inválido incluso cuando pertenece a un fieldset oculto; mostrar un aviso accesible con la lista de campos pendientes.
- Mostrar un borde de error más visible y estado accesible para campos inválidos.
- Filtrar los caracteres no numéricos en número de tarjeta, caducidad y CVC; limitar tarjeta a 19 dígitos, caducidad a 4 dígitos con formato automático `MM/AA`, y CVC a exactamente 3 dígitos.
- Se permite JavaScript mínimo y local para resolver navegación al primer error y formato de entrada; los datos siguen sin `name` y nunca se serializan ni se almacenan. No se implementa pago real.

## Correcciones v1.5 realizadas
- Añadir margen horizontal de 8 px a los inputs del checkout y reducir su ancho para mantenerlos dentro de su columna; conservan sus márgenes verticales.
- Ciudad, país y titular de tarjeta filtran al escribir los caracteres que no sean letras, espacios, apóstrofes o guiones y tienen validación nativa compatible con esas reglas.
- Quitar el borde exterior del bloque principal de confirmación, conservando fondo y espaciado.
- Mantener explícito que la confirmación es estática y ficticia y no representa un pedido, pago ni correo real.

## QA y correcciones v1.6
- QA de envío detectó que la validación HTML nativa bloqueaba el evento `submit` cuando había controles inválidos en fieldsets ocultos, impidiendo mostrar el resumen personalizado y mover el foco. Se añadió `novalidate` al formulario para ejecutar la validación personalizada con `checkValidity()`; los mensajes por campo siguen usando `reportValidity()`.
- Verificado con los 12 controles vacíos desde el paso 3: se muestra resumen accesible, se navega al paso 1 y se enfoca `#nombre`; todos los controles inválidos reciben clase y `aria-invalid`.
- Verificado con datos de ejemplo válidos: todos los controles pasan `checkValidity()`, se puede terminar el flujo y la URL de confirmación permanece sin datos (`?` vacío); los inputs no tienen `name`.
- Responsive: comprobados los viewports 320, 375, 768, 1024 y 1440 px, sin overflow horizontal (el documento no excede el viewport).
- El usuario confirma que completó las demás comprobaciones pendientes y que funcionan. W3C reportó que `autocomplete="street-address"` y `autocomplete="shipping street-address"` no son válidos para el input en esta página; se retiró `autocomplete` del campo de dirección. El usuario confirma que Checkout ya pasa W3C tras la corrección; confirmación de pedido también reportada sin errores.
- Usuario confirma correctos: teclado, zoom al 200 %, lector de pantalla y revisión restante. No se recibieron incidencias.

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
- Aplicar autocomplete válido para cada campo conforme al estándar; el campo Dirección no lleva `autocomplete` hasta confirmar una combinación aceptada por el validador.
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
- [x] Existe un único formulario con tres fieldsets y legends, con IDs `datos-personales`, `direccion-entrega` y `pago-tarjeta`.
- [x] Sin fragmento se muestra el paso 1; enlaces «Siguiente»/«Atrás» llevan al paso correcto con `:target`.
- [x] El indicador de pasos usa una lista ordenada.
- [x] Los campos requeridos tienen label visible, autocomplete y tipo apropiado.
- [x] Tarjeta, caducidad y CVC tienen pattern de dígitos/formato y `inputmode="numeric"`; email usa `type=email` y pattern.
- [x] El aviso indica no introducir datos reales; «Finalizar compra» es un enlace estático y no transmite campos.
- [x] `confirmacion-pedido.html` muestra `BR-2026-0042` y explica que no existe pedido real ni correo enviado.
- [x] Resumen estático: subtotal 166,33 €, IVA 33,27 €, total 199,60 €.
- [x] Metadatos propios y `noindex`; navbar/footer copiados de `_plantilla.html`.
- [x] JavaScript local mínimo para filtrado de caracteres, resumen de validación y formato numérico; no se transmiten ni almacenan datos.
- [x] Errores desde un paso oculto: muestra resumen, revela el paso del primer campo inválido y enfoca el control.
- [x] Datos válidos permiten llegar a confirmación; no se serializan datos del checkout en la URL.
- [x] Márgenes laterales de inputs comprobados en desktop y móvil sin desbordamiento.
- [x] `npm run build` y `git diff --check` pasan; usuario confirma que las comprobaciones restantes de teclado, zoom al 200 %, lector de pantalla y revisión funcionan.
- [x] Usuario confirma resultado limpio del validador HTML para Checkout tras retirar `autocomplete` inválido de Dirección.

## Riesgos y limitaciones conocidas
- Los enlaces de paso con `:target` cambian visibilidad pero no validan el paso previo. El envío aplica validación personalizada con JavaScript (`novalidate` + `checkValidity`) para mostrar el resumen y llevar al primer campo inválido, incluso en un paso oculto; se debe mantener esta ruta verificada al hacer cambios.
- No existe backend de pago. Los campos de tarjeta solo son maqueta y no deben recibir datos reales.
- Sin backend no es posible generar un número único, tramitar el pedido ni enviar un correo. La pantalla de confirmación es fija y simulada; el texto no debe inducir a creer que esas acciones ocurrieron.
- Checkout no puede conectarse a un carrito dinámico mientras sigan vigentes las restricciones del brief.
- La revisión completa debe incluir lector de pantalla, zoom al 200 % y validación HTML; si no se dispone de esos medios, se registrará como pendiente.

## Historial de cambios
| Versión | Fecha | Cambio |
|---|---|---|
| 1.0 | 2026-12-01 | Borrador inicial según el brief §8.2 opción B |
| 1.1 | 2026-12-01 | Añadir confirmación estática con número ficticio y aclarar que no se tramita el pedido ni se envía email sin backend |
| 1.2 | 2026-12-01 | Registrar correcciones solicitadas: fondos, botones y validación nativa de campos numéricos/email; anotar base de rama |
| 1.3 | 2026-12-01 | Registrar ajustes de pestañas, superficies sin bordes, espaciado y validación al abandonar/enviar |
| 1.4 | 2026-12-01 | Registrar errores guiados, bordes destacados y formato numérico con JavaScript local mínimo |
| 1.5 | 2026-12-01 | Registrar márgenes laterales, filtrado/validación de ciudad, país y titular, y eliminación del borde exterior de confirmación |
| 1.6 | 2026-12-01 | QA local integral; corregir el submit bloqueado por validación nativa y registrar pruebas de errores ocultos, datos válidos y responsive |
| 1.8 | 2026-12-01 | Registrar resultado W3C limpio confirmado por el usuario tras retirar autocomplete inválido de Dirección; QA externo completado |

## QA de implementación
- Build: `npm run build` correcto; `git diff --check` sin errores.
- Diagnósticos del editor: sin errores en ambos HTML.
- Navegador: carga correcta de Checkout y confirmación; enlaces llevan a los pasos 2 y 3; confirmación presenta el número de ejemplo y las advertencias.
- Responsive: sin overflow horizontal comprobado con viewport 320, 375, 768, 1024 y 1440 px.
- Navegador: margen lateral de inputs comprobado en desktop/móvil; ciudad, país y titular filtran dígitos al escribir; tarjeta, caducidad y CVC mantienen sus formatos; confirmación sin borde exterior.
- Validación submit: campos vacíos desde paso 3 -> resumen visible, paso 1 y foco en primer error; datos válidos -> confirmación con query vacío.
- Responsive: 320, 375, 768, 1024 y 1440 px sin overflow horizontal.
- Usuario confirma: teclado, zoom 200 %, lector de pantalla y demás comprobaciones funcionan.
- W3C: usuario confirma Checkout sin errores tras retirar `autocomplete` de Dirección; confirmación-pedido.html también reportada OK.
