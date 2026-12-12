---
title: 'SEO Técnico 100% Automatizado en Astro: Sitemap, RSS, robots.txt y Fuentes Locales'
description: 'Cómo alcanzar 100/100 en SEO y Performance de Lighthouse automatizando URLs canónicas, Open Graph, /rss.xml, /robots.txt dinámico y precarga de fuentes locales en Astro 7.'
pubDate: 'Dec 05 2026'
heroImage: '../../assets/blog-seo-tecnico.webp'
tags: ['astro', 'web-performance']
---

El SEO técnico suele degradarse por olvidos manuales: un `robots.txt` con un dominio antiguo *hardcodeado*, un artículo nuevo que nunca llegó al feed RSS, o fuentes externas de Google Fonts que bloquean el primer pintado en redes móviles.

En Astro 7 podemos automatizar **el 100 % de la infraestructura SEO en tiempo de compilación**, de modo que agregar un nuevo artículo `.md` actualice automáticamente el sitio, el sitemap, el feed RSS y las tarjetas sociales.

## 1. Centralizar `<head>` en `BaseHead.astro`

Un único componente `src/components/BaseHead.astro` (invocado desde `BaseLayout.astro`) garantiza consistencia absoluta en todas las rutas:

```astro
---
import type { ImageMetadata } from "astro";
import FallbackImage from "../assets/og-default.jpg";
import { Font } from "astro:assets";

const canonicalURL = new URL(Astro.url.pathname, Astro.site);
const { title, description, image = FallbackImage } = Astro.props;
const imageURL = new URL(image.src, Astro.site);
---

<link rel="icon" type="image/png" sizes="64x64" href="/favicon.png" />
<link rel="apple-touch-icon" sizes="180x180" href="/apple-touch-icon.png" />
<link rel="sitemap" href="/sitemap-index.xml" />
<link rel="alternate" type="application/rss+xml" title={SITE_TITLE} href={new URL("rss.xml", Astro.site)} />
<Font cssVariable="--font-atkinson" preload />
<link rel="canonical" href={canonicalURL} />
```

Tres decisiones clave aquí:
* **URLs absolutas con `Astro.site`:** Open Graph (`og:image`) y Twitter Cards (`summary_large_image`) exigen rutas absolutas (`https://...`); si una página no define portada, cae automáticamente en `og-default.jpg`.
* **URL canónica (`rel="canonical"`):** evita penalizaciones por contenido duplicado entre parámetros de consulta o dominios de *preview*.
* **Auto-descubrimiento:** los navegadores y rastreadores encuentran el sitemap y el feed RSS desde el `<head>`.

## 2. Fuente local con `fontProviders.local()` y `<Font preload />`

Cargar tipografías desde servidores externos añade resolución DNS, negociación TLS y riesgo de saltos de diseño (**CLS**). En `astro.config.mjs` registramos los `.woff` locales de **Atkinson Hyperlegible**:

```js
fonts: [
  {
    provider: fontProviders.local(),
    name: "Atkinson",
    cssVariable: "--font-atkinson",
    fallbacks: ["sans-serif"],
    options: {
      variants: [
        { src: ["./src/assets/fonts/atkinson-regular.woff"], weight: 400, style: "normal", display: "swap" },
        { src: ["./src/assets/fonts/atkinson-bold.woff"], weight: 700, style: "normal", display: "swap" },
      ],
    },
  },
]
```

Con `<Font cssVariable="--font-atkinson" preload />`, Astro genera el `@font-face` y las etiquetas `<link rel="preload">` desde tu propio dominio sin dependencias externas.

## 3. `robots.txt` dinámico prerenderizado (`src/pages/robots.txt.ts`)

En vez de escribir un archivo estático en `public/robots.txt` con una URL fija que queda obsoleta si cambias de dominio, creamos un endpoint prerenderizado:

```ts
import type { APIRoute } from "astro";

export const prerender = true;

export const GET: APIRoute = ({ site }) => {
  const sitemapURL = new URL("sitemap-index.xml", site);
  const body = `User-agent: *\nAllow: /\n\nSitemap: ${sitemapURL.href}\n`;

  return new Response(body, {
    headers: { "Content-Type": "text/plain; charset=utf-8" },
  });
};
```

Al llevar `export const prerender = true`, se compila como archivo estático en `dist/client/robots.txt` (0 invocaciones serverless para bots) pero hereda dinámicamente el dominio real de `astro.config.mjs`.

## 4. Sitemap y Feed RSS sincronizados con Content Collections

* **`@astrojs/sitemap`** escanea todas las rutas estáticas en cada `pnpm build` y emite `sitemap-index.xml` y `sitemap-0.xml` automáticamente.
* **`src/pages/rss.xml.js`** lee `getCollection('blog')`, ordena cronológicamente y genera `/rss.xml` con `@astrojs/rss`, incluyendo `<language>es-ES</language>` y `categories: post.data.tags ?? []`.
* Además, cada etiqueta genera su propia *landing* estática indexable (`/blog/tags/[tag]/`) y `Pagination.astro` incluye `rel="prev"` y `rel="next"`.

## Conclusión

Cuando el SEO vive en código tipado y endpoints prerenderizados en lugar de archivos manuales, mantener un **100/100 en Lighthouse SEO** deja de ser una tarea repetitiva y se convierte en una garantía automática de cada build.
