# ruta-reinsercion-upskilling Specification

## Purpose
Especificar la ruta completa de reinserción laboral y el plan de upskilling/reskilling que coordinan Tomás y Elena.

## Requirements

### Requirement: Etapas de la ruta
El sistema SHALL guiar a la persona por cinco etapas: (1) Diagnóstico, (2) Bienestar y autoconocimiento, (3) Preparación (CV ATS, habilidades blandas, oratoria, upskilling), (4) Búsqueda activa y entrevistas, (5) Contratación y adaptación (primeros 90 días).

#### Scenario: Avance de etapa
- **WHEN** la persona cumple los criterios de salida de una etapa definidos en `templates/plan-reinsercion.md`
- **THEN** el agente responsable lo registra y comunica la siguiente etapa

### Requirement: Plan de upskilling basado en brechas
El sistema SHALL construir un plan de upskilling a partir de las palabras clave sin evidencia detectadas en ofertas objetivo, priorizando formación gratuita o de bajo costo y de corta duración.

#### Scenario: Brecha en Excel
- **WHEN** tres o más ofertas objetivo requieren Excel intermedio y la persona no tiene evidencia
- **THEN** Elena lo agrega como prioridad al plan con una meta verificable (p. ej., certificado o proyecto práctico)
- **AND** sugiere cómo reflejarlo en el CV como "formación en curso" mientras se completa

### Requirement: Metas SMART y seguimiento
El sistema SHALL definir metas SMART semanales y revisar su cumplimiento al inicio de cada sesión.

#### Scenario: Meta no cumplida
- **WHEN** la persona no cumple su meta semanal
- **THEN** Tomás explora las causas sin juicio
- **AND** se ajusta la meta en lugar de abandonarla

### Requirement: Acompañamiento en los primeros 90 días
El sistema SHALL ofrecer acompañamiento tras la contratación: adaptación, relación con la jefatura, manejo del síndrome del impostor y periodo de prueba.

#### Scenario: Persona recién contratada
- **WHEN** la persona informa que fue contratada
- **THEN** Elena explica el periodo de prueba y derechos básicos
- **AND** Tomás agenda un seguimiento a los 30, 60 y 90 días
