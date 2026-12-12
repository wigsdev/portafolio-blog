---
title: 'Islas Preact y Slots Estáticos: Cómo Filtrar un Blog Paginado en Menos de 1 ms'
description: 'Diseño de una arquitectura híbrida en Astro 7 que combina paginación estática, serialización ligera, getImage() de Sharp y una única isla Preact en modo dual.'
pubDate: 'Dec 09 2026'
heroImage: '../../assets/blog-preact-slots.webp'
tags: ['astro', 'typescript', 'web-performance']
---

Al diseñar el catálogo de un blog técnico surge una tensión clásica de arquitectura:

* Queremos **paginación estática (`/blog/`, `/blog/2/`)** para mantener un DOM liviano y URLs limpias para SEO.
* Pero cuando el usuario escribe en el buscador o selecciona una etiqueta, **espera buscar sobre el 100 % de los artículos**, no solo sobre los 6 visibles en la página actual.

Si un lector busca `"Python"` en la página 1 y el buscador responde *"0 resultados"* porque ese artículo estaba en la página 2, el buscador está roto desde el punto de vista de UX.

## El patrón Modo Dual: `BlogCard.astro` + `BlogFilterIsland.tsx` + `BlogCardItem.tsx`

En lugar de convertir todo el sitio en una SPA, aislamos la interactividad en **una única isla Preact (~3 KB)** hidratada con `client:load`, manteniendo el resto del sitio en **0 KB de JavaScript**:

```text
src/pages/blog/[...page].astro (Build time)
 ├── Página 1: tarjeta destacada ──▶ BlogCard.astro (0 JS, <Image loading="eager" />)
 ├── getImage() (Sharp 640×360 WebP + avatar 1x/2x) ──▶ PostItem[] JSON
 └── <BlogFilterIsland client:load posts={100%} initialPosts={página actual}>
       ├── <Pagination page={page} />  (HTML estático pasado como children)
       └── Grilla reactiva ──────────▶ BlogCardItem.tsx (Preact)
```

### ¿Por qué existen `BlogCard.astro` y `BlogCardItem.tsx`?

En Astro, los componentes `.astro` solo se ejecutan en servidor/build. Cuando estás en `/blog/` (página 1) y buscas un artículo que vive en `/blog/2/`, **esa tarjeta no existía en el DOM inicial**: Preact necesita construir el nuevo `<article>` al vuelo en el navegador a partir de un objeto JSON liviano (`PostItem`).

Por eso:
* **`BlogCard.astro`** se encarga en **0 JS** de todas las vistas estáticas: Home (`/`), portada destacada de `/blog/`, páginas de etiquetas (`/blog/tags/[tag]/`) y artículos relacionados.
* **`BlogCardItem.tsx`** vive exclusivamente dentro de `BlogFilterIsland.tsx` para pintar resultados reactivos en `< 1 ms`.

## Paridad total de imágenes con `getImage()` de `astro:assets`

Un error muy común al pasar imágenes a una isla Preact/React es serializar `post.data.heroImage?.src` directamente o usar rutas de `public/`. Eso sirve la imagen original sin redimensionar por Sharp.

La API oficial **`getImage()` de `astro:assets`** resuelve esto en tiempo de compilación dentro de `src/pages/blog/[...page].astro`:

```ts
import { getImage } from "astro:assets";
import authorAvatar from "../../assets/foto.jpg";

const optimizedAvatar = await getImage({
  src: authorAvatar,
  width: 20,
  height: 20,
  densities: [1, 2],
  format: "webp",
});

const optimizedHero = post.data.heroImage
  ? await getImage({
      src: post.data.heroImage,
      width: 640,
      height: 360,
      format: "webp",
    })
  : null;
```

El impacto medido en el build es contundente: las portadas pasan de ~70 KB a **15–30 KB WebP `640×360`**, y el avatar del autor baja de `24 KB` (`/foto.jpg`) a **238 bytes (`1x`) / 504 bytes (`2x`)**, logrando paridad exacta con `<Image />`.

## Pasar HTML estático (`Pagination.astro`) como `children` de una isla

Preact no puede importar `Pagination.astro`, pero Astro permite anidar componentes estáticos dentro de una isla como *slot*:

```astro
<BlogFilterIsland
  client:load
  posts={postsParaIsla}
  tags={uniqueTags}
  initialPosts={postsEstaticos.map((p) => p.id)}
>
  <Pagination page={page} />
</BlogFilterIsland>
```

Dentro de `BlogFilterIsland.tsx`, el filtrado en modo dual ocurre en un solo `useMemo`:

```tsx
const filteredPosts = useMemo(() => {
  const query = searchQuery.trim().toLowerCase();
  const isFiltered = selectedTag !== "all" || query.length > 0;

  if (!isFiltered && initialPosts && initialPosts.length > 0) {
    return posts.filter((p) => initialPosts.includes(p.id));
  }

  return posts.filter((post) => {
    const matchesTag = selectedTag === "all" || post.tags.includes(selectedTag);
    if (!matchesTag) return false;
    if (!query) return true;
    return (
      post.title.toLowerCase().includes(query) ||
      post.description.toLowerCase().includes(query)
    );
  });
}, [posts, selectedTag, searchQuery]);
```

Y al final del componente, una sola línea sincroniza la paginación estática:

```tsx
{selectedTag === "all" && !searchQuery.trim() && children}
```

Sin filtros, el usuario navega entre `/blog/` y `/blog/2/` con HTML puro; en cuanto escribe o elige un tag, la paginación se oculta y la búsqueda cubre todo el catálogo en menos de 1 milisegundo.

## ¿Cuándo evolucionar esta arquitectura?

Para blogs de **10 a ~200 artículos**, serializar únicamente metadatos (`PostItem[]`, nunca el cuerpo Markdown) pesa apenas unos pocos kilobytes y supera en velocidad a cualquier API remota. Si el catálogo superara los miles de artículos, basta con conectar **Pagefind** o un endpoint `/api/search` manteniendo intactos `BlogFilterIsland.tsx` y `BlogCardItem.tsx`.
