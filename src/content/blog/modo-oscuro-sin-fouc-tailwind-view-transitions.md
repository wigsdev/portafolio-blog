---
title: 'Modo Oscuro sin Parpadeo (0 FOUC) con Tailwind CSS v4 y View Transitions de Astro'
description: 'Arquitectura completa para implementar un cambio de tema Dark/Light persistente, sin flash blanco inicial y totalmente compatible con ClientRouter en Astro.'
pubDate: 'Dec 10 2026'
heroImage: '../../assets/blog-dark-mode-fouc.webp'
tags: ['astro', 'css', 'web-performance']
---

Uno de los fallos visuales más frecuentes al implementar modo oscuro en sitios estáticos es el temido **FOUC (*Flash of Unstyled Content*)**: la página carga una fracción de segundo con fondo blanco brillante y luego "parpadea" a oscuro cuando el JavaScript termina de ejecutarse.

Cuando además activamos **View Transitions (`<ClientRouter />`)** en Astro, aparece un segundo reto: al navegar de una página a otra, Astro reemplaza el elemento `<html>` por el del nuevo documento estático (que viene sin la clase `.dark`), haciendo que el tema se pierda en mitad de la navegación si no interceptamos el ciclo de vida correcto.

## Arquitectura de dos piezas: prevención + control

Para lograr **0 parpadeos** y **0 dependencias externas**, dividimos la responsabilidad en dos archivos con roles muy claros:

```text
1. BaseLayout.astro (<head>, script is:inline)
   ├── Carga inicial     ─▶ lee localStorage / matchMedia ─▶ aplica .dark ANTES del primer pintado
   └── astro:after-swap  ─▶ re-aplica .dark justo cuando ClientRouter sustituye el <html>

2. ThemeToggle.astro (Footer, botón interactivo)
   ├── Íconos por CSS    ─▶ luna (block dark:hidden) / sol (hidden dark:block)
   └── Delegación click  ─▶ toggle('.dark') + localStorage.setItem('theme', ...)
```

## Paso 1: Bloquear el FOUC en `<head>` (`BaseLayout.astro`)

Por defecto, Astro empaqueta y difiere las etiquetas `<script>` como módulos ES, lo que ocurre **después** del primer pintado del navegador. Para aplicar el tema *antes* de que el usuario vea el `<body>`, usamos `is:inline` dentro del `<head>`:

```astro
<head>
  <BaseHead title={pageTitle} description={description} image={image} />
  <script is:inline>
    const applyTheme = () => {
      const storedTheme =
        typeof localStorage !== "undefined" && localStorage.getItem("theme");
      const prefersDark = window.matchMedia(
        "(prefers-color-scheme: dark)",
      ).matches;
      const isDark = storedTheme === "dark" || (!storedTheme && prefersDark);
      if (isDark) {
        document.documentElement.classList.add("dark");
      } else {
        document.documentElement.classList.remove("dark");
      }
    };
    applyTheme();
    document.addEventListener("astro:after-swap", applyTheme);
  </script>
  <ClientRouter />
</head>
```

La línea clave para View Transitions es `document.addEventListener("astro:after-swap", applyTheme)`: garantiza que, justo en el instante en que `<ClientRouter />` intercambia el documento antiguo por el nuevo, `.dark` vuelva a aplicarse antes de que termine la transición visual.

## Paso 2: Íconos reactivos por CSS puro en `ThemeToggle.astro`

Un error común es renderizar el ícono de luna o sol desde JavaScript. Si delegamos el cambio de ícono a Tailwind CSS v4 usando `dark:hidden` y `dark:block` junto con CSS `mask`, el ícono correcto aparece desde el primer milisegundo:

```html
<span class="inline-flex items-center justify-center w-4.5 h-4.5" aria-hidden="true">
  <span
    class="w-full h-full bg-current [mask:var(--icon)_no-repeat_center/contain] block dark:hidden"
    style="--icon: url('/icons/ui/moon.svg')"
  ></span>
  <span
    class="w-full h-full bg-current [mask:var(--icon)_no-repeat_center/contain] hidden dark:block"
    style="--icon: url('/icons/ui/sun.svg')"
  ></span>
</span>
```

Al usar `bg-current` + `mask`, el mismo SVG hereda automáticamente los tokens semánticos (`text-text-muted` y `hover:text-brand`) sin duplicar archivos ni manipular atributos `fill` en el DOM.

## Paso 3: Evitar fugas de listeners con `window.__themeToggleBound`

Cuando un `<script is:inline>` vive dentro de un componente montado en todas las páginas, navegar con `<ClientRouter />` puede re-ejecutarlo. Si registras `document.addEventListener("click", ...)` sin guardia, un solo clic terminará ejecutando el `toggle` dos veces (y el tema parecerá no cambiar).

La solución es una bandera idempotente + delegación de eventos en `document` + protección `try/catch` sobre `localStorage`:

```js
if (!window.__themeToggleBound) {
  window.__themeToggleBound = true;

  document.addEventListener("click", (event) => {
    const button = event.target instanceof Element
      ? event.target.closest("#theme-toggle")
      : null;
    if (!button) return;

    event.preventDefault();
    const isDark = document.documentElement.classList.toggle("dark");
    try {
      localStorage.setItem("theme", isDark ? "dark" : "light");
    } catch (_) {}
    updateThemeUI();
  });

  document.addEventListener("astro:after-swap", updateThemeUI);
  document.addEventListener("astro:page-load", updateThemeUI);
}
```

El `try/catch` protege la interacción en navegadores con políticas estrictas de almacenamiento o modos privados donde `localStorage` puede lanzar `SecurityError`.

## Conclusión

Un modo oscuro verdaderamente profesional no necesita React ni librerías de estado: diez líneas síncronas en `<head>` sincronizadas con `astro:after-swap`, tokens semánticos en Tailwind v4 e íconos con CSS `mask` bastan para garantizar **0 FOUC**, accesibilidad (`aria-label` dinámico) y persistencia impecable en toda la navegación.
