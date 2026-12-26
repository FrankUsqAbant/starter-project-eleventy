# Eleventy Starter · Detalles del proyecto

[← Volver al inicio](https://github.com/FrankUsqAbant/starter-project-eleventy#readme) · [Ver el sitio](https://frankusqabant.github.io/starter-project-eleventy/)

Una plantilla para empezar un sitio con Eleventy (11ty): se escribe en Markdown y sale una página ya diseñada, lista para GitHub Pages.

## Qué trae

- **Blog por categorías:** libros y películas, con buscador y filtros al instante.
- **Tema claro y oscuro:** respeta el del equipo y recuerda el que se elige.
- **Barra de lectura:** muestra cuánto falta para terminar un artículo.
- **Imágenes en WebP** y páginas sin código de más.

## Escribir un artículo

Crea un archivo en `code/`, por ejemplo `code/pelicula-4.md`:

```markdown
---
layout: layout-post.njk
title: Título del artículo
description: Una frase que lo resuma.
tags: ["blog", "peliculas"]
date: "2026-01-15"
---

El texto va aquí, en Markdown.
```

Con la etiqueta `libros` o `peliculas` aparece solo en el blog, en su filtro y en la barra lateral.

## Usarla

```bash
npm install
npm run start     # la ves mientras escribes, en localhost:7777
npm run deploy    # deja el sitio listo en docs/
```

## Qué hay aquí

```
code/             lo que se edita: páginas, artículos, estilos e imágenes
code/_includes/   cabecera, menú, pie y diseños
docs/             el sitio ya armado, lo que publica GitHub Pages
.eleventy.js      configuración
.github/assets/   portada animada, foto y esta página
```

## Licencia

[MIT](../../LICENSE)
