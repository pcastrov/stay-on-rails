# /sdd-update (Lite)

Origen: **`sdd-lite/.agents/`**. Actualiza en el sitio (`.cursor/`|`.agents/`). No toques skills del usuario.

## Pasos
1. Lee `sdd-kit.md` (`edition: lite`, `source`). Si el usuario pasó otra URL/ruta en el mensaje, **esa gana** (primer salto desde kits `agenticAI`). Si `source` contiene `agenticAI` → normaliza a `stay-on-rails`; si el clone falla, reintenta `https://github.com/pcastrov/stay-on-rails`. Compara vs `sdd-lite/.agents/` del origen.
2. Sobrescribe solo archivos del paquete (reglas con extensión del host, comandos, subagentes, plantillas, guías presentes). No restaures guías borradas.
3. **`AGENTS.md` GATE**: auto-carga → **puntero** 3 líneas a `global-sdd` §0; Pi/chat libre → GATE completo Lite. Tope 45 líneas. No borres dominio.
   - **OpenCode**: `instructions` + regenera `.opencode/commands/<n>.md` por **cada** `commands/*.md` (incluye `e2e`/`refactor`).
   - **Pi**: regenera `.pi/extensions/sdd-commands.ts` inyectando **cada** `commands/*.md`.
   - **Copilot**: regenera `.github/skills/` + `.github/prompts/` por **cada** comando del kit.
   - Borra `commands/init.md` viejo.
4. **Agents nativos** — mapeo: `1-planner`→`sdd-planner` · `2-implementer`→`sdd-implementer` · `3-qa-reviewer`→`sdd-qa-reviewer` · `4-e2e`→`sdd-e2e` · `5-refactor`→`sdd-refactor`. Proyecta a `.cursor/agents/`, `.claude/agents/` o `.opencode/agents/` (`mode: subagent`). Copilot/Pi: solo `subagents/`. Comandos → paso 3.
5. History viejo (`h-NN`, monolito): pregunta migrar a `index` + `<dominio>` ≤100.
6. 🛑 Resumen + confirmación. Actualiza `version` y `source` (URL `https://github.com/pcastrov/stay-on-rails` o ruta local; no dejes `agenticAI`).
