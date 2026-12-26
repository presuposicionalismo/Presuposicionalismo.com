# Pendientes técnicos

## `astro preview` no soporta el adapter de Vercel

- **Archivo:** N/A (limitación de `@astrojs/vercel`)
- **Qué falta:** `npx astro preview` falla con _"The @astrojs/vercel adapter does not support the preview command"_. Para probar un build de producción localmente hay que servir `dist/client` con otra herramienta (ej. `npx serve dist/client`) o usar `vercel dev`.
- **Qué se necesita:** nada que arreglar — es una limitación conocida del adapter. Dejar documentado para no perder tiempo la próxima vez que alguien intente `astro preview`.
- **Detectado:** 2026-08-03
