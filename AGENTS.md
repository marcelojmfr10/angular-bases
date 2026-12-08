# AGENTS.md — 02-bases

Fundamentos de Angular: contador, héroe y lista de personajes de Dragon Ball.

## Stack

- Angular 19.0.0
- TypeScript 5.6.2
- RxJS 7.8.0

## Comandos

Gestor de paquetes: `pnpm`.

| Comando | Ejecuta |
|---|---|
| `pnpm start` | `ng serve` |
| `pnpm run build` | `ng build` |
| `pnpm run watch` | `ng build --watch --configuration development` |
| `pnpm test` | `ng test` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/app/pages/` | Pantallas: counter, hero, dragonball, dragonball-super |
| `src/app/components/` | dragonball/ (list, add) y shared/navbar |
| `src/app/services/` | `DragonballService`: estado compartido |
| `src/app/interfaces/` | Tipos de personajes |

## Arquitectura

- Rutas directas (sin lazy loading): `/`, `/dragonball`, `/dragonball-super`, `/hero`.
- Páginas componen componentes presentacionales; `dragonball-super` comparte lógica vía servicio inyectable.

## Convenciones

- Componentes standalone (sin NgModules), bootstrap con `bootstrapApplication` y providers en `app.config.ts`.
- Rutas en `app.routes.ts`; una pantalla nueva = página en `pages/` + entrada en rutas.
- Archivos `*.component.ts` con plantilla `.html` separada.

Más detalle en [README.md](./README.md).
