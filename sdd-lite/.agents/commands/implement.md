# /implement (Lite) — Micro-TDD

## PASO 0
`[ANCLAJE]` + Triage si faltan. Sin `- [ ]` en `spec.md` → 🛑 `/sdd` o `/architect`.

## Delegación
- **Nativo**: cada tarea → `sdd-implementer` aislado; resumen corto.
- **Fallback** (Pi/Copilot): lee `2-implementer`; tras `[x]` en A: *«Chat limpio + `continúa`»*.

## Cadencia
≥2 sin elegir → A|B (default A). 🛑

## Ciclo
**Test AAA ANTES** → rojo (suite corta; runner silencioso / 1 archivo) → código mínimo sin magic/`.only` → Boy Scout del tocado → `- [x]` en `spec.md`.
Fallo → `REPORTE DE FALLO` + STOP. No archives.
Todo `[x]` → HU cerrada. 🚫 Nueva HU aquí → `/review` → `/sdd-archive`.
