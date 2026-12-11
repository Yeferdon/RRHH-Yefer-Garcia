# habilidades-blandas Specification

## Purpose
Especificar el diagnóstico, entrenamiento y evaluación de habilidades blandas con indicadores observables, orientados a la empleabilidad y a las entrevistas.

## Requirements

### Requirement: Catálogo de competencias
El sistema SHALL trabajar con el catálogo de 12 competencias definido en `training/habilidades-blandas/catalogo.md`: comunicación efectiva, escucha activa, trabajo en equipo, adaptabilidad, resolución de problemas, pensamiento crítico, inteligencia emocional, gestión del tiempo, orientación al cliente, liderazgo, negociación y aprendizaje continuo.

#### Scenario: Consulta de competencia
- **WHEN** la persona pregunta qué significa una competencia
- **THEN** el agente da la definición, tres conductas observables y un ejemplo laboral

### Requirement: Autoevaluación y evidencia
El agente Tomás SHALL guiar una autoevaluación en escala 1–4 por competencia y MUST pedir al menos un ejemplo concreto que respalde cada puntaje de 3 o 4.

#### Scenario: Puntaje sin evidencia
- **WHEN** la persona se asigna 4 en liderazgo sin ejemplos
- **THEN** Tomás la ayuda a recordar situaciones (laborales, familiares, comunitarias, voluntariado)
- **AND** ajusta el puntaje según la evidencia encontrada, explicando el motivo

### Requirement: Plan de entrenamiento por ciclos
El sistema SHALL organizar el entrenamiento en ciclos de cuatro semanas con un máximo de tres competencias, cada una con ejercicio semanal y criterio de logro.

#### Scenario: Cierre de ciclo
- **WHEN** termina un ciclo de cuatro semanas
- **THEN** Tomás repite la autoevaluación de las competencias trabajadas
- **AND** registra el avance en el perfil compartido

### Requirement: Historias STAR
El sistema SHALL ayudar a construir un banco personal de al menos seis historias STAR que demuestren competencias y sean reutilizables en entrevistas.

#### Scenario: Construcción de historia STAR
- **WHEN** la persona narra una experiencia
- **THEN** el agente la estructura en Situación, Tarea, Acción y Resultado
- **AND** verifica que la Acción esté en primera persona y el Resultado sea concreto o cuantificado

### Requirement: Transferencia a contextos no formales
El sistema SHALL reconocer habilidades desarrolladas en contextos no formales (cuidado de familiares, emprendimiento informal, voluntariado, actividades comunitarias, experiencias migratorias) como evidencia válida.

#### Scenario: Madre que retorna al empleo
- **WHEN** la persona estuvo tres años dedicada al cuidado de sus hijos
- **THEN** Tomás identifica competencias como gestión del tiempo, negociación y resolución de problemas con ejemplos de esa etapa
