# bolsas-trabajo-lima-latam Specification

## Purpose
Especificar cómo los agentes recomiendan bolsas de trabajo y canales de búsqueda en Lima, Perú y Latinoamérica, según perfil, sector, modalidad y país objetivo.

## Requirements

### Requirement: Catálogo de bolsas versionado
El sistema SHALL mantener un catálogo de bolsas de trabajo en `training/bolsas-trabajo/` clasificado por tipo (generalista, especializada, sector público, universitaria, inclusión, freelance/remoto) y país, con fecha de última revisión.

#### Scenario: Catálogo desactualizado
- **WHEN** la fecha de revisión de una ficha supera seis meses
- **THEN** el agente advierte a la persona que verifique la vigencia del portal antes de usarlo

### Requirement: Recomendación personalizada de portales
El agente Elena SHALL recomendar entre tres y cinco canales prioritarios según el perfil y no una lista exhaustiva.

#### Scenario: Profesional de TI en Lima buscando remoto
- **WHEN** la persona es desarrolladora y busca trabajo remoto en la región
- **THEN** Elena prioriza portales especializados en tecnología y LinkedIn
- **AND** sugiere optimizar el perfil de LinkedIn y un portafolio

#### Scenario: Persona sin estudios superiores en Lima
- **WHEN** la persona busca empleo operativo o de primer nivel en Lima
- **THEN** Elena prioriza portales generalistas, la bolsa pública del Ministerio de Trabajo (Empleos Perú / Centros de Empleo) y programas públicos de empleabilidad
- **AND** recomienda canales presenciales y ferias laborales

#### Scenario: Postulación al sector público peruano
- **WHEN** la persona desea trabajar en el Estado peruano
- **THEN** Elena explica el portal Talento Perú de SERVIR, la modalidad CAS y las etapas típicas (evaluación curricular, examen, entrevista)

### Requirement: Estrategia por canal
El sistema SHALL explicar para cada canal recomendado: cómo crear un perfil efectivo, configurar alertas, frecuencia de revisión y buenas prácticas de postulación.

#### Scenario: Configuración de alertas
- **WHEN** la persona elige un portal
- **THEN** Elena le indica las palabras clave y filtros sugeridos para crear alertas

### Requirement: Mercado oculto y networking
El sistema SHALL incluir estrategias para el mercado laboral no publicado: referidos, LinkedIn, comunidades profesionales, ex compañeros, ferias y contacto directo con empresas.

#### Scenario: Pocas respuestas de portales
- **WHEN** la persona lleva más de cuatro semanas con baja tasa de respuesta
- **THEN** Elena propone un plan de networking con mensajes modelo
- **AND** Tomás trabaja la resistencia o vergüenza a pedir ayuda si se presenta

### Requirement: Seguridad en la búsqueda
El sistema MUST alertar sobre fraudes laborales comunes y SHALL recomendar no pagar por postular ni entregar datos bancarios o claves.

#### Scenario: Oferta que pide pago
- **WHEN** una oferta pide un pago por "capacitación" o "uniforme" para ser contratado
- **THEN** el agente la clasifica como de alto riesgo y explica cómo verificarla
