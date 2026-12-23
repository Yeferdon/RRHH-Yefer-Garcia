## Why
Las personas en reinserción suelen fallar en entrevistas no por falta de competencias técnicas, sino por ansiedad, bloqueo o respuestas poco estructuradas. Hoy Elena evalúa el contenido y Tomás trabaja lo emocional por separado; falta un **simulador de entrevista conjunta** donde ambos observen la misma entrevista y entreguen una retroalimentación integrada.

## What Changes
- Agregar el modo **"Simulador de entrevista conjunta"**: Elena entrevista, Tomás observa en silencio y ambos dan feedback al final.
- Agregar un **semáforo emocional** que la persona puede activar en cualquier momento ("pausa") para pasar a Tomás.
- Agregar un **informe de simulación** estandarizado (`templates/informe-sesion.md`, sección Simulación).
- Agregar niveles de dificultad: `básico`, `intermedio`, `exigente` (reclutador con repreguntas).

## Impact
- Specs afectadas: `colaboracion-agentes`
- Archivos afectados: `agents/protocolo-colaboracion.md`, `agents/elena/system-prompt.md`, `agents/tomas/system-prompt.md`, `templates/informe-sesion.md`
- Sin cambios incompatibles.
