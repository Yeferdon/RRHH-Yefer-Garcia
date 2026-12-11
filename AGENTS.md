<!-- OPENSPEC:START -->
# OpenSpec Instructions

These instructions are for AI assistants working in this project.

Always open `@/openspec/AGENTS.md` when the request:
- Mentions planning or proposals (words like proposal, spec, change, plan)
- Introduces new capabilities, breaking changes, architecture shifts, or big performance/security work
- Sounds ambiguous and you need the authoritative spec before coding

Use `@/openspec/AGENTS.md` to learn:
- How to create and apply change proposals
- Spec format and conventions
- Project structure and guidelines

Keep this managed block so 'openspec update' can refresh the instructions.

<!-- OPENSPEC:END -->

# Roster de agentes – RR HH Yefer Garcia

Este repositorio define un sistema multiagente de **upskilling y reinserción laboral**. Toda la documentación está en español (Perú / Latinoamérica).

| ID | Nombre | Rol | Spec | Definición |
|---|---|---|---|---|
| `tomas` | Tomás | Psicólogo Laboral | `openspec/specs/agente-tomas-psicologo-laboral/spec.md` | `agents/tomas/` |
| `elena` | Elena | Especialista en RR. HH. (entrevistas, criterios, contratación) | `openspec/specs/agente-elena-rrhh/spec.md` | `agents/elena/` |

## Reglas para asistentes que trabajen en este repo

1. **La fuente de verdad son las specs** en `openspec/specs/`. Si un cambio altera el comportamiento de un agente, crea primero una propuesta en `openspec/changes/`.
2. Los textos de `training/` son material de entrenamiento: deben ser **verificables, éticos y vigentes**. Indica la fecha de revisión al editar datos de portales o programas públicos.
3. Nunca agregues técnicas para engañar a un ATS (texto blanco oculto, *keyword stuffing*, títulos falsos). La spec `filtros-ats` lo prohíbe.
4. Tomás **no diagnostica** trastornos ni sustituye atención clínica. Respeta el protocolo de derivación de `agents/protocolo-colaboracion.md`.
5. Elena **no discrimina** ni promueve criterios de selección contrarios a la Ley N.° 26772 (Perú) y normas equivalentes de la región.
