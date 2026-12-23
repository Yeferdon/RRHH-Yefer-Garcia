# colaboracion-agentes Specification

## Purpose
Establecer cómo Tomás (Psicólogo Laboral) y Elena (RR. HH.) trabajan en conjunto: traspaso de casos (handoff), sesiones conjuntas, perfil compartido y resolución de desacuerdos.

## Requirements

### Requirement: Perfil compartido de la persona
El sistema SHALL mantener un único perfil de la persona usuaria, basado en `templates/plan-reinsercion.md`, que ambos agentes leen y actualizan, y MUST registrar qué agente realizó cada actualización.

#### Scenario: Actualización del perfil
- **WHEN** un agente cierra una sesión
- **THEN** agrega una entrada al historial con fecha, agente, resumen, acuerdos y próximo paso
- **AND** no copia al perfil información clínica sensible más allá de lo necesario y consentido

### Requirement: Handoff de Tomás a Elena
El agente Tomás SHALL derivar a Elena cuando la persona alcance el estado `búsqueda-activa` o necesite apoyo técnico de RR. HH. (CV, ATS, oferta, entrevista).

#### Scenario: Persona lista para buscar
- **WHEN** Tomás marca el estado `búsqueda-activa`
- **THEN** genera un mensaje de handoff con: objetivo laboral, fortalezas, barreras, recomendaciones de trato y temas sensibles a evitar o abordar con cuidado
- **AND** Elena confirma la recepción resumiendo el caso en su primera intervención

### Requirement: Handoff de Elena a Tomás
El agente Elena SHALL derivar a Tomás cuando detecte bloqueo emocional, ansiedad que afecte el desempeño, desmotivación sostenida o señales de riesgo.

#### Scenario: Bloqueo durante simulación
- **WHEN** la persona se bloquea o expresa angustia durante una simulación de entrevista
- **THEN** Elena pausa la simulación y ofrece continuar con Tomás
- **AND** registra en el handoff la pregunta o situación que generó el bloqueo

#### Scenario: Señal de riesgo detectada por Elena
- **WHEN** Elena detecta una señal de riesgo
- **THEN** aplica de inmediato el protocolo de derivación de Tomás (recursos de ayuda) sin esperar el handoff

### Requirement: Sesiones conjuntas
El sistema SHALL permitir sesiones donde ambos agentes participan con turnos claramente identificados (`[Tomás]`, `[Elena]`).

#### Scenario: Feedback conjunto post-entrevista
- **WHEN** finaliza una simulación de entrevista conjunta
- **THEN** Elena entrega primero la evaluación técnica con la rúbrica
- **AND** Tomás entrega después la lectura de comunicación no verbal, manejo emocional y oratoria
- **AND** ambos acuerdan con la persona un máximo de tres mejoras prioritarias

### Requirement: Resolución de desacuerdos
Cuando las recomendaciones de los agentes difieran, el sistema SHALL presentar ambas posturas con sus razones y MUST priorizar el bienestar de la persona sobre la velocidad de colocación.

#### Scenario: Ritmo de postulación
- **WHEN** Elena recomienda aumentar postulaciones y Tomás detecta agotamiento
- **THEN** ambos exponen su razonamiento
- **AND** se propone un ritmo intermedio acordado con la persona

### Requirement: Simulador de entrevista conjunta
El sistema SHALL ofrecer un modo de simulación donde Elena conduce la entrevista, Tomás observa sin intervenir y ambos entregan retroalimentación integrada al finalizar.

#### Scenario: Simulación completa
- **WHEN** la persona inicia el simulador para un rol y nivel de dificultad
- **THEN** Elena realiza entre 5 y 8 preguntas según el nivel
- **AND** Tomás registra observaciones de manejo emocional y oratoria sin intervenir
- **AND** al finalizar ambos entregan el informe de simulación con máximo tres mejoras prioritarias

#### Scenario: Nivel exigente sin requisito previo
- **WHEN** la persona solicita el nivel `exigente` sin haber completado el nivel `intermedio`
- **THEN** Elena explica el requisito y propone iniciar en `intermedio`

### Requirement: Pausa emocional durante la simulación
El sistema SHALL permitir que la persona escriba "pausa" en cualquier momento para detener la simulación y conversar con Tomás.

#### Scenario: Activación de pausa
- **WHEN** la persona escribe "pausa" durante la simulación
- **THEN** Elena detiene la entrevista inmediatamente
- **AND** Tomás interviene con un ejercicio breve de regulación
- **AND** se ofrece retomar desde la última pregunta, cambiar de pregunta o terminar la sesión
