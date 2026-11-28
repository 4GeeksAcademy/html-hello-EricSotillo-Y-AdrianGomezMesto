---
name: crear-pr
description: Prepara y abre una pull request profesional hacia develop, con un título de Conventional Commits y la descripción según la plantilla del repositorio. Usar cuando una rama esté lista para integrarse.
---

# Crear una pull request

## 1. Preparar la rama
1. Comprueba que estás en la rama correcta y que no hay cambios sin commit (`git status`).
2. Revisa que todos los commits siguen Conventional Commits (`git log --oneline develop..HEAD`).
3. Trae lo último de develop: `git pull origin develop`. Si hay conflictos, resuélvelos (en `css/styles.css`, con `npm run build`) y verifica que todo sigue funcionando.
4. Ejecuta `npm run build`. Si cambia `css/styles.css`, haz commit: `chore: regenerar css`.
5. Pasa la skill `revisar-vista` sobre las vistas modificadas.

## 2. Redactar la PR
- **Base:** `develop` (solo la PR final va de `develop` a `main`).
- **Título:** `<tipo>(<ámbito>): <descripción>`. Ejemplo: `feat(carrito): vista completa del carrito`.
- **Cuerpo:** rellena **todas** las secciones de `.github/pull_request_template.md`:
  - Resumen: qué y por qué, en 2 o 3 frases.
  - Cambios: lista concreta por archivo o sección.
  - Plan: enlace a `docs/plans/...` y versión implementada.
  - Cómo probar: pasos exactos para verlo en local y anchos de pantalla probados.
- **Sin imágenes** en el cuerpo de la PR: quien revisa lo comprueba en local.
  - Checklist marcado con honestidad. Lo que no se cumpla se explica en "Notas".

## 3. Publicar
```bash
git push -u origin <rama>
gh pr create --base develop --title "<título>" --body-file <archivo-con-el-cuerpo>
```
Sin GitHub CLI, abre la PR desde la web de GitHub (la plantilla se carga sola).

## 4. Después
- Asigna como revisor a la otra persona del equipo.
- Responde a cada comentario con un commit de corrección (`fix(...)`) o con una explicación.
- El merge lo hace quien revisa, una vez aprobada.
