# Convenciones del proyecto

Complementa `AGENTS.md`. El detalle completo está en el `README.md`.

## Specs
- Una spec por ticket en `docs/specs/QB-XX-nombre.md`, con: objetivo, historia relacionada, criterios de aceptación, casos de prueba y fuera de alcance.
- Si la funcionalidad tiene interfaz, la spec enlaza los wireframes aprobados por Gaby.

## Calidad
- WCAG 2.1 AA, con diseño pensado primero para el celular (375 px).
- Lighthouse en móvil: rendimiento de 90 o más y accesibilidad de 95 o más; LCP menor a 2,5 s en la ficha de producto.
- JavaScript por isla: 40 KB comprimidos como máximo.

## Base de datos
- Migraciones SQL versionadas en `supabase/migrations/`; nunca editar una migración ya aplicada.
- Cambios de esquema con el criterio de "expandir y luego contraer".
- Regenerar `packages/shared/src/database.types.ts` después de cada cambio de esquema.
- La lógica crítica va en funciones SQL con `security definer` y `search_path` vacío.

## Seguridad
- `POST /api/pedidos` exige la cabecera `Idempotency-Key`.
- Los mismos esquemas Zod validan en el cliente y en el servidor.
- En el panel, escribir exige MFA (`es_admin()`).

## Privacidad (LOPDP)
- La casilla de promociones viene desmarcada por defecto.
- Sin datos personales en logs, URLs ni eventos de analítica.

## Registro de prompts
- Los prompts relevantes de cada tarea se agregan a `prompts.md`, en la sección de su etapa.
