# Plan: Imágenes del prototipo

**Versión:** 1.2 · **Estado:** hecho
**Responsable:** Eric y Adrián · **Rama:** `chore/setup-proyecto` · **Fecha:** 2026-11-28

## Objetivo
Conseguir el hero y las 20 fotos de producto con un estilo visual coherente, optimizadas para PageSpeed y con su licencia registrada, antes de que cada uno empiece sus vistas.

## Referencias
- Brief: secciones 2 (marca), 7 (productos) y 11 (rendimiento)
- Fuente: [Unsplash](https://unsplash.com), solo fotos gratuitas ([Licencia Unsplash](https://unsplash.com/license): uso comercial libre y sin atribución obligatoria). Aquí se registra igualmente la autoría. No se ha usado ninguna foto de Unsplash+ (de pago)

## Alcance
- Incluye: 1 hero (versiones desktop y móvil) y 20 productos (foto grande y miniatura).
- No incluye: fotos de modelos para otras secciones ni iconos (los iconos se dibujan en SVG).

## Dirección de arte
- Prioridad para fotos de producto sobre fondo claro y neutro, con luz natural.
- Cuando no había foto de producto sola, se ha usado una con modelo en tonos neutros (sobrecamisa, chino, pantalones, gorro, bufanda y gafas).
- Colores de las prendas acordes al nombre del producto. Por eso se renombraron 2 productos (ver historial).
- Hero: calle de París con edificios haussmannianos y ciclista. El texto del hero va en HTML, no sobre la foto.

## Especificaciones técnicas

| Tipo | Archivo | Tamaño | Ratio | Peso máximo |
|---|---|---|---|---|
| Hero desktop | `img/hero/hero-desktop.webp` | 1600×900 | 16:9 | 200 KB |
| Hero móvil | `img/hero/hero-movil.webp` | 800×1000 | 4:5 | 120 KB |
| Producto | `img/products/<categoría>/<slug>.webp` | 800×1000 | 4:5 | 100 KB |
| Miniatura | `img/products/<categoría>/<slug>-thumb.webp` | 400×500 | 4:5 | 30 KB |

- Formato WebP. Recorte y conversión hechos por el CDN de Unsplash (`?w=…&h=…&fit=crop&fm=webp&q=…`), con la calidad bajada en cada foto hasta cumplir el peso.
- **Excepción:** `vaquero-recto-indigo.webp` pesa 118 KB incluso a calidad 30 (la textura del denim no comprime más). Las alternativas probadas pesaban más todavía.

## Imágenes y `alt` propuesto

El `alt` describe la foto real. En las cards, si el nombre ya aparece como texto del enlace, la imagen puede llevar `alt=""` (ver `_componentes.html`).

| Archivo | `alt` propuesto |
|---|---|
| `img/hero/hero-desktop.webp`, `hero-movil.webp` | `alt=""` (decorativa: el mensaje está en el HTML del hero) |
| `camisas/camisa-lino-blanca` | Camisa de lino blanca de manga corta colgada en una percha |
| `camisas/camisa-oxford-azul` | Camisa Oxford azul cielo en una percha sobre fondo claro |
| `camisas/sobrecamisa-pana-caramelo` | Hombre con sobrecamisa de pana color caramelo |
| `camisas/camiseta-basica-cruda` | Camiseta básica de color crudo colgada en una percha |
| `camisas/camisa-popelin-rayas` | Camisa de rayas azules y blancas colgada junto a otras prendas |
| `pantalones/pantalon-chino-arena` | Hombre con pantalón chino color arena y camisa blanca |
| `pantalones/vaquero-recto-indigo` | Vaqueros azules doblados sobre fondo blanco |
| `pantalones/pantalon-lino-oliva` | Pantalón ancho verde oliva combinado con camiseta blanca |
| `pantalones/pantalon-pinzas-antracita` | Pantalón de vestir oscuro con cinturón negro |
| `pantalones/jogger-punto-negro` | Jogger negro de punto visto de espaldas |
| `calzado/zapatillas-piel-blancas` | Zapatillas blancas de piel sostenidas en la mano |
| `calzado/mocasines-ante-marron` | Mocasín marrón con hebilla metálica |
| `calzado/botines-chelsea-marrones` | Botines Chelsea de piel marrón sobre madera |
| `calzado/alpargatas-lona-mostaza` | Alpargatas de lona mostaza junto a un sombrero de paja |
| `calzado/zapatillas-lona-verde` | Zapatillas de lona verde salvia con flores amarillas |
| `accesorios/bolso-tote-lona` | Bolso tote de lona color tostado sobre fondo gris |
| `accesorios/gorro-merino-gris` | Persona con gorro de lana gris, en blanco y negro |
| `accesorios/cinturon-piel-marron` | Cinturones de piel trenzada marrón enrollados |
| `accesorios/bufanda-cachemira-camel` | Mujer con abrigo y bufanda color camel |
| `accesorios/gafas-sol-carey` | Mujer con gafas de sol de montura carey |

## Registro de licencias

Todas las fotos: Unsplash, [Licencia Unsplash](https://unsplash.com/license). Autor según el nombre de archivo de descarga de Unsplash.

| Archivo | Foto | Autor |
|---|---|---|
| `hero/hero-*` | https://unsplash.com/photos/pRAsuSgMP5g | emmanuel-acua |
| `camisa-lino-blanca` | https://unsplash.com/photos/S4f4apZd-hA | tian-dayong |
| `camisa-oxford-azul` | https://unsplash.com/photos/HGqPrIJAOBY | neakasa |
| `sobrecamisa-pana-caramelo` | https://unsplash.com/photos/UfS-O0lerZY | alessia-c_jpg |
| `camiseta-basica-cruda` | https://unsplash.com/photos/fiA7sq2PdnQ | jonathan-mattson |
| `camisa-popelin-rayas` | https://unsplash.com/photos/rJ2kw0zlA-o | mathias-reding |
| `pantalon-chino-arena` | https://unsplash.com/photos/9GqMLuNFWCw | faizan-bhadarka |
| `vaquero-recto-indigo` | https://unsplash.com/photos/u-TajA5X5rg | tuananh-blue |
| `pantalon-lino-oliva` | https://unsplash.com/photos/qxXNndu5_Hc | engin-akyurt |
| `pantalon-pinzas-antracita` | https://unsplash.com/photos/WNYmTVGVDhA | ramses-cervantes |
| `jogger-punto-negro` | https://unsplash.com/photos/ZpKpUPIHZA0 | engin-akyurt |
| `zapatillas-piel-blancas` | https://unsplash.com/photos/PUw24-taMKc | ervan-m-wirawan |
| `mocasines-ante-marron` | https://unsplash.com/photos/8OT4sZv8pwc | janay-peters |
| `botines-chelsea-marrones` | https://unsplash.com/photos/ju-B5nlGXzE | husien-bisky |
| `alpargatas-lona-mostaza` | https://unsplash.com/photos/OrubLvISGZc | apostolos-vamvouras |
| `zapatillas-lona-verde` | https://unsplash.com/photos/u5NP0UO1rKo | moon-moons |
| `bolso-tote-lona` | https://unsplash.com/photos/1Pgq9ZpIatI | kelly-sikkema |
| `gorro-merino-gris` | https://unsplash.com/photos/6b9Op_FLI_0 | jonathan-sanchez |
| `cinturon-piel-marron` | https://unsplash.com/photos/rH16wMV8ImM | saeed-karimi |
| `bufanda-cachemira-camel` | https://unsplash.com/photos/IithPUsncOk | mina-rad |
| `gafas-sol-carey` | https://unsplash.com/photos/XYk9SSii-AI | sadiq-abdulmalik |

## Criterios de aceptación
- [x] 2 imágenes de hero y 20 productos, cada uno con su miniatura
- [x] Todas en WebP y con el tamaño indicado; pesos dentro del límite salvo la excepción documentada
- [x] Estilo coherente (con las salvedades de la dirección de arte)
- [x] Registro de licencias completo
- [x] Los originales no están en el repositorio (se descargaron ya optimizados)

## Historial de cambios
| Versión | Fecha | Cambio |
|---|---|---|
| 1.0 | 2026-11-28 | Versión inicial |
| 1.1 | 2026-11-28 | Imágenes de producto en subcarpetas por categoría |
| 1.2 | 2026-11-28 | Fotos descargadas de Unsplash. CAL-003 pasa a "Botines Chelsea marrones" y CAL-004 a "Alpargatas de lona mostaza" para coincidir con las fotos. `alt` ajustados a las fotos reales y registro de licencias |
