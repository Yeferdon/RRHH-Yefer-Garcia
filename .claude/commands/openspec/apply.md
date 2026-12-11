---
name: OpenSpec: Apply
description: Implementar un cambio OpenSpec aprobado y mantener las tareas sincronizadas.
category: OpenSpec
tags: [openspec, apply]
---
**Pasos**
1. Lee `changes/<id>/proposal.md`, `design.md` (si existe) y `tasks.md`.
2. Implementa las tareas en orden, con cambios mínimos y enfocados.
3. Verifica cada tarea contra los escenarios de los deltas.
4. Marca cada tarea completada con `- [x]`.
5. Usa `openspec show <id> --json --deltas-only` si necesitas más contexto.
