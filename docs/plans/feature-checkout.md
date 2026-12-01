# Plan: Checkout

**Versión:** 2.1 · **Estado:** PR #7 abierta hacia `develop`; revisión de Adrián solicitada
**Responsable:** Eric Sotillo · **Rama:** `feature/checkout` · **Fecha:** 2026-12-02

## Objetivo
Crear la vista de checkout de Brume como prototipo estático responsive y accesible, con un único formulario HTML en tres secciones continuas para datos personales, dirección de entrega y datos de pago de prueba.

## Referencias
- Brief: secciones 3.4 (transición del carrito), 3.5 y 8.2 (checkout opción B), 5 (diseño), 6 (navbar/footer), 9 (accesibilidad), 10 (SEO) y 11 (rendimiento).
- Contratos afectados: CTA del carrito a `checkout.html`; formulario único con tres secciones; navbar/footer comunes.
- Plantilla/componentes: `_plantilla.html` y `_componentes.html`.

## Alcance
- Incluye:
  - `checkout.html` con un único `<form>` y tres secciones semánticas: datos personales, dirección de entrega y pago con tarjeta.
  - Las tres secciones permanecen visibles en una página continua; no hay pasos, indicador, enlaces «Siguiente» ni «Atrás».
  - Campos según brief §8.2, con labels visibles, tipos, autocomplete cuando válido, restricciones nativas e `inputmode="numeric"` para tarjeta y CVC.
  - Resumen estático del pedido igual al carrito de ejemplo y aviso de no introducir datos reales.
  - Un flujo de confirmación estático en `confirmacion-pedido.html`, accesible desde «Finalizar compra», con agradecimiento, aviso de tramitación simulada y un número ficticio de pedido (por ejemplo, `BR-2026-0042`).
  - Mensaje que explique que en una compra real se enviaría un correo al email indicado, aclarando que este prototipo no envía correos ni tramita pedidos reales.
  - Metadatos propios y `noindex`.
- No incluye:
  - Procesamiento real del pedido, servidor de pago ni almacenamiento de datos.
  - Integración dinámica con el carrito: el carrito es fijo, no transmite artículos y no hay JavaScript.
  - Flujo de formulario por pasos; todos los campos aparecen en el mismo formulario y se validan nativamente al finalizar.
  - Recogida o transmisión de datos bancarios reales; el formulario es una maqueta educativa.
  - Generación dinámica del número de pedido, envío real del email de confirmación o tramitación real del pedido.
  - Transmisión de campos del formulario a la página de confirmación: no se incluirán datos personales ni de tarjeta en la URL ni se simulará que el servidor los ha recibido.

## Correcciones v1.2 solicitadas
- Confirmar la dependencia de rama: Checkout parte de `develop`, donde `carrito.html` aún no está integrado. La barra de navegación enlaza a `carrito.html`, pero esa vista solo existe en `feature/carrito`; integrar/carpetear rama requiere coordinación separada y no se debe cambiar de rama ni mezclar commits sin aprobación.
- Aplicar el fondo de página uniforme en la confirmación y las superficies de resumen/controles según el diseño; campos de entrada con fondo blanco.
- Requisito visual histórico de la navegación por pasos, retirado en v1.9.
- Añadir validación nativa HTML visible mediante mensajes del navegador: `required`, tipos adecuados, `pattern`, `minlength`/`maxlength` y ayudas `title` cuando corresponda. Email debe ser `type=email` y el navegador comprobar formato.
- Tarjeta, caducidad y CVC solo dígitos: patrones y longitudes definidos, entrada numérica con `inputmode`; usar tipo `text` para poder aplicar patrón (no se afirma validación bancaria real).
- La navegación CSS no valida un paso al pulsar el enlace; dejarlo explicado para no prometer comprobación por paso. No transmitir datos al confirmar.

## Correcciones v1.3 solicitadas
- Eliminar bordes y fondos diferenciados de los contenedores de pasos y del resumen; unificar el fondo al color de página. Quitar borde del fieldset «Datos personales» y presentar los pasos como pestañas con el activo resaltado.
- Añadir separación consistente entre todos los controles de entrada.
- Asegurar que email inválido muestra validación nativa al abandonar el campo y que no se puede finalizar si cualquier campo del formulario es inválido; no depender solo del patrón para detectar `@`.
- Normalizar los botones «Atrás» y «Siguiente» en todos los pasos: padding visible y «Siguiente» alineado a la derecha.

## Correcciones v1.4 solicitadas (requisitos previos, retirados en v1.9)
- Históricamente se solicitó el manejo personalizado de campos inválidos ocultos y filtrado/formato automático; esos requisitos ya no aplican desde v1.9.

## Correcciones v1.5 realizadas (filtrado retirado en v1.9)
- Añadir margen horizontal de 8 px a los inputs del checkout y reducir su ancho para mantenerlos dentro de su columna; conservan sus márgenes verticales.
- Ciudad, país y titular de tarjeta tuvieron filtrado al escribir; ese comportamiento se retira en v1.9.
- Quitar el borde exterior del bloque principal de confirmación, conservando fondo y espaciado.
- Mantener explícito que la confirmación es estática y ficticia y no representa un pedido, pago ni correo real.

## QA y correcciones v1.6 (resultados de la implementación anterior, no vigentes para v1.9)
- QA de envío detectó que la validación HTML nativa bloqueaba el evento `submit` cuando había controles inválidos en fieldsets ocultos. La solución anterior usó `novalidate` y validación personalizada; ambos elementos quedan retirados en v1.9 al mantener todas las secciones visibles.
- Estos resultados corresponden al flujo JavaScript previo y no certifican la versión actual; repetir QA con validación HTML nativa.
- Responsive: comprobados los viewports 320, 375, 768, 1024 y 1440 px, sin overflow horizontal (el documento no excede el viewport).
- El usuario confirma que completó las demás comprobaciones pendientes y que funcionan. W3C reportó que `autocomplete="street-address"` y `autocomplete="shipping street-address"` no son válidos para el input en esta página; se retiró `autocomplete` del campo de dirección. El usuario confirma que Checkout ya pasa W3C tras la corrección; confirmación de pedido también reportada sin errores.
- Usuario confirma correctos: teclado, zoom al 200 %, lector de pantalla y revisión restante. No se recibieron incidencias.

## Ajuste de alcance v1.9: cero JavaScript y formulario continuo
- El `<script>` de Checkout contradice la política del repositorio (`AGENTS.md`, D2); se elimina todo JavaScript.
- Las secciones de datos personales, dirección y pago quedan visibles dentro del mismo formulario. Se eliminan indicador, pasos y enlaces «Siguiente»/«Atrás»: no se simula un flujo por pasos.
- La validación será HTML nativa con `required`, tipos, `pattern`, `minlength` y `maxlength`. No habrá filtrado dinámico, formato automático de caducidad ni resumen personalizado; se indicarán formatos e instrucciones junto a cada campo.
- La caducidad se introduce manualmente en `MM/AA`. El navegador valida el formulario completo antes del envío a la confirmación estática.
- Se repitieron las pruebas de validación, orden de lectura y accesibilidad; el usuario confirma el funcionamiento y W3C sin errores.

## Ajustes de validación y presentación v2.0
- El Checkout queda como tres secciones continuas sin pasos ni navegación «Siguiente»/«Atrás»; el botón final se alinea a la derecha y se eliminan los bordes de las secciones.
- El número de tarjeta usa `inputmode="numeric"`, `pattern="[0-9]{14,19}"`, longitud máxima de 19 y longitud mínima de 14. HTML valida dígitos y longitud al enviar, pero no puede bloquear letras durante la escritura sin JavaScript.
- Se indican junto al campo las restricciones del número de tarjeta; el navegador mantiene sus mensajes de validación nativos.
- QA: build y diff-check correctos; usuario confirma funcionamiento y resultado limpio en W3C; comprobado que el navegador enfoca el primer control obligatorio inválido y que el patrón acepta/rechaza los valores previstos.
- PR #7 abierta a `develop` y revisión solicitada a Adrián (`adriangm23`). La PR aún no está fusionada; atender los comentarios antes de cerrar la revisión.

## Estructura HTML
```text
html[lang=es]
  body
    a.skip-link -> #contenido
    header + nav (idénticos a _plantilla.html)
    main#contenido
      h1 Finalizar compra
      Tres secciones visibles dentro de un único formulario
      p aviso de prototipo/no introducir datos reales
      form
        section#datos-personales
          heading + campos personales
        section#direccion-entrega
          heading + campos de dirección
        section#pago-tarjeta
          heading + campos de pago + botón «Finalizar compra»
      section resumen del pedido
    footer (idéntico a _plantilla.html)
  confirmacion-pedido.html (vista estática de confirmación simulada)
```

La confirmación es una página estática de demostración. No confirma que el formulario se haya validado o enviado; el texto debe decirlo claramente para no afirmar una operación inexistente.

## Diseño y responsive
- Mobile-first, usable desde 320 px sin scroll horizontal; verificar también 375, 768, 1024 y 1440 px.
- Secciones consecutivas dentro de un layout legible; resumen debajo en móvil y en columna lateral en escritorio si el espacio lo permite.
- No se usa `:target`: las tres secciones permanecen visibles simultáneamente.
- Usar tokens `@theme` y componentes existentes; no editar CSS compartido ni `css/styles.css` manualmente.

## Accesibilidad
- Mantener `lang="es"`, skip link, landmarks, foco visible y navbar/footer de plantilla.
- Un único `<h1>`, encabezados jerárquicos, secciones identificables y un solo `<form>`.
- Cada sección tendrá encabezado semántico; cada input tendrá `<label>` visible asociado.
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
4. Crear aviso, formulario único y las tres secciones continuas con campos especificados.
5. Presentar las tres secciones simultáneamente en flujo continuo, sin navegación artificial por pasos.
6. Añadir resumen estático y el enlace «Finalizar compra» a la confirmación estática; no enviar datos del formulario en URL ni afirmar que el pago se procesa.
7. Crear `confirmacion-pedido.html` con agradecimiento, aviso de tramitación simulada, número inventado y aclaración de que no se envía email real.
8. Verificar validación HTML nativa con controles vacíos e inválidos; explicar que la confirmación no procesa datos.
9. Ejecutar `npm run build`, `git diff --check` y skill `revisar-vista`; probar teclado y anchos acordados.
10. Abrir PR hacia `develop`, sin fusionar hasta revisión.

## Criterios de aceptación
- [x] Existe un único formulario con tres secciones con encabezados, IDs `datos-personales`, `direccion-entrega` y `pago-tarjeta`.
- [x] Las tres secciones están visibles simultáneamente; no hay indicador ni enlaces «Siguiente»/«Atrás».
- [x] Los campos requeridos tienen label visible, autocomplete y tipo apropiado.
- [x] Tarjeta, caducidad y CVC tienen pattern de dígitos/formato y `inputmode="numeric"`; email usa `type=email` y pattern.
- [x] El aviso indica no introducir datos reales; «Finalizar compra» es un enlace estático y no transmite campos.
- [x] `confirmacion-pedido.html` muestra `BR-2026-0042` y explica que no existe pedido real ni correo enviado.
- [x] Resumen estático: subtotal 166,33 €, IVA 33,27 €, total 199,60 €.
- [x] Metadatos propios y `noindex`; navbar/footer copiados de `_plantilla.html`.
- [x] Sin JavaScript: tres secciones visibles en flujo continuo y validación HTML nativa.
- [x] Sin filtrado dinámico ni resumen personalizado; formatos e instrucciones visibles junto a los campos.
- [x] Datos válidos permiten llegar a confirmación; no se serializan datos del checkout en la URL.
- [x] Márgenes laterales de inputs comprobados en desktop y móvil sin desbordamiento.
- [x] `npm run build` y `git diff --check` pasan; usuario confirma que las comprobaciones restantes de teclado, zoom al 200 %, lector de pantalla y revisión funcionan.
- [x] Usuario confirma resultado limpio del validador HTML para Checkout tras retirar `autocomplete` inválido de Dirección.

## Riesgos y limitaciones conocidas
- El flujo anterior de enlaces entre pasos fue retirado en v1.9. El formulario continuo valida todos los controles con las restricciones HTML nativas al finalizar.
- No existe backend de pago. Los campos de tarjeta solo son maqueta y no deben recibir datos reales.
- Sin backend no es posible generar un número único, tramitar el pedido ni enviar un correo. La pantalla de confirmación es fija y simulada; el texto no debe inducir a creer que esas acciones ocurrieron.
- Checkout no puede conectarse a un carrito dinámico mientras sigan vigentes las restricciones del brief.
- La validación del número de tarjeta se realiza al enviar; sin JavaScript, el patrón no impide escribir letras durante la entrada.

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
| 1.9 | 2026-12-01 | Alinear Checkout con la política sin JavaScript y reemplazar los pasos por secciones continuas con validación nativa |
| 2.0 | 2026-12-02 | Registrar ajustes visuales, validación de 14–19 dígitos, QA del navegador y resultado W3C confirmado |
| 2.1 | 2026-12-02 | Registrar PR #7 abierta y solicitud de revisión a Adrián; integración pendiente |

## QA de implementación
- Build: `npm run build` correcto; `git diff --check` sin errores.
- Diagnósticos del editor: sin errores en ambos HTML.
- Navegador: Checkout presenta las tres secciones continuas; el botón de finalizar queda alineado a la derecha y la confirmación presenta el número de ejemplo y las advertencias.
- Responsive: sin overflow horizontal comprobado con viewport 320, 375, 768, 1024 y 1440 px.
- QA anterior: márgenes y presentación se comprobaron; el filtrado y la validación personalizada descritos en resultados previos fueron retirados en v1.9.
- QA v1.9/v2.0: formulario continuo y validación nativa comprobados; usuario confirma datos sintéticos válidos, W3C limpio y funcionamiento general.
- Responsive: 320, 375, 768, 1024 y 1440 px sin overflow horizontal.
- Usuario confirma: teclado, zoom 200 %, lector de pantalla y demás comprobaciones funcionan.
- W3C: usuario confirma Checkout sin errores tras retirar `autocomplete` de Dirección; confirmación-pedido.html también reportada OK.
- PR: #7 abierta contra `develop`; revisión solicitada a `adriangm23`; no fusionada al actualizar este documento.
