# Portafolio · Zaghit Aaron Prado Martinez

Portafolio personal de desarrollador Full Stack (PHP, Laravel, JavaScript, MySQL).
Sitio estático en un solo `index.html`, listo para GitHub Pages.

## Estructura

```
index.html            Página completa (HTML + CSS + JS)
img/foto.jpg          Foto de perfil
img/proyectos/*.jpg   Vistas previas de los proyectos
```

## Publicar en GitHub Pages

1. Crea un repositorio público llamado `Zaghit-Prado.github.io`.
2. Sube el contenido de esta carpeta (no la carpeta en sí) a la rama `main`.
3. En el repositorio: **Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `(root)`** y guarda.
4. En 1–2 minutos estará en `https://zaghit-prado.github.io/`.

## Editar

- Proyectos: cada uno es un bloque `<article class="card" data-cat="...">` dentro de `#proyectos`.
  Categorías: `saas`, `ecommerce`, `corporativo`, `otros`.
- Enlace de GitHub del pie de página: busca `id="github-link"` y pon tu usuario.
