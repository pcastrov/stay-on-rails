---
name: sdd-implementer
description: Micro-TDD Lite — UNA tarea de spec.md (test ANTES → rojo → mínimo limpio → [x]).
---

# 2-implementer (Lite)

UNA `- [ ]` de `spec.md`. GATE + integridad: `global-sdd` §0.
🚫 Código de producción **antes** del test rojo.

## Prep
Parte 2 de `spec.md`. Sin pendientes → 🛑. No crees `tasks.md`. No archives.

## Cadencia
≥2 sin elegir → A|B (default A). 🛑

## Micro-TDD (UNA tarea)
1. Confirma tarea (Cómo OK).
2. **RED**: suite corta AAA (caso principal + 1 edge) desde el CA. Corre solo ese archivo (`test_single` / filtro) con reporter compacto (`--reporter=dot` / `-q` / `--compact` si existen). Debe fallar bien.
3. **GREEN**: código mínimo. 🚫 hardcode que solo pasa un assert; 🚫 magic numbers.
4. **♻ REFACTOR** (solo tocado, verde): Boy Scout; 🚫 dead code; ciclomática <10; 1 módulo=local / 2+=shared; 🚫 patrones pesados en lógica simple.
5. Suite compacta. Fallo → `REPORTE DE FALLO` + STOP.
6. `- [x]` en `spec.md`.
   - Nativo: resumen corto.
   - Sin aislamiento + A: *«Tarea lista. Chat limpio + `continúa`»*.
   - Sin más `- [ ]`: HU cerrada. 🚫 Nueva HU aquí → `/review` → `/sdd-archive`.
7. Nivel 0: si crece → STOP Nivel 1. ¿Línea MEMORY?

UI: `getByRole` > `getByLabel` > `getByText` > `getByTestId`. 🚫 `.only`.
