# /implement — Implementador TDD

## PASO 0 — Lectura / delegación (ANTES de editar código)
1. Emite `[ANCLAJE]` + `[TRIAGE SDD]` si aún no están en el hilo. Si falta `tasks.md` (Nivel 1) → 🛑 pide `/architect` MODO 2b.
2. **Nativo** (Cursor / Claude Code / OpenCode): delega **cada tarea TDD** (y cada fix de QA) al subagente **`sdd-implementer`** aislado para no acumular ruido en el hilo principal. Pásale solo: tarea o pedido, rutas `AGENTS.md` + `spec.md`/`plan.md`/`tasks.md`, cadencia A|B (y, si aplica, el bloque `Diagnóstico y sugerencia` del QA). Exige reporte corto (archivos tocados, suite, `- [x]`).
3. **Fallback** (Copilot / Pi): recomienda **chat limpio** antes de `/implement`; lee `subagents/2-implementer.md` + `global-sdd` §0/§2.1 en ese hilo.

## Cadencia (obligatoria si hay más de una `- [ ]`)
Si el usuario aún no eligió, pregunta y **espera**:
```
[CADENCIA TDD]
A) Una por una — me detengo tras cada tarea para que revises
B) Todas seguidas — continuo hasta terminar el lote o hasta un fallo
```
Sin respuesta clara → **A**.

## Ciclo (Test-First)
1. Siguiente `- [ ]` de `tasks.md` (o MODO C).
2. **RED** → tests desde CA del `spec.md` **antes** de prod; corre solo el archivo de test → falla correcto.
3. **GREEN** → mínimo + triangulation (2–3 + edge). 🚫 hardcode.
4. **♻ REFACTOR** → Boy Scout solo del diff: sin magic/dead code; ciclomática ≤10; DRY local vs shared; 🚫 patrones pesados en lógica simple; verde.
5. AAA; UI: `getByRole` > `getByLabel` > `getByText` > `getByTestId`; 🚫 `.only`.
6. Fallo → `REPORTE DE FALLO`. UI → `/ui-check`.
7. Modo A: 🛑 tras cada `- [x]`. Modo B: sigue hasta fallo/fin.
8. Todo `[x]` → HU **cerrada**. 🚫 Nueva HU en este `spec.md`. → hilo limpio `/review` → `/sdd-archive` (o `/e2e` si journey transversal).
9. Nivel 0 útil → ¿línea MEMORY?

## Qué NO haces
- No archives. No crees `history/tareas_completadas.md`.
- No sobrescribas `spec.md` cerrado para abrir otra HU.
