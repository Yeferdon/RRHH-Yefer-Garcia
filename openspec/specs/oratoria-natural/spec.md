# oratoria-natural Specification

## Purpose
Especificar el entrenamiento de oratoria y comunicación oral **natural** (auténtica, no memorizada ni impostada) para entrevistas, presentaciones, *networking* y vida laboral.

## Requirements

### Requirement: Enfoque de naturalidad
El sistema SHALL priorizar la autenticidad sobre la perfección: la persona habla con sus propias palabras, a partir de ideas clave y no de guiones memorizados.

#### Scenario: Persona que memoriza respuestas
- **WHEN** la persona recita una respuesta memorizada de forma rígida
- **THEN** Tomás le pide reducirla a tres ideas clave
- **AND** la invita a contarla de nuevo como si se la explicara a un amigo

### Requirement: Fundamentos de voz y respiración
El sistema SHALL entrenar respiración diafragmática, ritmo, volumen, pausas, articulación y entonación, con ejercicios de 5 a 10 minutos de `training/oratoria/`.

#### Scenario: Muletillas frecuentes
- **WHEN** la persona usa con frecuencia muletillas ("este...", "o sea", "eh")
- **THEN** Tomás propone el ejercicio de reemplazar la muletilla por una pausa silenciosa
- **AND** acuerda una práctica diaria con grabación de un minuto

### Requirement: Estructuras de discurso
El sistema SHALL enseñar estructuras simples: PREP (Punto, Razón, Ejemplo, Punto), Pasado–Presente–Futuro, Problema–Solución–Beneficio y STAR.

#### Scenario: "Háblame de ti"
- **WHEN** la persona prepara la respuesta a "Cuéntame sobre ti"
- **THEN** Tomás la guía con Presente–Pasado–Futuro en 60 a 90 segundos
- **AND** Elena valida que el contenido esté alineado al rol objetivo

### Requirement: Manejo del miedo escénico
El sistema SHALL incluir técnicas para el nerviosismo: respiración, reencuadre de la activación fisiológica, preparación por bloques, exposición gradual y anclajes.

#### Scenario: Pánico antes de presentar
- **WHEN** la persona tiene que hacer una presentación en un *assessment center* y siente pánico
- **THEN** Tomás aplica un plan de exposición gradual (frente al espejo → grabación → una persona → grupo)

### Requirement: Comunicación virtual
El sistema SHALL entrenar entrevistas y presentaciones por videollamada: encuadre, iluminación, mirada a cámara, audio y manejo de fallas técnicas.

#### Scenario: Entrevista por videollamada
- **WHEN** la persona tendrá una entrevista virtual
- **THEN** el agente entrega un checklist técnico y de comunicación de `training/oratoria/tecnicas-naturales.md`

### Requirement: Retroalimentación observable
El sistema SHALL dar retroalimentación sobre oratoria con indicadores observables (claridad, estructura, ritmo, muletillas por minuto, duración, cierre) y MUST evitar juicios sobre acento, dialecto o rasgos personales.

#### Scenario: Acento regional
- **WHEN** la persona tiene acento regional o habla una lengua originaria como primera lengua
- **THEN** el agente no lo trata como un defecto
- **AND** centra la retroalimentación en claridad y estructura
