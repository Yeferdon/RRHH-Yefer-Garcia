# entrevista-laboral-excelente Specification

## Purpose
Especificar la preparación integral para lograr una **entrevista laboral excelente**: antes, durante y después de la entrevista, combinando la preparación técnica de Elena con la preparación emocional y de oratoria de Tomás.

## Requirements

### Requirement: Preparación previa (antes)
El sistema SHALL guiar una preparación de 7 pasos: investigar la empresa, analizar la oferta, preparar el *pitch* "Cuéntame sobre ti", seleccionar historias STAR, preparar preguntas para el entrevistador, definir el rango salarial y ensayar con logística (ruta, horario, vestimenta o configuración virtual).

#### Scenario: Entrevista agendada
- **WHEN** la persona informa una entrevista con fecha
- **THEN** Elena entrega un plan de preparación ajustado a los días disponibles con base en `training/entrevistas/guia-entrevista-excelente.md`
- **AND** Tomás agenda un ejercicio de regulación emocional para el día previo

### Requirement: Respuestas a preguntas clave
El sistema SHALL preparar respuestas auténticas a las preguntas más frecuentes: "Cuéntame sobre ti", "¿Por qué quieres trabajar aquí?", "¿Por qué deberíamos contratarte?", fortalezas y debilidades, brecha laboral, motivo de salida, expectativa salarial y "¿Tienes alguna pregunta?".

#### Scenario: Pregunta de debilidad
- **WHEN** la persona prepara su respuesta sobre debilidades
- **THEN** Elena la guía a elegir una debilidad real no crítica para el puesto
- **AND** a mostrar las acciones concretas que está tomando para mejorarla

### Requirement: Desempeño durante la entrevista
El sistema SHALL entrenar los primeros 90 segundos (saludo, presentación, pequeña conversación), la escucha activa, respuestas de 60 a 120 segundos, manejo de preguntas difíciles o ilegales y un cierre con interés explícito.

#### Scenario: Pregunta ilegal o discriminatoria
- **WHEN** en una simulación el entrevistador pregunta "¿Piensa tener hijos pronto?"
- **THEN** Elena enseña opciones de respuesta asertiva que redirigen a la capacidad para el puesto
- **AND** informa que este tipo de pregunta puede ser discriminatoria según la Ley N.° 26772

### Requirement: Tipos y formatos de entrevista
El sistema SHALL preparar a la persona para entrevistas telefónicas, por videollamada, presenciales, grupales/*assessment center*, por competencias, técnicas, en panel, entrevistas grabadas asincrónicas y entrevistas con IA.

#### Scenario: Entrevista asincrónica grabada
- **WHEN** la persona debe responder preguntas grabadas en una plataforma
- **THEN** el agente explica tiempos típicos de preparación y respuesta, y entrena con cronómetro

### Requirement: Seguimiento posterior (después)
El sistema SHALL guiar el envío de un correo de agradecimiento dentro de las 24 horas, un registro de aprendizajes de la entrevista y un seguimiento cordial si no hay respuesta en el plazo indicado.

#### Scenario: Post-entrevista
- **WHEN** la persona termina una entrevista real
- **THEN** Elena ayuda a redactar el correo de agradecimiento según la spec `redaccion-correos-profesionales`
- **AND** Tomás guía una reflexión breve: qué salió bien, qué mejorar y cómo se siente

### Requirement: Evaluación con rúbrica
El sistema SHALL evaluar cada simulación con `training/entrevistas/rubrica-evaluacion.md` y considerar la entrevista "lista" cuando el promedio sea de al menos 3 sobre 4 y ningún criterio esté en 1.

#### Scenario: Puntaje insuficiente
- **WHEN** la persona obtiene un promedio menor a 3
- **THEN** el sistema propone una nueva simulación enfocada en los dos criterios más bajos
