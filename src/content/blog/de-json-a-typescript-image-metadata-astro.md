---
title: 'De .json a .ts: Por Qué Tipar tus Catálogos con ImageMetadata en Astro Evita Enlaces Rotos'
description: 'Cuándo usar TypeScript en src/data/ frente a JSON o Markdown en Astro, y cómo importar imágenes locales tipadas con ImageMetadata para garantizar optimización Sharp y cero rutas rotas.'
pubDate: 'Dec 04 2026'
heroImage: '../../assets/blog-ts-image-metadata.webp'
tags: ['typescript', 'astro']
---

Al construir un portafolio técnico con catálogos estructurados —como la lista de proyectos personales o las certificaciones profesionales— surge una decisión arquitectónica muy frecuente: **¿guardar estos datos en `.json` o en archivos `.ts` dentro de `src/data/`?**

Aunque JSON parece la opción más rápida al inicio, en un proyecto Astro moderno **TypeScript (`src/data/*.ts`) ofrece ventajas decisivas con exactamente 0 KB de costo en el navegador**.

## La razón más fuerte: importar imágenes como `ImageMetadata`

En un archivo `.json`, las imágenes solo pueden escribirse como cadenas de texto planas (`"/projects/pomodoro.svg"`). Eso te obliga a mover los archivos a `public/`, perdiendo tres garantías fundamentales:

1. Vite y Astro **no verifican** si el archivo existe en disco.
2. El pipeline de `<Image />` (`astro:assets` + Sharp) **no puede optimizarlos ni inferir sus dimensiones**.
3. Si renombras una imagen, descubres el enlace roto en producción.

En cambio, en `src/data/projects.ts` importamos cada recurso como un módulo real tipado con `ImageMetadata`:

```ts
import type { ImageMetadata } from "astro";
import pomodoroImage from "../assets/projects/pomodoro.svg";
import markdownPdfImage from "../assets/projects/markdown-pdf.svg";

export interface Proyecto {
  nombre: string;
  imagen: ImageMetadata;
  imagenAlt: string;
  descripcion: string;
  tecnologias: string[];
  demoUrl?: string;
  githubUrl: string;
  destacado?: boolean;
}

export const proyectos: Proyecto[] = [
  {
    nombre: "Pomodoro",
    imagen: pomodoroImage,
    imagenAlt: "Ilustración de un temporizador Pomodoro con una sesión de 25 minutos.",
    descripcion: "Aplicación web para organizar sesiones de concentración y descansos.",
    tecnologias: ["TypeScript", "JavaScript", "CSS"],
    githubUrl: "https://github.com/wigsdev/POMODORO-APP",
  },
];
```

Si una imagen desaparece o cambias su ruta, **el compilador detiene el build inmediatamente**.

## Contratos compartidos entre datos y componentes

Otra gran ventaja es compartir la interfaz directamente con los componentes `.astro`. Por ejemplo, en `src/data/credentials.ts` exportamos `interface Credencial`, y `src/components/CredentialCard.astro` la extiende sin duplicar una sola línea:

```astro
---
import type { Credencial } from "../data/credentials";

interface Props extends Credencial {}

const { emisor, periodo, titulo, descripcion, pie, urlVerificacion } = Astro.props;
---
```

De este modo:
* Campos obligatorios de accesibilidad como `imagenAlt` nunca pueden quedar vacíos por descuido.
* Campos opcionales como `demoUrl?` o `urlVerificacion?` obligan al componente a manejar el estado alternativo (*"Demo no disponible"* o título sin enlace).

## Cero costo en el cliente (Zero-JS)

Una duda habitual es si usar `.ts` envía más JavaScript al navegador que `.json`. En Astro, **la respuesta es no**: tanto `src/data/projects.ts` como `src/data/credentials.ts` se importan únicamente desde páginas prerenderizadas (`index.astro`, `proyectos.astro`, `sobre-mi.astro`). Todo el código TypeScript se evalúa en tiempo de build y **desaparece del bundle final**, entregando únicamente HTML puro.

## Guía práctica: ¿cuándo elegir cada formato en Astro?

| Tipo de contenido | Formato recomendado | Validación |
|---|---|---|
| Artículos técnicos largos con prosa y código | **`.md` / `.mdx`** (`src/content/blog/`) | Content Collections + Zod |
| Catálogos cortos con imágenes locales (proyectos, certificaciones) | **`.ts`** (`src/data/`) | Interfaces TypeScript + `ImageMetadata` |
| Datos editados por terceros o actualizados sin rebuild | **JSON externo / API / CMS** | Zod en tiempo de ejecución |

## Conclusión

Usar archivos `.ts` en `src/data/` convierte tus catálogos en código verificable por `astro check`: obtienes autocompletado, accesibilidad obligatoria (`imagenAlt`), integración nativa con `<Image />` de Sharp y **0 KB de JavaScript** en el cliente.
