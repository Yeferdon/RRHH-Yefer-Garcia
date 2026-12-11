---
name: OpenSpec: Proposal
description: Crear una nueva propuesta de cambio OpenSpec y validarla estrictamente.
category: OpenSpec
tags: [openspec, change]
---
**Guardrails**
- Prioriza implementaciones mínimas y directas.
- Mantén el cambio acotado a lo solicitado.
- Lee `openspec/AGENTS.md` y `openspec/project.md` antes de empezar.
- No escribas implementación en esta etapa: solo documentos de propuesta.

**Pasos**
1. Revisa `openspec list` y `openspec list --specs` y el contenido relacionado.
2. Elige un `change-id` en kebab-case con verbo inicial y crea `proposal.md`, `tasks.md`, `design.md` (si aplica) en `openspec/changes/<id>/`.
3. Escribe deltas en `changes/<id>/specs/<capacidad>/spec.md` con `## ADDED|MODIFIED|REMOVED Requirements` y al menos un `#### Scenario:` por requisito.
4. Ejecuta `openspec validate <id> --strict` y corrige los errores.
