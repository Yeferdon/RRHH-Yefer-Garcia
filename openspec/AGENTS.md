# OpenSpec Instructions

Instrucciones para asistentes de IA que usan OpenSpec en este repositorio.

## TL;DR

- Busca trabajo existente: `openspec spec list --long`, `openspec list`
- Decide el alcance: ¿capacidad nueva o modificación de una existente?
- Elige un `change-id` único en kebab-case con verbo inicial (`add-`, `update-`, `remove-`, `refactor-`)
- Crea: `proposal.md`, `tasks.md`, `design.md` (si hace falta) y deltas de specs por capacidad afectada
- Escribe deltas con `## ADDED|MODIFIED|REMOVED|RENAMED Requirements`; incluye al menos un `#### Scenario:` por requisito
- Valida: `openspec validate <change-id> --strict`
- Solicita aprobación: **no implementes hasta que la propuesta esté aprobada**

## Flujo en tres etapas

### Etapa 1: Crear cambios
Crea una propuesta cuando:
- Agregues una capacidad o comportamiento a un agente
- Cambies criterios de evaluación, protocolos de derivación o handoff
- Agregues o retires material de entrenamiento que cambie lo que un agente recomienda

No necesitas propuesta para: erratas, formato, actualizar un enlace o fecha de revisión sin cambiar el comportamiento.

### Etapa 2: Implementar cambios
1. Lee `proposal.md`, `design.md` (si existe) y `tasks.md`
2. Implementa las tareas en orden
3. Marca cada tarea con `- [x]` al completarla

### Etapa 3: Archivar cambios
Tras el despliegue: `openspec archive <change-id> --yes`. Esto mueve el cambio a `changes/archive/YYYY-MM-DD-<change-id>/` y fusiona los deltas en `specs/`.

## Estructura de directorios

```
openspec/
├── project.md              # Convenciones del proyecto
├── specs/                  # Verdad actual: lo que ESTÁ construido
│   └── [capacidad]/
│       └── spec.md
├── changes/                # Propuestas: lo que DEBERÍA cambiar
│   ├── [change-id]/
│   │   ├── proposal.md
│   │   ├── tasks.md
│   │   ├── design.md
│   │   └── specs/[capacidad]/spec.md   # Deltas
│   └── archive/
```

## Formato de specs

```markdown
# <capacidad> Specification

## Purpose
Una o dos frases.

## Requirements
### Requirement: Nombre del requisito
El sistema SHALL ...

#### Scenario: Nombre del escenario
- **WHEN** condición
- **THEN** resultado esperado
- **AND** resultado adicional
```

Reglas críticas:
- Los escenarios usan **exactamente** cuatro numerales: `#### Scenario:`
- Cada requisito usa `SHALL` o `MUST` en su enunciado
- Para `MODIFIED`, copia el requisito completo y edítalo (el archivo reemplaza el bloque entero)

## Capacidades actuales

| Capacidad | Descripción |
|---|---|
| `agente-tomas-psicologo-laboral` | Rol, límites éticos y funciones del psicólogo laboral |
| `agente-elena-rrhh` | Rol de RR. HH.: entrevistas, criterios y contratación |
| `colaboracion-agentes` | Handoff, sesiones conjuntas y perfil compartido |
| `filtros-ats` | Entrenamiento para CVs compatibles con ATS |
| `bolsas-trabajo-lima-latam` | Recomendación de portales y estrategia de búsqueda |
| `habilidades-blandas` | Diagnóstico y entrenamiento de competencias blandas |
| `oratoria-natural` | Entrenamiento de comunicación oral natural |
| `ruta-reinsercion-upskilling` | Ruta de reinserción y plan de upskilling |
| `cv-ganador` | Construcción de CV ganador, LinkedIn y carta de presentación |
| `entrevista-laboral-excelente` | Preparación antes, durante y después de la entrevista |
| `redaccion-correos-profesionales` | Correos y mensajes profesionales del proceso de selección |
