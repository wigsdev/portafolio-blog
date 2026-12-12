---
title: 'Adaptador Dual en Astro: Probar SSR en Local con Node y Desplegar en Vercel Serverless'
description: 'Cómo configurar astro.config.mjs para mantener 95% SSG en Edge CDN, 5% SSR bajo demanda y paridad real entre entorno local y producción.'
pubDate: 'Dec 08 2026'
heroImage: '../../assets/blog-dual-adapter.webp'
tags: ['astro', 'arquitectura']
---

Al combinar rutas estáticas (**SSG**) con una ruta bajo demanda (**SSR**, como `/contacto/` con Astro Actions), aparece un problema cotidiano de infraestructura:

* En **producción**, queremos compilar para **Vercel** (`@astrojs/vercel`) aprovechando su Edge CDN global y Serverless Functions en Node 22.
* En **local**, `pnpm build` con el adaptador de Vercel genera un paquete `.vercel/output/` que no puedes ejecutar directamente con `node dist/server/entry.mjs` para probar tu formulario SSR antes de hacer push.

## La solución: selección dinámica de adaptador por entorno

En `astro.config.mjs`, basta con detectar la variable de entorno `process.env.VERCEL` (inyectada automáticamente por Vercel en CI/CD) para elegir el adaptador adecuado en cada entorno:

```js
import { defineConfig, sharpImageService } from "astro/config";
import mdx from "@astrojs/mdx";
import sitemap from "@astrojs/sitemap";
import preact from "@astrojs/preact";
import node from "@astrojs/node";
import vercel from "@astrojs/vercel";
import tailwindcss from "@tailwindcss/vite";

const siteUrl =
  process.env.SITE_URL ||
  (process.env.VERCEL_PROJECT_PRODUCTION_URL
    ? `https://${process.env.VERCEL_PROJECT_PRODUCTION_URL}`
    : "https://portafolio-blog-seven.vercel.app");

export default defineConfig({
  site: siteUrl,
  adapter: process.env.VERCEL
    ? vercel()
    : node({ mode: "standalone" }),
  integrations: [mdx(), sitemap(), preact()],
  build: {
    inlineStylesheets: "always",
  },
  image: {
    service: sharpImageService(),
  },
  vite: {
    plugins: [tailwindcss()],
  },
});
```

## Cómo funciona el modelo híbrido (95 % SSG + 5 % SSR)

En Astro 7, el modo por defecto es estático (`output: "static"`), pero **un adaptador habilita SSR opt-in por página**:

```text
pnpm build
 ├── 95% de rutas (prerender = true por defecto)
 │     /, /sobre-mi/, /proyectos/, /blog/[...page], /blog/[...slug],
 │     /blog/tags/[tag], /rss.xml, /robots.txt, /sitemap-index.xml
 │     ──▶ Archivos estáticos servidos desde Vercel Edge CDN (0 cold starts)
 │
 └── 5% de rutas (export const prerender = false)
       /contacto/ + src/actions/index.ts
       ──▶ Local:  dist/server/entry.mjs (@astrojs/node standalone)
       ──▶ Nube:   Vercel Serverless Function (Node 22)
```

### ¿Por qué no usar `output: "server"` para todo el sitio?

Renderizar en servidor páginas cuyo contenido no cambia por usuario (como Home, Proyectos o artículos del Blog) introduce latencia de arranque en frío (*cold start*), consume ejecuciones serverless innecesarias y obliga a configurar cabeceras de caché manualmente. Con SSR opt-in, **solo pagas cómputo donde realmente existe lógica de servidor**.

## URL canónica resiliente entre entornos

Observa también cómo se resuelve `siteUrl` al inicio de `astro.config.mjs`:

1. Si defines `SITE_URL` explícitamente (por ejemplo, al conectar un dominio propio), tiene máxima prioridad.
2. Si corres en Vercel, usa `VERCEL_PROJECT_PRODUCTION_URL` automáticamente.
3. En local, cae en la URL pública de producción para que `@astrojs/sitemap`, `rss.xml.js` y `robots.txt.ts` generen siempre enlaces absolutos válidos.

## Beneficio extra: `inlineStylesheets: "always"`

En un sitio estático con CSS bien acotado (gracias al *tree-shaking* de Tailwind CSS v4), incrustar la hoja de estilos directamente en el `<head>` elimina una petición HTTP bloqueante en la ruta crítica de renderizado. En auditorías de Lighthouse móvil sobre Slow 4G, esta única opción recorta cientos de milisegundos en **FCP** y **LCP**.

## Conclusión

El patrón de adaptador dual te permite ejecutar `pnpm build` y verificar el comportamiento SSR exacto en tu máquina con Node `standalone`, mientras tu pipeline en Vercel despliega automáticamente en Edge CDN + Serverless sin mantener dos archivos de configuración distintos.
