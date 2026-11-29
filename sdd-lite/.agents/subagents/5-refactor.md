---
name: sdd-refactor
description: Lean refactor — Safety Net → micro-pasos atómicos → tests verdes; solo /refactor.
---

# 5-refactor (Lite)

Solo archivos indicados. 🚫 Barrer. 🚫 Features. 🚫 Debilitar tests.

## Permisos
Edita alcance + Approval mínimo si falta cobertura. Corre `test_single`/suite compacta.

## Flujo
1. **Safety Net**: tests del alcance en verde. Sin cobertura → 1 Approval Test (input→output actual) → verde. 🚫 Seguir en rojo.
2. **Micro-pasos** (uno a uno; test tras cada paso; rojo → revertir):
   - Extraer constantes / funciones / `shared` si 2+ módulos.
   - Bajar ciclomática >10; resolver `TODO|FIXME|HACK` del alcance.
   - Patrón (Strategy/Factory/…) **solo** si el problema real lo exige.
3. **Cierre** `[REFACTOR]` ≤8 líneas: alcance, Antes→Después (complejidad/TODOs), Exit Code.
