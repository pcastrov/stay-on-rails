# /e2e — Critical User Journeys (Playwright)

On-demand. 🚫 No mezclar con TDD unitario del `/implement`. Escribe tests que quedan en el repo (chequeo visual puntual sin tests → `/ui-check`).

## Args (opcionales, combinables)
| Token | Efecto |
|-------|--------|
| _(ninguno)_ | `desktop` **headed** |
| `desktop` / `mobile` / `tablet` | un project |
| `all` | 3 projects |
| `headless` | `HEADLESS=true` (local sin UI) |

Ej.: `/e2e` · `/e2e mobile` · `/e2e all headless`

## PASO 0 — Lectura / delegación
1. Emite `[ANCLAJE]` si falta. Pasa args + rutas `AGENTS.md` + `MEMORY.md` + `history/index.md` (+ `spec.md` del journey si ya se conoce).
2. **Nativo** (Cursor / Claude / OpenCode): delega a **`sdd-e2e`** aislado. Exige bloque `[E2E]` corto.
3. **Fallback** (Copilot / Pi): chat limpio; lee `subagents/4-e2e.md` en ese hilo.

## Qué hace el rol (resumen)
Pirámide 5–10% (solo journeys transversales) → bootstrap CI-ready si falta config → POM responsive → 🚫 `waitForTimeout` → correr con `--reporter=line` (local desktop por defecto). Detalle operativo: `4-e2e.md`.

## Qué NO
- No escanees todo el repo. No E2E de CRUD hoja.
- No archives. No debilites unit/integration.
- Tras verde de journey que cierra flujo transversal: recuerda `/sdd-archive` si la HU ya estaba `[x]`.
