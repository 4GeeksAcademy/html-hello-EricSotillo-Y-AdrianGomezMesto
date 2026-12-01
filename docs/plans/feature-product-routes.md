# Plan: Rutas de detalle por producto

**Versión:** 1.0 · **Estado:** borrador  
**Responsables:** Eric Sotillo y Adrián Gómez Mesto · **Rama:** `docs/product-route-contract` · **Fecha:** 2026-12-01

## Objetivo
Definir un contrato compartido y estable para enlazar cada SKU a su propia ficha de producto, compatible con el prototipo estático actual y con una futura migración a backend/CMS.

## Referencias
- Brief: secciones 3.2 (Catálogo), 3.3 (Vista de producto), 7 (catálogo/SKU), 8 (contratos entre vistas).
- `AGENTS.md`: stack sin JavaScript, ownership de las vistas y cambios compartidos en rama/PR propios.
- El contrato se aprueba como propuesta en esta rama; la integración requiere aprobación de Eric y Adrián según el encabezado del brief.
- Plan de Producto existente en la raíz: `Plan-Feature-Vista-Producto.md` (plan original de CAM-001).

## Alcance
- Incluye:
  - Definir la forma canónica `/producto/<SKU>/`, conservando SKU en mayúsculas tal como figura en el catálogo.
  - Definir su materialización estática como `producto/<SKU>/index.html`.
  - Especificar que enlaces de Home, Catálogo y Carrito usan la ruta correspondiente al SKU de cada card o línea.
  - Aclarar que cada ficha contiene los datos específicos del producto y que el prototipo no resuelve productos por query string.
  - Actualizar el brief compartido con el contrato y su historial de versión.
- No incluye:
  - Crear o mover páginas de producto; la implementación corresponde a Adrián en su rama/plan de Producto.
  - Añadir JavaScript, backend, CMS, redirecciones o reglas de reescritura.
  - Cambiar navbar, catálogo de productos o contratos del formulario producto→carrito.
  - Modificar `carrito.html` en esta rama.

## Diseño del contrato
- URL pública por producto: `/producto/<SKU>/` (ej.: `/producto/PAN-002/`).
- Archivo servido por el servidor estático actual: `producto/<SKU>/index.html`.
- En HTML estático no se usará `producto.html?producto=<SKU>` para seleccionar producto, ya que el navegador/servidor actual no cambia el documento a partir de ese parámetro.
- Cada URL debe presentar el contenido del SKU solicitado; no reutilizar una página CAM-001 con datos incongruentes.
- Un sistema futuro puede resolver estas mismas URLs de forma dinámica con plantilla y catálogo de datos, sin alterar los enlaces del sitio.

## Compatibilidad
`server.py` sirve rutas de archivos y directorios de forma estática, por lo que una petición a `/producto/PAN-002/` busca el `index.html` dentro de esa carpeta. La convención no requiere cambios al servidor si los archivos se crean con esa estructura.

## Accesibilidad y SEO
- Enlaces descriptivos y estables; cada ficha debe definir su propio `<title>`, descripción y contenido.
- No se cambia el idioma, la semántica ni los requisitos SEO compartidos del brief.

## Pasos
1. Aprobar este plan compartido (borrador propuesto a Eric y Adrián).
2. Actualizar `memory-bank/projectBrief.md` a versión 0.6, secciones de Catálogo, Vista de producto y contratos, incluyendo historial.
3. Revisar consistencia interna del brief y comprobar que el mapeo de ruta a archivo coincide con `server.py`.
4. Cambiar el estado del plan a aprobado y abrir PR desde `docs/product-route-contract` hacia `develop`; requiere revisión y aprobación de ambos responsables.
5. Tras integrar el contrato, Adrián actualiza su plan/implementación de Producto; Eric actualiza los enlaces del Carrito en su rama.

## Criterios de aceptación
- [ ] El brief especifica `/producto/<SKU>/` y el archivo estático `producto/<SKU>/index.html`.
- [ ] Se explica por qué `producto.html?producto=<SKU>` no sirve para cambiar contenido con el stack actual.
- [ ] Home, Catálogo y Carrito quedan identificados como consumidores del contrato.
- [ ] Se distingue claramente documentación del contrato frente a implementación de las fichas.
- [ ] El cambio se mantiene en la rama documental y no contiene archivos de las vistas de Eric o Adrián.

## Riesgos y limitaciones conocidas
- Las fichas no estarán disponibles hasta que Adrián las implemente; sus rutas pueden dar 404 antes de integrar ese trabajo.
- `SKU` en mayúsculas se conserva para alinearse con el catálogo del brief; la publicación futura debe respetar exactamente esa ruta o definir redirecciones antes de cambiar la convención.
- El plan original de Producto está en la raíz y no bajo `docs/plans/`; Adrián debe actualizarlo en su propio hito para reflejar el contrato nuevo.

## Historial de cambios
| Versión | Fecha | Cambio |
|---|---|---|
| 1.0 | 2026-12-01 | Plan inicial para acordar rutas estáticas de detalle por SKU |
