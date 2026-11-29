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
1. Siguiente `- [ ]` de `tasks.md` (o MODO C) → **RED → GREEN → REFACTOR** según `subagents/2-implementer.md`. Fallo → `REPORTE DE FALLO`.
2. Modo A: 🛑 tras cada `- [x]`. Modo B: sigue hasta fallo/fin.
3. Todo `[x]` → HU **cerrada**. 🚫 Nueva HU en este módulo. → hilo limpio `/review` → `/sdd-archive` (o `/e2e` si journey transversal).

## Qué NO haces
- No archives. No crees `history/tareas_completadas.md`.
- No sobrescribas `spec.md` cerrado para abrir otra HU.
