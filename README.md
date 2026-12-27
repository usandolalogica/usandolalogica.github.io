# Usando la Lógica

Web personal de Matias Acu: reflexiones, análisis, imágenes y videos.
Continuación del respaldo del viejo sitio Weebly (2018) y del sitio en
WordPress.com (usandolalogica.wordpress.com).

Construida con [Astro](https://astro.build) (plantilla blog), en español,
estática y gratuita mediante GitHub Pages.

## Desarrollo local

```bash
npm install      # solo la primera vez
npm run dev      # servidor de desarrollo en http://localhost:4321/usandolalogica
```

## Compilar

```bash
npm run build    # genera el sitio estático en ./dist
npm run preview  # sirve el build en local para revisarlo
```

## Añadir una reflexión nueva

1. Crear un archivo `.md` o `.mdx` en `src/content/blog/` con este frente:

```md
---
title: 'Título de la reflexión'
description: 'Resumen corto para la lista y los buscadores.'
pubDate: 2026-12-26
heroImage: '../../assets/images/imagen.jpg'   # opcional
---
```

2. Para imágenes dentro del texto, usar MDX:

```mdx
import { Image } from 'astro:assets';
import miFoto from '../../assets/images/mi-foto.png';

<Image src={miFoto} alt="Descripción de la imagen" />
```

Las imágenes se optimizan automáticamente (WebP/AVIF) al compilar.

## Publicar en GitHub Pages (gratis)

1. Crear un repositorio en GitHub llamado `usandolalogica`.
2. En `astro.config.mjs`, reemplazar `USUARIO` por tu usuario de GitHub en `site`.
3. Subir el proyecto:

```bash
git remote add origin https://github.com/USUARIO/usandolalogica.git
git push -u origin main
```

4. En GitHub: **Settings → Pages → Source: GitHub Actions**.
5. El workflow `.github/workflows/deploy.yml` compila y publica solo en cada push.
   La web queda en `https://matacutec-maker.github.io/` (repo de usuario).

## Estructura

```
src/
├── assets/images/      # imágenes del sitio (se optimizan al compilar)
├ ├── components/       # BaseHead, Header, Footer, etc.
├ ├── content/blog/     # las reflexiones (.md / .mdx)
├ ├── layouts/          # BlogPost.astro
├ ├── pages/            # index, about, blog/[slug], rss.xml
└── styles/global.css   # tema claro/oscuro automático
```