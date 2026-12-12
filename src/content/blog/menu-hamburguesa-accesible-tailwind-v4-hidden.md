---
title: 'Menú Hamburguesa Accesible con Tailwind CSS v4: El Conflicto entre flex y [hidden]'
description: 'Diagnóstico y solución real en producción de tres bugs clásicos en encabezados responsivos: display: flex pisando [hidden], desfase de breakpoints y menú flotante sin layout shift.'
pubDate: 'Dec 07 2026'
heroImage: '../../assets/blog-responsive-nav.webp'
tags: ['css', 'astro']
---

Migrar un encabezado responsivo desde CSS nativo hacia utilidades de **Tailwind CSS v4** suele revelar tres problemas sutiles que pasan desapercibidos en escritorio, pero rompen la experiencia en móvil y tablet (`425px` y `768px`).

Este artículo documenta la causa raíz exacta y la solución implementada en `Header.astro` y `Navigation.astro`.

## Bug 1: `display: flex` anula el atributo HTML `hidden`

En HTML estándar, el navegador oculta un elemento con `navigation.hidden = true` mediante una regla de hoja de estilo de usuario (*User Agent stylesheet*):

```css
[hidden] {
  display: none;
}
```

El problema surge cuando agregamos la clase utilitaria `flex` en el mismo `<nav>`: una regla de autor (`display: flex`) tiene **mayor prioridad en la cascada** que el estilo por defecto del navegador, por lo que `navigation.hidden = true` deja de ocultar el menú.

### Solución en Tailwind CSS v4

En lugar de escribir CSS manual o duplicar estados en JavaScript, usamos la sintaxis canónica de variantes de atributo de Tailwind v4 directamente en `src/components/Navigation.astro`:

```html
<nav
  id="primary-navigation"
  class="[[hidden]]:hidden lg:[[hidden]]:flex ..."
  aria-label="Navegación principal"
>
```

Tailwind v4 compila esto exactamente a dos selectores de elemento propio:

```css
.\[\[hidden\]\]\:hidden[hidden] { display: none; }
@media (width >= 64rem) {
  .lg\:\[\[hidden\]\]\:flex[hidden] { display: flex; }
}
```

Así respetamos el atributo nativo `hidden` en `< 1024px` y garantizamos que la barra horizontal siempre sea visible en escritorio (`>= 1024px`).

## Bug 2: El menú empuja el contenido en un header `sticky`

Si `<nav>` permanece en el flujo normal del documento (`flex-wrap`), abrir el menú hamburguesa duplica o triplica la altura del `<header sticky>` y desplaza todo el `<main>` hacia abajo.

La solución estándar de sistemas de diseño es convertir el menú móvil/tablet en una **tarjeta flotante (`absolute`)** anclada debajo del encabezado `sticky`:

```html
<nav
  class="primary-navigation [[hidden]]:hidden lg:[[hidden]]:flex
         absolute inset-x-4 md:inset-x-8 top-[calc(100%+0.5rem)] z-20
         flex flex-col gap-1 p-3 rounded-2xl border border-border
         bg-surface/95 backdrop-blur-md shadow-xl
         lg:static lg:inset-auto lg:z-auto lg:w-auto lg:flex-row
         lg:flex-nowrap lg:justify-end lg:gap-2 lg:p-0 lg:rounded-none
         lg:border-0 lg:bg-transparent lg:backdrop-blur-none lg:shadow-none"
>
```

Dos detalles importantes:
* `inset-x-4 md:inset-x-8` alinea los bordes laterales de la tarjeta exactamente con el padding del encabezado (`px-4 md:px-8`) tanto en móvil como en tablet.
* `bg-surface/95` + `backdrop-blur-md` separa visualmente el panel flotante del fondo `bg-background` con **0 desplazamiento de layout**.

## Bug 3: Desfase de 1 px en el breakpoint y saltos de fila en tablet

Si el script consulta `matchMedia("(max-width: 48rem)")` (que **incluye** `768px`) mientras Tailwind aplica `md:` desde `min-width: 768px`, justo en `768px` se muestran el botón hamburguesa y la barra horizontal al mismo tiempo.

Además, para blindar el encabezado contra futuras secciones sin que los enlaces salten nunca a una segunda fila en tablet:

1. **Alineación exacta al píxel:** `window.matchMedia("(max-width: 1023px)")` en `Header.astro` sincronizado con `lg:` (`>= 1024px`).
2. **Una sola fila garantizada:** `lg:flex-nowrap` en `<nav>` y `whitespace-nowrap` en cada enlace `<a>`.
3. **Accesibilidad completa sin framework:**
   * Botón táctil de `44×44 px` (`w-11 h-11`) con animación pura CSS vía `group-aria-expanded:*`.
   * Cierre automático al pulsar `Escape` (devolviendo foco al botón), al elegir un enlace o al hacer clic fuera de `.site-header`.
   * Re-sincronización automática tras cada transición con `astro:page-load`.

## Conclusión

Un menú responsivo profesional en Astro no requiere librerías externas ni hidratar un framework: basta con respetar la cascada de Tailwind v4 (`[[hidden]]:hidden`), desacoplar el panel flotante del flujo del documento y sincronizar al píxel los breakpoints entre CSS y `matchMedia`.
