---
title: 'Testing Automatizado en Astro con Vitest, astro check y Husky'
description: 'Cómo blindar la calidad de un portafolio y blog técnico con pruebas unitarias rápidas en Vitest, verificación de tipos estricta y hooks de Git sin frenar el flujo de desarrollo.'
pubDate: 'Dec 06 2026'
heroImage: '../../assets/blog-vitest-husky.webp'
tags: ['typescript', 'arquitectura']
---

En proyectos individuales suele caer la tentación de confiar únicamente en "abrir el navegador y ver que carga". El problema es que las regresiones silenciosas —un esquema Zod roto, un token de contraste eliminado o una prop mal tipada— rara vez se detectan a simple vista antes de desplegar.

En `portafolio-blog` diseñamos una **pirámide de calidad ligera** que corre en pocos segundos antes de cada entrega:

```text
1. astro check   ──▶ Verifica tipos TypeScript en 41 archivos .astro y .tsx (0 errores)
2. vitest run    ──▶ Ejecuta 4 suites unitarias (11 tests en ~2.5 s)
3. astro build   ──▶ Valida Content Collections (Zod), Sharp WebP, RSS y sitemap
4. Husky + Git   ──▶ Ramas feat/fix + Conventional Commits + CHANGELOG.md
```

## ¿Qué conviene probar con Vitest en un proyecto Astro?

No tiene sentido montar navegadores pesados para probar lógica pura o contratos de diseño. Con **Vitest 5**, enfocamos las pruebas en cuatro áreas de alto retorno en `tests/unit/`:

1. **Contratos de validación (`tests/unit/contact.test.ts`):** Importa directamente `contactSchema` desde `src/schemas/contact.ts` y valida los casos límite:
   * Recorte de espacios en blanco (`.trim()`).
   * Rechazo de nombres menores a 2 caracteres o asuntos muy cortos.
   * Rechazo de correos sin formato válido (`z.email()`).
   * Rechazo de mensajes vacíos o demasiado cortos.
2. **Metadatos SEO (`tests/unit/seo.test.ts`):** Verifica que las constantes del sitio y las estructuras SEO cumplan los requisitos mínimos de longitud y formato.
3. **Tokens de diseño (`tests/unit/tokens.test.ts`):** Comprueba que el sistema de variables semánticas (`--color-background`, `--color-surface`, `--color-text`, `--color-brand`) permanezca íntegro para modo claro y oscuro.
4. **Smoke test (`tests/unit/smoke.test.ts`):** Valida el entorno de pruebas y la carga base de utilidades.

```ts
import { describe, it, expect } from 'vitest';
import { z } from 'astro/zod';
import { contactSchema } from '../../src/schemas/contact';

describe('Contact Form Zod Schema Validation', () => {
  it('rechaza nombres menores a 2 caracteres o vacíos', () => {
    const result = contactSchema.safeParse({
      nombre: 'W',
      email: 'wigsdev@example.com',
      asunto: 'Consulta técnica',
      mensaje: 'Mensaje con longitud suficiente para superar el mínimo requerido.',
    });

    expect(result.success).toBe(false);
    if (!result.success) {
      const errors = z.flattenError(result.error).fieldErrors;
      expect(errors.nombre?.[0]).toBe('El nombre debe tener al menos 2 caracteres');
    }
  });
});
```

Al importar el **mismo `contactSchema`** que usa `src/actions/index.ts`, cualquier cambio accidental en una regla del servidor rompe el test de inmediato.

## `astro check`: el guardián de tus archivos `.astro`

TypeScript por sí solo (`tsc`) no entiende la sintaxis de plantillas `.astro`. El comando `pnpm check` ejecuta `@astrojs/check`, que valida:

* Todas las interfaces `Props` de layouts y componentes.
* Tipos inferidos de Content Collections (`CollectionEntry<"blog">`).
* Imports de `ImageMetadata` en `src/data/*.ts`.
* Props de islas Preact (`BlogFilterIsland.tsx` y `BlogCardItem.tsx`).

Mantener la disciplina de **`0 errors, 0 warnings, 0 hints`** elimina toda una categoría de errores en tiempo de ejecución.

## Definición de Hecho (DoD) con Husky y Versionado Semántico

En `package.json`, el script `"prepare": "husky"` configura hooks locales de Git que actúan como primera barrera antes del commit. A esto se suma un flujo disciplinado:

* **Ramas dedicadas (`feat/...`, `fix/...`):** nunca commitear directo a `main`.
* **Conventional Commits + SemVer:** cada mejora de funcionalidad incrementa `MINOR` (`1.1.0`) y cada corrección incrementa `PATCH` (`1.0.5`), sincronizando `package.json` y `CHANGELOG.md` (formato *Keep a Changelog*).
* **Gate final:** ningún PR se fusiona sin pasar `pnpm check`, `pnpm test` y `pnpm build`.

## Conclusión

La calidad sostenida no depende de tener cientos de tests frágiles, sino de **probar los contratos críticos en menos de 3 segundos** (`Vitest`), exigir tipado estricto (`astro check`) y convertir el build completo (`pnpm build`) en el árbitro final antes de cada despliegue.
