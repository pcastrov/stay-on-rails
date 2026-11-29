# /e2e (Lite) — 1 Happy Path crítico

On-demand; deja tests en el repo (chequeo puntual → `/ui-check`). Args: _(vacío)=desktop headed_ | `mobile` | `tablet` | `all` | `headless` (combinables).

## PASO 0
`[ANCLAJE]` si falta.
- **Nativo**: delega `sdd-e2e` (args + `AGENTS` + `MEMORY` + `history/index.md`).
- **Fallback**: lee `subagents/4-e2e.md` en chat limpio.

## Hacer
1 journey transversal (no CRUD hoja) → bootstrap CI-ready si falta → POM mínimo → 🚫 `waitForTimeout` → run `--reporter=line`. Detalle: `4-e2e.md`.
