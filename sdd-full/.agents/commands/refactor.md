# /refactor — Refactorización segura (on-demand)

On-demand. 🚫 No sustituye `/implement` (features) ni `/e2e`.

## Args
| Forma | Ejemplo |
|-------|---------|
| Módulo | `/refactor specs/003-billing/` |
| Archivos | `/refactor app/Services/Invoice.php …` |
| Deuda | `/refactor TODOs` · `/refactor deuda review` |

Sin args claros → 🛑 pide módulo o rutas.

## PASO 0 — Lectura / delegación
1. Emite `[ANCLAJE]` si falta. Pasa alcance + `AGENTS.md` (+ `spec`/`MEMORY` solo si ancla contratos).
2. **Nativo** (Cursor / Claude / OpenCode): delega a **`sdd-refactor`** aislado. Exige bloque `[REFACTOR]`.
3. **Fallback** (Copilot / Pi): chat limpio; lee `subagents/5-refactor.md` en ese hilo.

## Qué hace (resumen)
Safety Net verde (o Approval) → diagnóstico del alcance → micro-pasos Mikado/Parallel/Strangler → patrones **solo** si el problema lo exige → cierre Antes/Después. Detalle: `5-refactor.md`.

## Qué NO
- No refactorices en rojo. No debilites tests. No features nuevas.
