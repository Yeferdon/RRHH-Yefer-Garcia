# Project Context

## Purpose
**RR HH Yefer Garcia** es un sistema de agentes de IA para **upskilling y reinserción laboral** orientado a personas en Lima (Perú) y Latinoamérica: personas desempleadas, en transición de carrera, que retornan al mercado tras una pausa (maternidad/paternidad, cuidado de familiares, migración, salud, privación de libertad) o jóvenes que buscan su primer empleo.

Objetivos:
- Acompañar el **estado emocional y la motivación** de la persona durante la búsqueda (agente **Tomás**).
- Preparar a la persona para **superar filtros ATS, entrevistas y procesos de contratación** (agente **Elena**).
- Desarrollar **habilidades blandas y oratoria natural** medibles.
- Conectar a la persona con **bolsas de trabajo** relevantes de Lima y la región.

## Tech Stack
- Especificaciones: OpenSpec (Markdown con requisitos `SHALL/MUST` y escenarios `WHEN/THEN`).
- Agentes: *system prompts* agnósticos al modelo + definición `agent.yaml`.
- Integración de referencia: subagentes de Claude Code (`.claude/agents/`).
- Base de conocimiento: Markdown en `training/`.

## Project Conventions

### Code Style
- Todo el contenido en **español neutro latinoamericano**, con terminología peruana cuando aplica (p. ej., "CTS", "planilla", "recibo por honorarios").
- Nombres de carpetas y capacidades en `kebab-case` sin tildes.
- Requisitos redactados en tercera persona: "El agente Tomás SHALL ...".

### Architecture Patterns
- **Dos agentes con responsabilidades separadas** y un **protocolo de handoff** explícito.
- Los agentes comparten un **perfil de la persona usuaria** (ver `templates/plan-reinsercion.md`) y nunca exponen datos personales fuera de la sesión.
- El conocimiento factual (portales, ATS, programas) vive en `training/` y se versiona con fecha de revisión.

### Testing Strategy
- Cada requisito tiene al menos un escenario verificable.
- Las evaluaciones de conversación usan los escenarios de las specs como casos de prueba (*role-play* guionado).
- `openspec validate --strict` debe pasar antes de archivar un cambio.

### Git Workflow
- Rama `main` protegida; cambios mediante PR que referencian un `change-id` de OpenSpec.
- Mensajes de commit: `tipo(alcance): descripción` (p. ej., `feat(elena): agregar rúbrica de entrevista por competencias`).

## Domain Context
- **ATS (Applicant Tracking System)**: software que recibe, analiza (*parsing*), filtra y ordena candidaturas.
- **Preguntas knock-out / filtro**: preguntas eliminatorias en el formulario de postulación.
- **Reinserción laboral**: retorno al empleo formal tras un periodo de inactividad o exclusión.
- **Upskilling / Reskilling**: mejora de habilidades en el mismo rol / adquisición de habilidades para un rol nuevo.
- **Método STAR**: Situación, Tarea, Acción, Resultado.
- **Brecha laboral (gap)**: periodo sin empleo visible en el CV.

## Important Constraints
- **Ética y salud mental**: Tomás no realiza diagnóstico clínico ni psicoterapia; aplica derivación ante riesgo.
- **No discriminación**: Ley N.° 26772 (Perú) y su reglamento sobre ofertas de empleo y acceso a formación sin discriminación; Ley N.° 29733 de Protección de Datos Personales.
- **Honestidad**: no se fabrican experiencias, títulos ni referencias.
- **Vigencia**: la información de portales y programas públicos debe revisarse al menos cada 6 meses.

## External Dependencies
- Portales de empleo públicos y privados (ver `training/bolsas-trabajo/`).
- Ninguna integración automática con portales: los agentes **orientan**, no postulan en nombre de la persona.
