---
name: crear-plan
description: Crea o actualiza un plan versionado en docs/plans/ antes de implementar una funcionalidad o modificarla. Usar siempre antes de escribir código de una vista o hito nuevo, y antes de cambiar algo ya planificado.
---

# Crear o actualizar un plan

## Plan nuevo

1. Lee `memory-bank/projectBrief.md` y localiza la sección de la funcionalidad.
2. Crea `docs/plans/feature-<nombre>.md` (kebab-case) con la plantilla de abajo, en la versión `1.0` y con estado `borrador`.
3. Rellena cada sección con datos concretos del brief. Lo que no esté en el brief, márcalo como `[PREGUNTA]` y consúltalo.
4. Pide aprobación. Al aprobarse, cambia el estado a `aprobado` y haz el commit: `docs(plans): crear plan de <nombre> v1.0`.
5. Solo entonces se implementa, siguiendo los pasos del plan en orden.

## Modificar un plan existente

1. **No toques el código todavía.**
2. Sube la versión: `1.0` → `1.1` si es un cambio menor o un añadido, y `1.x` → `2.0` si cambia el enfoque.
3. Edita las secciones afectadas y añade una fila al **Historial de cambios**.
4. Haz el commit: `docs(plans): actualizar plan de <nombre> a v1.1`.
5. Implementa el cambio a partir del plan actualizado.

Git guarda las versiones anteriores, así que no crees copias (`-v2.md`).

## Plantilla

```markdown
# Plan: <Nombre de la funcionalidad>

**Versión:** 1.0 · **Estado:** borrador | aprobado | en curso | hecho
**Responsable:** <nombre> · **Rama:** feature/<nombre> · **Fecha:** AAAA-MM-DD

## Objetivo
Una o dos frases: qué se construye y para qué.

## Referencias
- Brief: sección X.X
- Contratos afectados: (por ejemplo, "Añadir al carrito", navbar/footer)

## Alcance
- Incluye: ...
- No incluye: ...

## Estructura HTML
Esquema de landmarks y secciones (header, main > section..., footer) y encabezados.

## Diseño y responsive
Comportamiento en móvil, tablet y escritorio. Tokens y componentes que se usan.

## Accesibilidad
Puntos específicos de esta vista (formularios, tablas, foco, alt, etc.).

## SEO y Schema.org
title, description y JSON-LD si aplica.

## Pasos de implementación
1. Paso pequeño y verificable
2. ...

## Criterios de aceptación
- [ ] ...
- [ ] Pasa la skill revisar-vista

## Riesgos y limitaciones conocidas
...

## Historial de cambios
| Versión | Fecha | Cambio |
|---|---|---|
| 1.0 | AAAA-MM-DD | Versión inicial |
```
