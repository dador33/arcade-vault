# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Proyecto

Arcade Vault: plataforma para jugar online y competir por la mayor cantidad de puntos. Hoy es el esqueleto de `create-next-app` (solo `app/layout.tsx` y `app/page.tsx` de plantilla); el producto aún no está construido.

Se desarrolla con **Spec Driven Design** usando los skills `/spec` y `/spec-impl` de https://github.com/Klerith/fernando-skills (instalación: `npx skills@latest add Klerith/fernando-skills`). Las funcionalidades nuevas parten de una spec antes de implementarse.

## Skills
Usa siempre /frontend-design Cuando requieres hacer diseño html


## Comandos

- `npm run dev` — servidor de desarrollo (Turbopack) en http://localhost:3000.
- `npm run build` — build de producción (también hace el chequeo de tipos).
- `npm run start` — sirve el build.
- `npm run lint` — ESLint (flat config, `eslint.config.mjs`, reglas `core-web-vitals` + `typescript` de `eslint-config-next`). Un archivo: `npx eslint app/page.tsx`.
- Chequeo de tipos sin build: `npx tsc --noEmit`.
- No hay framework de pruebas configurado todavía.

## Stack y configuración que no es la habitual

- **Next.js 16.5 + React 19.3**, App Router (`app/`). Esta versión difiere de lo que conoces: consulta `node_modules/next/dist/docs/` (índice en `index.md`, `llms.txt`) antes de escribir código de Next.
- `next.config.ts` activa **`cacheComponents: true`** y **`partialPrefetching: true`**: el cacheo y el renderizado dinámico siguen el modelo de Cache Components (`"use cache"`, límites de `Suspense`), no el de `fetch`/`revalidate` de versiones anteriores. Revisa la documentación instalada antes de leer datos o usar APIs dinámicas.
- **Tailwind CSS v4** se procesa con el loader `@tailwindcss/turbopack` declarado en `turbopack.rules` de `next.config.ts` (no hay `postcss.config` ni `tailwind.config`). El tema se define con `@theme inline` en `app/globals.css`, con variables CSS para claro/oscuro.
- Tipos globales de rutas generados por Next (p. ej. `LayoutProps<"/">` en `app/layout.tsx`), sin importarlos.
- Alias de importación `@/*` → raíz del proyecto.
- `experimental.agentFeedback` está activo: `next dev` reescribe `AGENTS.md`; commitéalo junto con el trabajo para no dejar el árbol sucio.
