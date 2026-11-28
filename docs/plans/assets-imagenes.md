# Plan: Imágenes del prototipo

**Versión:** 1.1 · **Estado:** aprobado
**Responsable:** Eric y Adrián · **Rama:** `chore/setup-proyecto` · **Fecha:** 2026-11-28

## Objetivo
Conseguir el hero y las 20 fotos de producto con un estilo visual coherente, optimizadas para PageSpeed y con su licencia registrada, antes de que cada uno empiece sus vistas.

## Referencias
- Brief: secciones 2 (marca), 7 (productos) y 11 (rendimiento)
- Fuentes: [Unsplash](https://unsplash.com) y [Pexels](https://www.pexels.com). Ambas permiten uso gratuito sin atribución obligatoria, pero aquí se registra igualmente

## Alcance
- Incluye: 1 hero (versiones desktop y móvil) y 20 productos (foto grande y miniatura).
- No incluye: fotos de modelos para otras secciones ni iconos (los iconos se dibujan en SVG).

## Dirección de arte (para que todo parezca de la misma marca)
- Producto solo (flat lay o en percha), **sin personas** en las fotos de producto.
- Fondo claro y neutro (blanco, crema o beige) y luz natural suave.
- Colores de las prendas acordes al nombre del producto.
- Sin logos ni marcas visibles en las prendas.
- Hero: persona o escena urbana parisina en tonos cálidos y neutros, con espacio libre a un lado para el texto.

## Especificaciones técnicas

| Tipo | Archivo | Tamaño | Ratio | Peso máximo |
|---|---|---|---|---|
| Hero desktop | `img/hero/hero-desktop.webp` | 1600×900 | 16:9 | 200 KB |
| Hero móvil | `img/hero/hero-movil.webp` | 800×1000 | 4:5 | 120 KB |
| Producto | `img/products/<categoría>/<slug>.webp` | 800×1000 | 4:5 | 100 KB |
| Miniatura | `img/products/<categoría>/<slug>-thumb.webp` | 400×500 | 4:5 | 30 KB |

- Formato WebP, calidad de 75 a 80.
- Los originales descargados van a `img/_originales/` (excluida de Git) con el nombre del slug: `camisa-lino-blanca.jpg`.

## Pasos de implementación
1. Buscar cada imagen con las búsquedas de la tabla (en inglés dan más resultados).
2. Descargar el original en tamaño mediano o grande a `img/_originales/<slug>.jpg`.
3. Registrar el enlace y el autor en la tabla de licencias.
4. Recortar a 4:5 (o a 16:9 el hero desktop), convertir a WebP y generar la miniatura.
5. Comprobar los pesos máximos y hacer commit: `feat(assets): añadir fotos de producto`.

## Lista de imágenes

| Slug | Búsqueda sugerida | `alt` propuesto (ajustar a la foto real) |
|---|---|---|
| `hero-desktop` / `hero-movil` | `paris street fashion neutral tones linen` | Decorativa si el texto del hero va en HTML (`alt=""`) |
| `camisa-lino-blanca` | `white linen shirt flat lay` | Camisa de lino blanca de manga larga |
| `camisa-oxford-azul` | `light blue oxford shirt folded` | Camisa Oxford azul cielo doblada |
| `sobrecamisa-pana-caramelo` | `corduroy overshirt brown` | Sobrecamisa de pana color caramelo |
| `camiseta-basica-cruda` | `cream cotton t-shirt flat lay` | Camiseta básica de algodón color crudo |
| `camisa-popelin-rayas` | `striped poplin shirt` | Camisa de popelín a rayas finas |
| `pantalon-chino-arena` | `beige chino pants flat lay` | Pantalón chino color arena |
| `vaquero-recto-indigo` | `indigo straight jeans folded` | Vaquero recto azul índigo |
| `pantalon-lino-oliva` | `olive linen trousers` | Pantalón de lino verde oliva |
| `pantalon-pinzas-antracita` | `charcoal pleated trousers` | Pantalón de pinzas gris antracita |
| `jogger-punto-negro` | `black jogger pants flat lay` | Jogger de punto negro |
| `zapatillas-piel-blancas` | `white leather sneakers minimal` | Zapatillas de piel blancas |
| `mocasines-ante-marron` | `brown suede loafers` | Mocasines de ante marrón |
| `botines-chelsea-negros` | `black chelsea boots` | Botines Chelsea de piel negra |
| `alpargatas-lona-cruda` | `canvas espadrilles` | Alpargatas de lona cruda con suela de yute |
| `zapatillas-lona-verde` | `green canvas sneakers` | Zapatillas de lona verde |
| `bolso-tote-lona` | `canvas tote bag natural` | Bolso tote de lona natural |
| `gorro-merino-gris` | `grey wool beanie` | Gorro de lana merino gris |
| `cinturon-piel-marron` | `brown leather belt` | Cinturón de piel marrón con hebilla metálica |
| `bufanda-cachemira-camel` | `camel cashmere scarf` | Bufanda de cachemira color camel |
| `gafas-sol-carey` | `tortoiseshell sunglasses` | Gafas de sol de acetato carey |

En las cards del catálogo, si el nombre del producto ya aparece como texto junto a la imagen, el `alt` puede ser más breve. Se decide en el plan de cada vista.

## Registro de licencias

| Slug | Fuente | URL de la foto | Autor |
|---|---|---|---|
| | | | |

## Criterios de aceptación
- [ ] 2 imágenes de hero y 20 productos, cada uno con su miniatura
- [ ] Todas en WebP, con el tamaño y el peso indicados
- [ ] Estilo coherente según la dirección de arte
- [ ] Registro de licencias completo
- [ ] Los originales no están en el repositorio

## Riesgos y limitaciones conocidas
- No siempre habrá una foto que encaje al 100 % con el nombre. Mejor ajustar el nombre del producto en el brief (con una PR) que usar una foto incoherente.

## Historial de cambios
| Versión | Fecha | Cambio |
|---|---|---|
| 1.0 | 2026-11-28 | Versión inicial |
| 1.1 | 2026-11-28 | Imágenes de producto en subcarpetas por categoría |
