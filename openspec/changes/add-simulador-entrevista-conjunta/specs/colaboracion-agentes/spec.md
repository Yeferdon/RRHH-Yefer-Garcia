## ADDED Requirements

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
