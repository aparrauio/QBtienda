# AGENTS.md — Quinde Blue

## Proyecto
Tienda online de regalos artesanales personalizados (Quito, Ecuador). Fuente de verdad: `README.md`. Specs en `docs/specs/`; convenciones detalladas en `docs/convenciones.md`.
- **v1:** catálogo, ficha con secuencia de fotos, personalizador por modelos base, checkout sin cuenta (transferencia y luego Payphone), panel de productos y pedidos, y analítica con consentimiento (F13).
- **Fase 2, no implementar ni migrar:** visor 3D, "Crea tu propia caja" y configurador de cajas, editor por bloques, código por correo, importación de clientes, cupones y lanzamientos.

## Stack
- TypeScript, Node.js 22, npm workspaces. Tienda: Astro SSR con islas React, Tailwind, nanostores y Zod.
- Panel: Vite + React + Refine. Datos: Supabase (PostgreSQL con RLS, Auth con MFA, Storage, pg_cron).
- Pagos: Payphone. Analítica: GA4 y píxel de Meta. Tests: Vitest, pgTAP y Playwright.
- Hosting: Hostinger, sin procesos en segundo plano, WebSockets ni Redis; peticiones de 120 s como máximo.

## Estructura prevista
`apps/tienda/` (tienda y `/api`) · `apps/admin/` (panel) · `packages/shared/` (tipos, Zod, precios) · `supabase/` (migraciones, pgTAP, seed) · `tests/e2e/` · `docs/specs/`.

## Comandos (previstos)
- `npm install` · `npm run dev -w apps/tienda` · `npm run dev -w apps/admin` · `npm run db:reset` · `npm run fixtures:sql`
- `npm test`: tests unitarios, de integración y pgTAP. `npx playwright test`: E2E.

## Cómo trabajar un ticket
1. Leer la spec en `docs/specs/` y la historia del README. Sin spec, o sin wireframes aprobados si hay interfaz, no se empieza.
2. Escribir primero los tests: casos en `casos-precio.json`, pgTAP y Vitest.
3. Implementar en una rama `tipo/QB-XX-descripcion`; nunca trabajar directamente en `main`.
4. Con `npm test` en verde, abrir una PR hacia `main` con la plantilla.

## Convenciones
- Dominio en español (`pedido`, `producto`, `modeloBase`); camelCase en TypeScript; snake_case en SQL.
- Rutas REST bajo `/api`; errores `{ codigo, mensaje, detalles }`; textos de interfaz en español.
- Montos en centavos (enteros). Commits: Conventional Commits con `[QB-XX]`.

## Reglas
- Nunca leer ni modificar `.env*` (salvo `.env.example`); nunca escribir credenciales en el código.
- Claves secretas (service role, Payphone) solo en el servidor; al navegador solo llegan variables `PUBLIC_`.
- El precio nunca viene del navegador y el pago se confirma en el servidor. Toda tabla nueva lleva RLS.
- Tareas programadas en `pg_cron`; no agregar workers, colas ni WebSockets.
- No generar imágenes de producto con IA: la marca usa solo contenido propio.
- Ninguna funcionalidad se implementa sin una spec en `docs/specs/`. Ejecutar `npm test` antes de dar una tarea por terminada.
