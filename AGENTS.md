# AGENTS.md

Instrucciones para cualquier agente de IA (y persona) que trabaje en este repositorio.

## Fuentes de verdad

Léelas **antes** de escribir código, en este orden:

1. `memory-bank/projectBrief.md`: marca, alcance, lineamientos comunes y contratos entre vistas.
2. `docs/plans/feature-<nombre>.md`: el plan de la funcionalidad en curso.

Si algo no está en el brief o en el plan, **pregunta antes de inventarlo**.

## Stack permitido

- **HTML semántico + Tailwind CSS v4.** Nada más.
- **Prohibido:** JavaScript (ni `<script>` ni atributos `on*`), React u otros frameworks, el CDN de Tailwind y otras librerías CSS.
- La configuración del diseño vive en `src/input.css` (`@theme`). No crees `tailwind.config.js`.
- **Idioma: todo el contenido en español.** No crees traducciones, carpetas de idioma ni selector de idioma: la traducción solo se hará si el equipo la aprueba al final y existe el plan `docs/plans/feature-idiomas.md`.
- `css/styles.css` es un archivo generado: no lo edites a mano.

## Comandos

```bash
npm install          # una vez, tras clonar
npm run dev          # recompila el CSS al guardar
npm run build        # CSS final minificado (obligatorio antes de cada commit con cambios de estilo)
uv run --with flask server.py   # servidor local en http://localhost:3000
```

## Regla principal: primero el plan

1. Ninguna funcionalidad se implementa sin un plan en `docs/plans/` (skill `crear-plan`).
2. Para cambiar algo ya planificado, **primero se actualiza el plan** (se sube la versión y se registra en el historial) y después se implementa **a partir del plan**.
3. Si la implementación se aparta del plan, para y avisa.

## Propiedad de archivos

| Archivos | Responsable |
|---|---|
| `index.html`, `catalogo.html`, `producto.html` | Adrián |
| `carrito.html`, `checkout.html` | Eric |
| `src/input.css`, `_plantilla.html`, `_componentes.html`, `memory-bank/`, `AGENTS.md`, `.agents/`, `.github/` | Compartidos |

- Edita **solo** los archivos de la vista en la que trabajas.
- Los archivos compartidos se cambian en una rama y una PR propias, sin mezclarlos con el trabajo de una vista.
- Para crear una vista, copia `_plantilla.html`. Los componentes (botones, cards, campos) se copian **tal cual** desde `_componentes.html`.
- La navbar y el footer se copian **tal cual** desde `_plantilla.html`. Si hay que cambiarlos, se cambian en la plantilla y en las 5 vistas en la misma PR.

## Git

- Base de trabajo: `develop`. **Nunca** se hace commit ni push directo a `main` ni a `develop`.
- Una rama por hito, que sale de `develop` actualizado:
  - `feature/<nombre>`: funcionalidad o vista (`feature/carrito`)
  - `fix/<nombre>`: corrección (`fix/contraste-footer`)
  - `docs/<nombre>`: solo documentación (`docs/brief-marca`)
  - `chore/<nombre>`: configuración y mantenimiento (`chore/setup-proyecto`)
- Antes de abrir la PR: `git pull origin develop`, resolver conflictos y `npm run build`.
- Prohibido `git push --force` en ramas compartidas. No reescribas el trabajo del otro sin acuerdo.
- Conflictos en `css/styles.css`: no se resuelven a mano. Acepta cualquier versión y ejecuta `npm run build`.
- El merge final es `develop` → `main`, mediante una PR, cuando el proyecto está terminado.

### Commits: Conventional Commits

Formato: `<tipo>(<ámbito>): <descripción>`

- **Tipo y ámbito** en inglés y minúsculas. **Descripción** en español, en imperativo, sin punto final y de 72 caracteres como máximo.
- Un cambio lógico por commit.

| Tipo | Cuándo | Ejemplo |
|---|---|---|
| `feat` | Nueva funcionalidad o sección visible | `feat(carrito): añadir tabla de productos` |
| `fix` | Corrección de un error | `fix(checkout): asociar label al campo de email` |
| `docs` | Documentación, planes y brief | `docs(plans): crear plan del checkout v1.0` |
| `style` | Formato del código sin cambiar el resultado (indentación, orden de clases). **No** es para cambios visuales: esos son `feat` o `fix` | `style(home): ordenar atributos` |
| `refactor` | Reestructurar sin cambiar lo que se ve | `refactor(producto): extraer card a la plantilla` |
| `perf` | Rendimiento | `perf(home): convertir el hero a webp` |
| `chore` | Configuración, dependencias, estructura y CSS generado | `chore: configurar Tailwind v4` |

Ámbitos habituales: `home`, `catalogo`, `producto`, `carrito`, `checkout`, `layout` (navbar, footer, plantilla), `theme` (tokens), `brief`, `plans`, `assets`.

### Pull requests

- Siempre hacia `develop` (salvo la PR final, de `develop` a `main`).
- Título con el mismo formato que un commit: `feat(carrito): vista completa del carrito`.
- Cuerpo según `.github/pull_request_template.md` (skill `crear-pr`), con los pasos para probarla en local y los anchos de pantalla probados. **Sin imágenes** en el cuerpo de la PR.
- La revisa y aprueba la otra persona antes del merge.

## Calidad mínima de cada vista

Antes de abrir una PR, pasa la skill `revisar-vista`. Resumen:

- **Semántica:** `<header>`, `<nav>`, `<main>`, `<footer>`, un único `<h1>`, encabezados en orden y `<form>`, `<fieldset>` y `<table>` donde corresponda.
- **Accesibilidad WCAG 2.2 AA:** skip link, foco visible y no tapado, zonas clicables de 24×24 px como mínimo, labels visibles, `alt` correctos, contraste 4.5:1 y todo usable con teclado.
- **Responsive:** sin scroll horizontal desde 320 px. Mobile-first (`sm:`, `md:`, `lg:`).
- **SEO:** `<title>` y `<meta name="description">` únicos, y el JSON-LD de Schema.org que indica el brief.
- **Tailwind:** solo tokens de `@theme`, sin valores arbitrarios de color (`text-[#333]`).
- **Rendimiento:** imágenes WebP con `width` y `height`, `loading="lazy"` excepto en el hero.

## Convenciones de nombres

- Archivos, carpetas, `id` y `name` en kebab-case y minúsculas: `direccion-entrega`, `camisa-lino-blanca.webp`.
- Imágenes de producto: `img/products/<categoría>/<slug>.webp` y `<slug>-thumb.webp` (`camisas`, `pantalones`, `calzado`, `accesorios`).
- El nombre de cada imagen es **el slug del producto en el brief**. Si se renombra un producto, en la misma PR se renombran su imagen y su miniatura, se actualizan todas sus referencias en el HTML y se registra el cambio en `docs/plans/assets-imagenes.md`.
- SKU: `CATEGORÍA-NNN` (`CAM-001`).

## Skills del proyecto

Procedimientos en `.agents/skills/`. Úsalos cuando la tarea coincida:

| Skill | Cuándo |
|---|---|
| `.agents/skills/crear-plan/SKILL.md` | Antes de implementar una funcionalidad, o para modificar un plan existente |
| `.agents/skills/revisar-vista/SKILL.md` | Antes de hacer commit del trabajo terminado de una vista o de abrir su PR |
| `.agents/skills/crear-pr/SKILL.md` | Para abrir una pull request |

## Estilo de trabajo del agente

- Pasos pequeños e incrementales: implementa, comprueba en el navegador y continúa.
- No añadas nada fuera del plan (ni funcionalidades extra, ni dependencias, ni archivos que nadie ha pedido).
- Ante un error, identifica la causa antes de corregir. No apliques parches a ciegas.
- Sin emojis en el código.
