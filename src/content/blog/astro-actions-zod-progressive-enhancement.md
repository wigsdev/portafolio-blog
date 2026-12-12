---
title: 'Formularios sin JavaScript en el Cliente: Astro Actions, Zod y Progressive Enhancement'
description: 'Cómo construir un formulario de contacto validado en servidor bajo demanda con Astro Actions, Zod y accesibilidad WCAG, sin enviar ni una línea de JavaScript al navegador.'
pubDate: 'Dec 11 2026'
heroImage: '../../assets/blog-astro-actions.webp'
tags: ['astro', 'typescript', 'arquitectura']
---

La mayoría de los formularios en aplicaciones web modernas cargan una librería de estado, un validador en cliente, un manejador de envío con `fetch` y una capa de serialización JSON… solo para enviar cuatro campos de texto. En un sitio enfocado en **Zero-JS por defecto**, ese enfoque contradice toda la arquitectura.

Con **Astro Actions** y **Zod**, es posible procesar un formulario real en el servidor bajo demanda (**SSR opt-in**) manteniendo **0 KB de JavaScript en el cliente**, validación estricta de datos y retroalimentación accesible bajo **Progressive Enhancement**.

## El problema de depender solo del cliente

La validación HTML5 (`required`, `type="email"`, `minlength`) es una ayuda útil de experiencia de usuario, pero **nunca es una frontera de seguridad**: cualquier usuario o bot puede saltársela desde DevTools o enviando una petición `POST` directa con `curl`.

La regla de arquitectura es simple:

```text
Navegador (<form method="POST">)
  └──▶ Ruta SSR (/contacto/, prerender = false)
         └──▶ Astro Action (server.contact, accept: 'form')
                └──▶ Zod (contactSchema)
                       ├── Inválido ─▶ result.error.fields ─▶ role="alert"
                       └── Válido   ─▶ handler()           ─▶ HTTP 200 role="status"
```

## Paso 1: Esquema Zod como fuente única de verdad

En lugar de duplicar reglas entre el backend y las pruebas unitarias, definimos un esquema compartido en `src/schemas/contact.ts`:

```ts
import { z, type infer as zInfer } from 'astro/zod';

export const contactSchema = z.object({
  nombre: z
    .string({ message: 'El nombre es obligatorio' })
    .trim()
    .min(2, 'El nombre debe tener al menos 2 caracteres')
    .max(100, 'El nombre no puede exceder 100 caracteres'),
  email: z
    .string({ error: 'El correo electrónico es obligatorio' })
    .trim()
    .pipe(z.email({ error: 'Ingresa un correo electrónico válido' })),
  asunto: z
    .string({ message: 'El asunto es obligatorio' })
    .trim()
    .min(3, 'El asunto debe tener al menos 3 caracteres')
    .max(150, 'El asunto no puede exceder 150 caracteres'),
  mensaje: z
    .string({ message: 'El mensaje es obligatorio' })
    .trim()
    .min(10, 'El mensaje debe tener al menos 10 caracteres')
    .max(2000, 'El mensaje no puede exceder 2000 caracteres'),
});

export type ContactFormData = zInfer<typeof contactSchema>;
```

El uso de `.trim()` garantiza que cadenas compuestas únicamente por espacios en blanco sean rechazadas antes de evaluar `.min()`, y el tipo inferido `ContactFormData` se mantiene sincronizado automáticamente.

## Paso 2: Definir la Astro Action con `accept: 'form'`

En `src/actions/index.ts`, `defineAction` reemplaza la necesidad de crear un endpoint REST manual y parsear `request.formData()` a mano:

```ts
import { defineAction } from 'astro:actions';
import { contactSchema } from '../schemas/contact';

export const server = {
  contact: defineAction({
    accept: 'form',
    input: contactSchema,
    handler: async (input) => {
      // Punto de integración limpio para Resend, SendGrid o webhook
      return {
        success: true,
        nombre: input.nombre,
        message: '¡Gracias por contactarme! He recibido tu mensaje y te responderé lo antes posible.',
      };
    },
  }),
};
```

Si `contactSchema` falla, Astro **ni siquiera ejecuta el `handler`**: devuelve directamente un error tipado por campo (`ActionInputError`).

## Paso 3: Conectar la ruta SSR con accesibilidad WCAG

Para que la página pueda leer el resultado del `POST` en el servidor, `src/pages/contacto.astro` declara `export const prerender = false;` (convirtiéndose en la única ruta SSR del sitio) y consume `Astro.getActionResult(actions.contact)`:

```astro
---
import { actions, isInputError } from 'astro:actions';

export const prerender = false;

const result = Astro.getActionResult(actions.contact);
const inputErrors = isInputError(result?.error) ? result.error.fields : {};
const isSuccess = Boolean(result && !result.error && result.data?.success);
---

<form method="POST" action={actions.contact} novalidate>
  <input
    id="nombre"
    name="nombre"
    aria-invalid={inputErrors.nombre ? 'true' : undefined}
    aria-describedby={inputErrors.nombre ? 'nombre-error' : undefined}
  />
  {inputErrors.nombre && (
    <p id="nombre-error" role="alert">{inputErrors.nombre[0]}</p>
  )}
</form>
```

Dos detalles clave de accesibilidad e ingeniería aquí:

1. **`novalidate` en `<form>`:** Evita los globos inconsistentes de cada navegador y delega el 100 % de los mensajes al esquema Zod en español.
2. **Atributos ARIA sincronizados:** Cada campo fallido enlaza `aria-invalid="true"` (que además activa el borde rojo con `aria-invalid:border-red-600` en Tailwind) y `aria-describedby` apuntando al `<p role="alert">`, mientras la confirmación exitosa se anuncia con `role="status" aria-live="polite"`.

## ¿Por qué `GET /contacto/` también es SSR y se abre al instante?

Al declarar `prerender = false`, tanto `GET` como `POST` pasan por la función Serverless (Node 22 en Vercel). Sin embargo, el `GET` no consulta bases de datos externas y aprovecha el *prefetch* automático de `<ClientRouter />`, manteniendo una apertura prácticamente instantánea sin sacrificar el patrón *Progressive Enhancement*.

## Conclusión

Astro Actions + Zod demuestran que un formulario robusto, seguro y accesible **no requiere hidratar JavaScript en el cliente**. Aislar el SSR únicamente en `/contacto/` mantiene el 95 % del sitio en CDN estático y garantiza que ningún dato malformado llegue a la lógica de negocio.
