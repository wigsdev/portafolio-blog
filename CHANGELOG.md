# Changelog

Todos los cambios notables en este proyecto serán documentados en este archivo.

El formato está basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/),
y este proyecto se adhiere a [Semantic Versioning (SemVer 2.0.0)](https://semver.org/lang/es/).

---

## [Unreleased]

### Planificado

- Mejoras evolutivas post-lanzamiento (v1.x).

---

## [1.1.0] - 2026-12-11

### Agregado

- **8 Nuevos Artículos Técnicos Basados en la Arquitectura Real del Proyecto (`src/content/blog/`):**
  - *Formularios sin JavaScript en el Cliente: Astro Actions, Zod y Progressive Enhancement* (`astro-actions-zod-progressive-enhancement.md`).
  - *Modo Oscuro sin Parpadeo (0 FOUC) con Tailwind CSS v4 y View Transitions de Astro* (`modo-oscuro-sin-fouc-tailwind-view-transitions.md`).
  - *Islas Preact y Slots Estáticos: Cómo Filtrar un Blog Paginado en Menos de 1 ms* (`islas-preact-slots-estaticos-filtrado-blog.md`).
  - *Adaptador Dual en Astro: Probar SSR en Local con Node y Desplegar en Vercel Serverless* (`adaptador-dual-astro-node-vercel-serverless.md`).
  - *Menú Hamburguesa Accesible con Tailwind CSS v4: El Conflicto entre `flex` y `[hidden]`* (`menu-hamburguesa-accesible-tailwind-v4-hidden.md`).
  - *Testing Automatizado en Astro con Vitest, `astro check` y Husky* (`testing-automatizado-astro-vitest-husky.md`).
  - *SEO Técnico 100% Automatizado en Astro: Sitemap, RSS, `robots.txt` y Fuentes Locales* (`seo-tecnico-automatizado-astro-sitemap-rss-fuentes.md`).
  - *De `.json` a `.ts`: Por Qué Tipar tus Catálogos con `ImageMetadata` en Astro Evita Enlaces Rotos* (`de-json-a-typescript-image-metadata-astro.md`).
- **8 Portadas Editoriales WebP (`1024×576` 16:9):** Generadas y optimizadas con Sharp en `src/assets/blog-*.webp` en estética dark-tech consistente con el catálogo existente (ampliando el blog de 10 a 18 artículos y 3 páginas estáticas).

### Corregido

- **Simetría de Paginación en `/blog/` (`src/pages/blog/[...page].astro`):** Paginación de `posts.slice(1)` con `pageSize: 6` reservando `allPosts[0]` como tarjeta destacada de página 1, garantizando grillas simétricas de `2×3` (6 artículos) en todas las páginas completas sin tarjetas huérfanas en `/blog/2/`.

---

## [1.0.5] - 2026-12-11

### Corregido

- **Optimización de Imágenes con `getImage()` (Sharp) en `BlogCardItem.tsx`:**
  - Procesamiento en build de portadas (`640×360` WebP) y avatar del autor (`20×20`, `densities: [1, 2]` WebP) mediante `getImage()` de `astro:assets` en `src/pages/blog/[...page].astro`.
  - Adición de `width`, `height`, `srcSet` y `decoding="async"` en `src/components/BlogCardItem.tsx`, eliminando el uso de `/foto.jpg` sin optimizar (`24 KB` → `~238–504 B`) y reduciendo el peso de las portadas en `/blog/` a paridad exacta con `BlogCard.astro`.

---

## [1.0.4] - 2026-12-04

### Corregido

- **Atributo `class` Duplicado en `src/components/Navigation.astro`:**
  - Eliminación de las líneas `md:` duplicadas en `<nav>` y `<a>` que hacían que el navegador ignorara el segundo atributo `class` (`lg:[[hidden]]:flex`), mostrando simultáneamente el botón hamburguesa y la barra horizontal en tablet (`768px–1023px`).

---

## [1.0.3] - 2026-12-04

### Corregido

- **Menú Hamburguesa y Navegación Responsiva en Móvil/Tablet:**
  - Adición de `[[hidden]]:hidden lg:[[hidden]]:flex`, `lg:flex-nowrap`, `whitespace-nowrap` y tarjeta desplegable flotante redondeada (`absolute inset-x-4 md:inset-x-8 top-[calc(100%+0.5rem)] rounded-2xl bg-surface/95 backdrop-blur-md shadow-xl`) en `src/components/Navigation.astro` para que `display: flex` de Tailwind no anule el atributo HTML `hidden` en móvil y tablet (`< 1024px`), no desplace el contenido al abrirse y garantice una sola fila en escritorio (`>= 1024px`).
  - Alineación exacta del breakpoint en `src/components/Header.astro` (`(max-width: 1023px)` sincronizado con `lg:` de Tailwind), `shrink-0 lg:hidden` en `.menu-toggle`, `z-30` en `.site-header` y cierre automático en móvil/tablet al hacer clic en un enlace o fuera del header.

---

## [1.0.2] - 2026-12-04

### Mejorado

- **Depuración Ejecutiva de la Presentación (`docs/diapositivas-presentacion.html`):**
  - Eliminación de notas internas del presentador, exposición de etiquetas de guion (*Acto I/II*, píldoras duplicadas `.slide-req`), atajos de teclado del pie y exceso de emojis decorativos.
  - Sustitución de *chips* inline con borde (`<code>`) por tipografía limpia en negrita y monospace sin caja para mejorar la legibilidad proyectada.
  - Alineación estricta 1:1 entre los fragmentos de código visibles y los archivos reales embebidos en los modales (`astro.config.mjs`, `BaseLayout.astro`, `actions/index.ts` y `robots.txt.ts`).
  - Reemplazo del favicon por defecto de Astro (`public/favicon.svg`) por el logo oficial del portafolio (`public/favicon.png`, `public/favicon.ico` y `public/apple-touch-icon.png` generados con Sharp desde `src/assets/logo.png`) en `BaseHead.astro` y en `docs/diapositivas-presentacion.html`.
  - Corrección de precisión técnica (`< 1 ms` en memoria en lugar de `0 ms`, fuente *Google / SOASTA*, *"Calidad verificada"* en lugar de *"Cero Deuda Técnica"*) y sincronización de versión (`v1.0.1` / `v1.0.2`).

---

## [1.0.1] - 2026-11-27

### Añadido

- **Presentación Ejecutiva del Proyecto Final (`T-20` / `#18`):**
  - Construcción de `docs/diapositivas-presentacion.html`, presentación web HTML5 interactiva autocontenida bajo el enfoque *Product-First* en 2 Actos (12 diapositivas), con la identidad visual oficial del proyecto (`#141416` / `#ff526d`, tipografía Atkinson), navegación por teclado y pantalla completa, 10 modales de código real con resaltador nativo One Dark Pro y exportación optimizada a PDF 16:9 (`@media print`).
  - Incorporación de captura real de producción (`docs/preview.png`), archivo oficial `LICENSE` (MIT) y refinamiento integral de `README.md` y `docs/backlog.md` marcando el cierre completo del Sprint 5 (20/20 tareas completadas).

---

## [1.0.0] - 2026-11-26

### Añadido

- **Despliegue Oficial en Producción con Vercel (`T-19` / `#17` / R10):**
  - Despliegue público en alta disponibilidad sobre infraestructura Vercel Edge CDN: [`https://portafolio-blog-seven.vercel.app`](https://portafolio-blog-seven.vercel.app).
  - Arquitectura multi-entorno con adaptador dual en `astro.config.mjs`: `@astrojs/vercel` en producción en la nube (Build Output API v3) y `@astrojs/node` en modo standalone para desarrollo local (`pnpm preview`).
  - Endpoint dinámico pre-renderizado `src/pages/robots.txt.ts` enlazado al dominio canónico y sitemap XML autodetectado.
  - Soporte Serverless nativo para endpoints SSR (`/contacto` con `astro:actions` y validación tipada con Zod).

### Corregido

- **Auditoría Estricta de Tipos y Cero Advertencias (`T-19` / DoD):**
  - Certificación completa de `astro check` con **0 errores, 0 warnings y 0 hints** en 41 archivos del proyecto.
  - Purgado de importaciones obsoletas en `src/pages/blog/tags/[tag].astro`.
  - Actualización de sintaxis Zod en `src/schemas/contact.ts` (`.pipe(z.email(...))`) y `tests/unit/contact.test.ts` (`z.flattenError`).
  - Suite de pruebas unitarias 100% aprobada (4/4 suites, 11/11 tests en Vitest).

---

## [0.14.3] - 2026-11-25

### Corregido

- **Contraste WCAG 2.1 AA en Modo Oscuro (`T-18.1` / `#40` / R9):**
  - Ajuste semántico de `--color-text-inverse: #141416` en `html.dark` (`src/styles/global.css`), elevando el contraste sobre `--color-brand` (`#ff526d`) de `3.14:1` a **`5.86:1`** (`7.33:1` en hover) y alcanzando **100/100 en Accessibility**.
  - Corrección del estado hover del enlace activo en `src/components/Navigation.astro` (`hover:text-brand-hover`) y validación automatizada en `tests/unit/tokens.test.ts`.
  - Desambiguación del propósito accesible de enlaces repetidos (`Demo` y `GitHub`) en `src/components/ProjectCard.astro` mediante atributos `aria-label` contextuales por proyecto.

### Optimizado

- **Entrega de Imágenes con Sharp y Cadena Crítica CSS (`T-18.1` / R5, R9):**
  - Migración de `Logo.astro` (`logo.png`) y retratos estáticos (`foto.jpg`) en `BlogCard.astro`, `BlogPost.astro` y `sobre-mi.astro` al componente `<Image />` de `astro:assets` con densidades responsivas WebP (reduciendo avatares de `23.9 KiB` a `238 B`).
  - Configuración de `build.inlineStylesheets: "always"` en `astro.config.mjs` eliminando hojas de estilo externas bloqueantes.
  - Certificación Lighthouse Mobile (`Slow 4G`): **Performance 99** (`FCP 1.5s`, `LCP 1.8s`, `TBT 50ms`, `CLS 0`), **Accessibility 100**, **Best Practices 100**, **SEO 100**.

---

## [0.14.2] - 2026-11-25

### Añadido

- **Auditoría SEO, Metadatos y Core Web Vitals (`T-18` / R9):**
  - Creación de `public/robots.txt` permitiendo rastreo e indexación y enlazando al sitemap oficial `https://wigsdev.netlify.app/sitemap-index.xml`.
  - Configuración de suite de pruebas automatizadas `tests/unit/seo.test.ts` (11/11 tests pasando).
  - Certificación de puntajes Lighthouse en modo Mobile: **Performance 97**, **Accessibility 95**, **Best Practices 100**, **SEO 100** (superando la meta de la consigna >= 90).

### Modificado

- **Arquitectura de Servidor Limpia y Desacoplada (`T-18` / R8):**
  - Reemplazo del adaptador de plataforma propietario `@astrojs/netlify` por el adaptador estándar universal `@astrojs/node` en modo `standalone`.
  - Habilitación del comando nativo `pnpm preview` para previsualizaciones de producción locales.
  - Reducción drástica del tiempo de compilación de 3m 39s a 11.9s.
- **Enriquecimiento del Feed RSS y Metadatos Sociales:**
  - `src/pages/rss.xml.js` configurado con ordenación cronológica descendente, `<language>es-ES</language>` y tags en cada entrada.
  - `src/components/BaseHead.astro` blindado con URLs canónicas absolutas, metadatos Twitter Cards completos (`summary_large_image`, `twitter:creator`), meta autor y soporte para imágenes dinámicas por artículo (`heroImage`) a través de `BaseLayout.astro`.

---

## [0.14.1] - 2026-11-25

### Añadido

- **Componente Compartido de Tarjeta de Blog (`T-17` / R6):** Creación de `src/components/BlogCardItem.tsx` para Preact, desacoplando la tarjeta de artículo con interfaz tipada `PostItem`, clases canónicas de Tailwind CSS v4, animaciones de elevación y reloj de lectura SVG (`/icons/ui/clock.svg`) con máscara CSS (`[mask:var(--icon)]`).

### Modificado

- **Refactorización y Poda de Isla Interactiva de Blog (`T-17` / R6):** 
  - Eliminación de ~80 líneas de marcado duplicado en `src/components/BlogFilterIsland.tsx`, consumiendo el nuevo componente `BlogCardItem`.
  - Poda integral de sobreingeniería de listeners de mouse para *Drag-to-Scroll* (`handleMouseDown`, `handleMouseMove`, `hasDraggedRef`, multiplicadores de arrastre), preservando el desplazamiento táctil nativo (`overflow-x-auto scroll-smooth`) y controles por flechas `<` y `>`.
  - Re-exportación retrocompatible de `type { PostItem }` para la plantilla paginada `src/pages/blog/[...page].astro`.
- **Blindaje del Servicio de Imágenes Nativo (`T-17` / R2):**
  - Configuración explícita de `sharpImageService()` en `astro.config.mjs` con `imageCDN: false` y `devFeatures: false` en `@astrojs/netlify`.
  - Resolución del error `502 Bad Gateway` en desarrollo, garantizando que el componente `<Image />` en `BlogCard.astro` procese las imágenes localmente mediante Sharp sin depender de proxies externos.

---

## [0.14.0] - 2026-11-17

### Añadido

- **Motor de Utilidades Tailwind CSS v4 (`T-16` / R2):** Integración oficial de `@tailwindcss/vite` y `tailwindcss@^4.3.5` como plugin nativo de Vite en `astro.config.mjs`, prescindiendo de plugins legados de Astro y sin requerir archivo `tailwind.config.mjs`.
- **Arquitectura de Coexistencia Híbrida y Blindaje de Preflight:** Importación controlada de `@import "tailwindcss/theme.css"` y `@import "tailwindcss/utilities.css"` en `src/styles/global.css`, evitando que el reset agresivo de Tailwind (Preflight) sobreescriba los estilos soberanos y tipografía del sitio.
- **Mapeo Semántico al Tema de Tailwind (`@theme`):** Vinculación directa de todas las variables CSS (`--color-brand`, `--color-surface`, `--color-background`, `--color-border`, etc.) y la fuente local Atkinson (`--font-atkinson`), permitiendo que las clases utilitarias (`bg-surface`, `text-brand`, `border-border`) respondan en tiempo real al cambio de tema dark/light sin requerir prefijos `dark:` duplicados.

### Modificado

- **Migración Progresiva de Componente `Badge.astro`:** Refactorización a clases de utilidad de Tailwind (`inline-flex`, `px-2`, `py-1`, `border-text-muted`, `rounded-full`), eliminando su bloque de estilos aislados y manteniendo su comportamiento idéntico.
- **Migración Progresiva de Componente `Pagination.astro`:** Refactorización a utilidades de Tailwind (`flex`, `border-border`, `hover:border-brand`, `hover:bg-brand-soft`), depurando más de 50 líneas de CSS scoped.
- **Migración Progresiva de Componente `ProjectCard.astro`:** Refactorización integral de la tarjeta de catálogo a clases de Tailwind (layout flex, aspect-ratio, badges, botones interactivos de Demo y GitHub), eliminando más de 100 líneas de estilos locales.
- **Migración Progresiva de Componente `CredentialCard.astro`:** Refactorización a utilidades de Tailwind conservando la transición suave de hover, elevación y bordes de marca.

## [0.13.0] - 2026-11-17

### Añadido

- **Rediseño Visual y Arquitectura de Contenidos de Sobre Mí (`T-15`):** Implementación integral en `src/pages/sobre-mi.astro` bajo arquitectura Zero-JS y diseño modular desacoplado.
- **Capa de Datos Tipada (`src/data/credentials.ts`):** Centralización de credenciales y programas formativos en colecciones TypeScript fuertemente tipadas bajo interfaz `Credencial`, posibilitando escalabilidad y mantenimiento en un único archivo fuente.
- **Componente Modular `CredentialCard.astro`:** Encapsulación de marcado semántico accesible (`<article>`, `<header>`, `<footer>`) y estilos CSS con soporte para enlaces opcionales y hover interactivo.
- **Ficha de Presentación con Retrato Profesional:** Incorporación de tarjeta de perfil con fotografía personal optimizada (`/foto.jpg`), badge de disponibilidad con animación de pulso CSS (`🟢 Disponible para proyectos`) e indicador de ubicación geográfica con icono SVG vectorial (`📍 Uchiza, Perú`).
- **Sección de Certificaciones:** Retícula adaptable de 3 credenciales validadas externamente:
  - Oracle University: *OCI Certified AI Foundations Associate* (2026 – 2028 | ID: `331382997OCI26AICFA`).
  - IBM SkillsBuild & Guayerd: *Fundamentos de Inteligencia Artificial* (2026 | 257 horas cátedra y práctica).
  - IBM SkillsBuild & Guayerd: *Fundamentos de Data Analytics* (2024 | 255 horas cátedra y práctica).
- **Sección de Formación Continua y Especializaciones:** Retícula estructurada cronológicamente de forma descendente (del más reciente al más antiguo):
  - Nómada Bootcamp: *Bootcamp Full Stack Developer* (2026 – En curso | En formación activa).
  - ONE AI FOR TECH (Alura & Oracle): *Inteligencia Artificial, RAG & Agentes* (2026 | 509 horas).
  - ONE Grupo 9 (G9) (Alura & Oracle): *Backend Java & Spring Framework* (2025 – 2026 | 426 horas).
  - ONE Grupo 4 (G4) (Alura & Oracle): *Front-End & Especialización React* (2022 – 2023 | 408 horas).
  - Universidad Nacional Agraria de la Selva (UNAS): *Bachiller en Ciencias* (Grado Académico | Registrado en SUNEDU).
- **Icono Vectorial de Ubicación:** Creación de `public/icons/ui/map-pin.svg` renderizado mediante técnica de máscara CSS (`mask-image`), preservando tokens semánticos de color.
- **Currículum Vitae Optimizado para ATS:** Actualización de `public/cv.pdf` bajo estándar y metodología Harvard en formato lineal de alta compatibilidad algorítmica y texto seleccionable.

## [0.12.0] - 2026-11-16

### Añadido

- **Página de Contacto con Función de Servidor (`T-14` / R8):** Desarrollo de `src/pages/contacto.astro` con renderizado bajo demanda (*on-demand*) y canales de contacto directos unificados.
- **Función de Servidor con Astro Actions (`T-14`):** Implementación de la acción `contact` en `src/actions/index.ts` con tipado seguro end-to-end y validación de formulario mediante `accept: 'form'`.
- **Esquema Zod Centralizado (`T-14`):** Creación de `src/schemas/contact.ts` con reglas de validación para `nombre`, `email`, `asunto` y `mensaje` utilizando `astro/zod`.
- **Adaptador de Servidor Netlify (`T-14`):** Integración de `@astrojs/netlify` en `astro.config.mjs` para habilitar funciones serverless preservando la generación estática (SSG) de todo el catálogo.
- **Suite de Pruebas Unitarias TDD (`T-14`):** Creación de `tests/unit/contact.test.ts` en Vitest con 5 casos de prueba cubriendo validación de datos válidos, rechazo de campos incompletos y límites de longitud.
- **Optimización de Iconografía Vectorial (`T-14`):** Reutilización de iconos estáticos desde `public/icons/social/` y adición de `public/icons/ui/` con color dinámico mediante máscaras CSS (`mask-image`), eliminando código SVG redundante en el HTML.

---

## [0.11.1] - 2026-11-16

### Añadido

- **Automatización de Git Hooks con Husky 9:** Integración de `husky@^9.1.7` con script de inicialización automática `"prepare": "husky"` en `package.json`.
- **Pre-commit Hook de Calidad:** Configuración de `.husky/pre-commit` ejecutando `pnpm test` (suite unitaria de Vitest) previo a cada commit para garantizar que no ingresen regresiones a los branches.

---

## [0.11.0] - 2026-11-13

### Añadido

- **Isla Interactiva de Búsqueda y Filtrado en Vivo (`T-13`):** Integración de `@astrojs/preact` y desarrollo de `BlogFilterIsland.tsx` con hidratación parcial (`client:load`) para cumplir con el Requisito Oficial R6.
- **Buscador en Vivo Expansible:** Campo interactivo de búsqueda con animación fluida al foco (`flex: 1`), placeholder contextual dinámico según la etiqueta activa y botón de limpieza inmediata.
- **Cinta de Etiquetas Deslizable:** Chip `Todos` fijo con navegación suave de etiquetas mediante flechas `<` y `>` condicionales según límites del scroll, y soporte de arrastre con mouse (_drag-to-scroll_).
- **Arquitectura de Modo Dual Limpia:** Coexistencia de paginación estática SSG de Astro con filtrado dinámico en memoria sobre el 100% del catálogo, pasando el paginador estático como `children` para su desmontaje declarativo al filtrar.

### Modificado

- **Estandarización de Estilos CSS (`T-13`):** Centralización de estilos de `.blog-card` y `.badge` en `src/styles/global.css` para compartir diseño entre Astro y Preact, y adición de la propiedad estándar `line-clamp` para compatibilidad moderna.
- **Grilla de Proyectos Intrínseca (`T-13`):** `.proyectos-grid` utiliza `repeat(auto-fit, minmax(min(100%, 19rem), 1fr))` logrando 3 columnas en desktop, 2 en tablet y 1 en mobile sin media queries.

---

## [0.10.0] - 2026-11-13

### Añadido

- **Rutas Dinámicas de Taxonomía por Etiquetas (`T-12`):** Implementación de `src/pages/blog/tags/[tag].astro` con `getStaticPaths()` que genera páginas estáticas filtradas para cada una de las etiquetas del blog.
- **Nube de Etiquetas con Conteo (`T-12`):** Nueva página índice `src/pages/blog/tags/index.astro` con agregación de conteo por etiqueta (`reduce`), orden descendente por frecuencia y diseño accesible en chips.
- **Sección de Artículos Recientes en Inicio (`T-12`):** Integración de los 3 últimos artículos en `src/pages/index.astro` reutilizando `.cards-grid` y enlace a `/blog/`.

### Modificado

- **Etiquetas Múltiples en BlogCard (`T-12`):** `src/components/BlogCard.astro` ahora renderiza todas las etiquetas asociadas al artículo en lugar de solo la primera, enlazando directamente a su ruta de taxonomía.
- **Microinteracción de Desplazamiento en Enlaces de Sección (`T-12`):** `.seccion-link` en `src/styles/global.css` centraliza transición de color y desplazamiento horizontal (`translateX(3px)`) en hover para enlaces de llamada a la acción.
- **Actualización Editorial de Fechas (`T-12`):** Fechas de publicación actualizadas en los 10 artículos abarcando desde el 01 de octubre hasta el 13 de noviembre de 2026.

---

## [0.9.0] - 2026-11-13

### Añadido

- **Listado Paginado del Blog (`T-11`):** Ruta `src/pages/blog/[...page].astro` con `paginate()` y `getStaticPaths()` (`pageSize: 7`): en la página 1, un artículo destacado y 6 tarjetas en grilla. Reemplaza a `src/pages/blog/index.astro`.
- **Componente `BlogCard.astro` (`T-11`):** Tarjeta de artículo con variante `featured` horizontal 50/50, etiqueta principal, descripción truncada, avatar del autor y metadatos (fecha y tiempo de lectura con ícono) alineados a la derecha.
- **Componente `Pagination.astro` (`T-11`):** Navegación accesible (`<nav>`, `aria-disabled`) con indicador de página actual.
- **Artículos Relacionados (`T-11`):** Sección "Artículos que te pueden gustar" en `[...slug].astro`, que elige hasta 3 artículos según las etiquetas compartidas y la fecha.
- **Compartir en Redes Zero-JS (`T-11`):** Enlaces para compartir en X, LinkedIn, Hacker News, Reddit y WhatsApp, con íconos desde `public/icons/social/` aplicados mediante CSS `mask` y `currentColor`.
- **Portadas Editoriales (`T-11`):** 10 portadas temáticas en WebP de 1600 px (35–79 KB) e imagen Open Graph por defecto `og-default.jpg` (1200×630).
- **Utilidades CSS Reutilizables (`T-11`):** Clases globales `.cards-grid` (grilla 3/2/1) y `.tag-link` en `global.css`.

### Modificado

- **Plantilla de Lectura `BlogPost.astro` (`T-11`):** Nueva jerarquía de cabecera (volver al blog, etiquetas, título, metadatos e imagen hero). La cabecera y la imagen ocupan el ancho del contenedor, mientras el contenido y el pie se mantienen en 780px para facilitar la lectura. Se agregó un bloque de autor con foto y biografía breve.
- **Ancho de Contenedores (`T-11`):** `.container`, `main`, `.header-content` y `.footer-content` pasan a `72rem` desde `64rem` (antes `90rem`), para que las tarjetas no se compriman en laptops de 1024–1439 px.
- **Formato de Fecha (`T-11`):** `FormattedDate.astro` usa la configuración regional `es-ES` (`25 jul 2024`).

### Corregido

- **Modo Oscuro en Artículos (`T-11`):** `BlogPost.astro` usaba variables CSS inexistentes (`--color-text-main`, `--color-border-subtle`, `--color-accent`); se reemplazaron por los tokens `--color-text`, `--color-border` y `--color-brand`.

### Eliminado

- **Imágenes Genéricas (`T-11`):** Se eliminaron `blog-placeholder-*.jpg` de `src/assets/`.

---

## [0.8.1] - 2026-11-08

### Añadido

- **Ruta Dinámica de Lectura de Artículos (`T-10`):** Implementación de `src/pages/blog/[...slug].astro` utilizando `render(post)` de `astro:content` en Astro 5 para la compilación de Markdown y MDX.
- **Cálculo de Tiempo Estimado de Lectura (`T-10`):** Estimación dinámica en tiempo de compilación evaluando el conteo de palabras del cuerpo del artículo (`words / 200`).
- **Plantilla de Lectura Unificada (`T-10`):** Refactorización de `src/layouts/BlogPost.astro` integrándolo con `BaseLayout.astro`, heredando la persistencia de modo oscuro, View Transitions (`ClientRouter`) y tipografía Atkinson.
- **Metadatos y Badges Interactivos (`T-10`):** Imagen hero optimizada con `<Image />` (`1020x510`), fecha formateada con `FormattedDate.astro` y badges de etiquetas interactivas con `Badge.astro` enlazando a `/blog/tags/${tag}/`.
- **Arquitectura de Secciones y Contenedores Full-Bleed (`T-10`):** Clases modulares `.container` y `.section` con espaciado vertical consistente (80px / `5rem`), líneas divisorias al 100% nativas y adaptación de `src/pages/index.astro` y `src/components/Footer.astro`.

### Modificado

- **Soporte de Título Opcional en BaseLayout (`T-10`):** Propiedad `hideTitle?: boolean` añadida a `src/layouts/BaseLayout.astro` para evitar duplicación del elemento `h1` en páginas y layouts con cabecera propia.
- **Reorganización de Estilos Globales (`T-10`):** Limpieza, depuración y ordenamiento por afinidad lógica de `src/styles/global.css`.

---

## [0.8.0] - 2026-11-08

### Añadido

- **Esquema Zod con Taxonomía de Tags (`T-09`):** Extensión del esquema de la colección `blog` en `src/content.config.ts` añadiendo el campo `tags: z.array(z.string()).default([])` con soporte para validación estricta en compilación.
- **Catálogo de 10 Artículos Técnicos Verídicos (`T-09`):** Redacción y curaduría de 10 artículos técnicos en Markdown y MDX con contenido verídico cubriendo Astro, Zero-JS, TypeScript estricto, IA (RAG), Ciberseguridad, Web Performance, Analítica con Python, CSS Modular y SQL.
- **Red de Etiquetas Interconectada (`T-09`):** Matriz taxonómica densa distribuida en 8 etiquetas clave (`arquitectura`, `astro`, `web-performance`, `typescript`, `datos`, `ia`, `ciberseguridad`, `css`) preparando la base para las tareas de paginación (T-11) y rutas dinámicas (T-12).

### Eliminado

- **Placeholders Genéricos en Inglés (`T-09`):** Eliminación de archivos temporales con texto "Lorem ipsum" (`first-post.md`, `second-post.md`, `third-post.md`, `markdown-style-guide.md`).

---

## [0.7.0] - 2026-11-08

### Añadido

- **Página Sobre Mí (`T-08`):** Creación de `src/pages/sobre-mi.astro` utilizando `BaseLayout.astro`, con biografía profesional, enfoque en arquitectura de software con Astro/TypeScript e integración de IA.
- **Certificaciones Internacionales (`T-08`):** Sección dedicada a credenciales oficiales de Oracle Cloud Infrastructure (OCI Certified AI Foundations Associate), Cisco Networking Academy (Hacker Ético & CTF) e IBM SkillsBuild (Python & Data Analytics).
- **Formación Continua y Base Académica (`T-08`):** Sección con enlaces a Nómada Bootcamp (Full Stack), Oracle Next Education / Alura y la Universidad Nacional Agraria de la Selva (UNAS).
- **Acciones y Descarga Directa de CV (`T-08`):** Incorporación del documento `public/cv.pdf`, botón primario de visualización/descarga segura (`.btn .btn--primary`) y botón secundario de contacto (`.btn .btn--secondary`).
- **Estilos CSS Modulares (`T-08`):** Clases `.sobre-mi-lista`, `.bootcamp-link` y `.sobre-mi-actions` añadidas a `src/styles/global.css` manteniendo la estructura semántica por capas.

### Eliminado

- **Plantilla Placeholder en Inglés (`T-08`):** Eliminación de `src/pages/about.astro` para consolidar la ruta `/sobre-mi/` como estándar canónico del sitio.

---

## [0.6.0] - 2026-11-07

### Añadido

- **Módulo de Datos Centralizado (`T-07`):** Creación de `src/data/projects.ts` como Fuente Única de Verdad (SSOT) tipada con `ImageMetadata`, eliminando duplicación de datos entre vistas.
- **Página de Catálogo de Proyectos (`T-07`):** Creación de `src/pages/proyectos.astro` con renderizado de los 6 proyectos reales usando `ProjectCard.astro`, metadatos SEO y eyebrow `"PROYECTOS PERSONALES"`.
- **Estrategia LCP de Imágenes (`T-07`):** Carga `eager` para las 3 primeras tarjetas del catálogo y `lazy` para el resto.
- **Sección de Contacto GitHub (`T-07`):** Sección `.proyectos-github` con llamada a la acción hacia el perfil de GitHub.
- **Optimización DRY en Portada (`T-07`):** Refactorización de `src/pages/index.astro` para consumir directamente los proyectos destacados desde `src/data/projects.ts`.

---

## [0.5.0] - 2026-11-06

### Añadido

- **Página de Inicio (`T-06`):** Maquetación de `src/pages/index.astro` con Hero profesional, propuesta de valor técnica y botones principales de llamada a la acción (`/proyectos/` y `/contacto/`).
- **Sección de Proyectos Destacados (`T-06`):** Integración de cabecera flex (`.seccion-header`) con enlace al catálogo completo y grilla de 3 proyectos representativos utilizando `ProjectCard.astro`.
- **Estilos de Portada y Botones (`T-06`):** Implementación del sistema de botones reutilizables (`.btn`, `.btn--primary`, `.btn--secondary`), espaciado fluido del hero y grilla adaptable `.proyectos-grid` en `src/styles/global.css`.
- **Documentación de Especificaciones Técnicas:** Formalización de specs en `.reference/specs/` (`T-03`, `T-04`, `T-05` y `T-06`).

---

## [0.4.0] - 2026-11-03

### Añadido

- **Componente Reutilizable ProjectCard (`T-05`):** Creación de `src/components/ProjectCard.astro` con tipado estricto (`ImageMetadata`), renderizado de `<Image />` de `astro:assets` (`640x360`) con `alt` descriptivo y soporte para `<slot />` condicional (`Astro.slots.has("default")`).
- **Componente Atómico Badge (`T-05`):** Creación de `src/components/Badge.astro` para los chips de tecnologías con soporte para modo claro y oscuro.
- **Assets de Proyectos (`T-05`):** Incorporación de catálogo de ilustraciones vectoriales en `src/assets/projects/` (Pomodoro, Markdown-PDF, OmniSpec, Gestor de Biblioteca, Salesforce Admin y Dashboard de Clima).

---

## [0.3.0] - 2026-11-03

### Añadido

- **Layout Base Unificado (`T-04`):** Creación de `src/layouts/BaseLayout.astro` con integración de `<BaseHead />`, `<Header />`, `<Footer />` y gestión de slots.
- **Navegación Fluida con View Transitions (`T-04`):** Integración de `<ClientRouter />` de `astro:transitions` y script en línea preventivo de FOUC para persistencia y sincronización de tema con `astro:after-swap`.
- **Metadatos y SEO por Defecto (`T-04`):** Soporte de props opcionales (`pageTitle`, `description`, `mainClass`, `eyebrow`) con fallbacks a `SITE_TITLE` y `SITE_DESCRIPTION`.
- **Estilos de Estructura de Contenido (`T-04`):** Reglas para `main` (sticky footer con `flex: 1`) y tipografía `.page-eyebrow` en `src/styles/global.css`.
- **Adopción en Inicio (`T-04`):** Actualización de `src/pages/index.astro` para consumir `BaseLayout` con metadatos descriptivos.

---

## [0.2.0] - 2026-11-01

### Añadido

- **Componentes de Encabezado y Navegación (`T-03`):** Creación de `Header.astro`, `Navigation.astro` y `Logo.astro` con soporte para menú móvil responsive, accesibilidad por teclado y enlaces ordenados (Inicio, Sobre mí, Blog, Proyectos, Contacto).
- **Componentes del Pie de Página (`T-03`):** Creación de `Footer.astro`, `Social.astro` y `ThemeToggle.astro` con selector de tema Dark/Light persistente en `localStorage`, enlaces a redes con tooltips accesibles y año dinámico.
- **Estilos de UI Base en CSS (`T-03`):** Estilos para el sticky header, menú hamburguesa con transición cruzada, botones de redes sociales e iconos del selector de tema en `src/styles/global.css`.
- **Assets de Identidad y Redes:** Incorporación de `logo.png` y catálogo de iconos vectoriales SVG en `public/icons/social/`.

---

## [0.1.1] - 2026-10-29

### Añadido

- **Tokens CSS Semánticos (`T-02`):** Implementación de la paleta carmín/carbón en `src/styles/global.css` con variables completas para `:root` (`--color-brand: #d0354f`, `#faf8f8`) y `html.dark` (`--color-brand: #ff526d`, `#141416`).
- **Tipografía Local con Font API (`T-02`):** Aplicación de `--font-atkinson` en `body` vinculada a fuentes locales WOFF de Astro.
- **Grillas Responsivas Fluidas (`T-02`):** Definición de `.proyectos-grid` y `.articulos-grid` con `clamp()` y `minmax()` para adaptación sin media queries forzadas.
- **Infraestructura de Testing:** Configuración de Vitest (`vitest.config.ts`, script `pnpm test`) y pruebas unitarias de validación de tokens y constantes en `tests/unit/`.

---

## [0.1.0] - 2026-10-29

### Añadido

- **Gobernanza y Workflow:** Creación de `docs/workflow.md` con especificaciones de Git Flow unipersonal, Conventional Commits y Definition of Done (DoD).
- **Product Backlog:** Creación de `docs/backlog.md` con 18 tareas atómicas divididas en 5 Sprints con fechas reales (26 oct - 29 nov 2026).
- **Automatización de GitHub:** Script en Python `scripts/create_github_issues.py` con soporte para creación y sincronización de Milestones, Labels e Issues con GitHub CLI.
- **Directivas para Agentes:** Actualización de `AGENTS.md` con reglas estrictas de package manager (`pnpm`), aislamiento de `.reference/`, ramas de feature y verificación DoD.
- **Documentación Principal:** Actualización integral de `README.md` con stack tecnológico, badges oficiales, estructura del proyecto y directivas SemVer.

### Configurado

- Configuración de `.gitignore` para aislar `.reference/`, `dist/`, `.astro/` y dependencias.
