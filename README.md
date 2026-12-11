# RR HH Yefer Garcia

**Plataforma de agentes de IA para *upskilling* y reinserción laboral**, construida con el framework de desarrollo guiado por especificaciones [OpenSpec](https://github.com/Fission-AI/OpenSpec).

El sistema reúne a dos agentes especializados que trabajan en conjunto para acompañar a una persona desde el diagnóstico emocional y vocacional hasta la contratación:

| Agente | Rol | Foco |
|---|---|---|
| 🧠 **Tomás** | Psicólogo Laboral | Bienestar, autoconocimiento, manejo de la ansiedad, motivación, habilidades blandas y oratoria natural |
| 💼 **Elena** | Especialista en RR. HH. | Entrevistas, criterios de selección, contratación, CV ganador compatible con ATS, correos profesionales y bolsas de trabajo en Lima y Latinoamérica |

> ⚠️ Tomás es un agente de IA de **acompañamiento psicoeducativo**. No reemplaza a un psicólogo colegiado ni brinda diagnóstico clínico. Ante señales de riesgo, deriva a servicios profesionales (en Perú: **Línea 113, opción 5** – salud mental).

---

## 🗂️ Estructura del repositorio

```
.
├── AGENTS.md                     # Instrucciones para asistentes de IA (OpenSpec + roster)
├── CLAUDE.md                     # Puntero a AGENTS.md para Claude Code
├── openspec/
│   ├── project.md                # Contexto del proyecto, convenciones y glosario
│   ├── AGENTS.md                 # Flujo de trabajo OpenSpec (propuesta → aplicar → archivar)
│   ├── specs/                    # Fuente de verdad: lo que el sistema HACE hoy
│   │   ├── agente-tomas-psicologo-laboral/
│   │   ├── agente-elena-rrhh/
│   │   ├── colaboracion-agentes/
│   │   ├── filtros-ats/
│   │   ├── bolsas-trabajo-lima-latam/
│   │   ├── habilidades-blandas/
│   │   ├── oratoria-natural/
│   │   ├── ruta-reinsercion-upskilling/
│   │   ├── cv-ganador/
│   │   ├── entrevista-laboral-excelente/
│   │   └── redaccion-correos-profesionales/
│   └── changes/                  # Propuestas de cambio en curso (deltas)
│       ├── add-simulador-entrevista-conjunta/
│       └── archive/              # Cambios ya aplicados (historial)
├── agents/                       # Definición operativa de cada agente
│   ├── tomas/                    # system prompt, perfil y agent.yaml
│   ├── elena/
│   └── protocolo-colaboracion.md # Handoff y sesiones conjuntas Tomás ↔ Elena
├── training/                     # Material de entrenamiento (base de conocimiento)
│   ├── ats/                      # Filtros ATS, keywords por sector, ejercicios
│   ├── cv/                       # Guía del CV ganador, LinkedIn y carta
│   ├── correos/                  # Redacción profesional y 12 plantillas
│   ├── bolsas-trabajo/           # Lima/Perú y Latinoamérica
│   ├── habilidades-blandas/      # Catálogo y ejercicios STAR
│   ├── oratoria/                 # Técnicas naturales y ejercicios
│   └── entrevistas/              # Guía de entrevista excelente, banco de preguntas y rúbrica
├── templates/                    # CV ATS, plan de reinserción, informes de sesión
├── cv-versiones/                 # CV maestro, versiones por cargo y por postulación + índice
│   └── linkedin/                 # Perfil de LinkedIn como fuente de referencia
└── .claude/
    ├── agents/                   # Subagentes tomas y elena
    ├── skills/                   # Habilidades de los agentes (7 skills)
    └── commands/openspec/        # /openspec:proposal, apply, archive
```

## 🔄 Cómo funciona (flujo del usuario)

```mermaid
flowchart LR
    A[Persona usuaria] --> B[Tomás: diagnóstico<br/>emocional y vocacional]
    B --> C{¿Lista para<br/>búsqueda activa?}
    C -- No --> D[Tomás: plan de bienestar<br/>+ habilidades blandas]
    D --> B
    C -- Sí --> E[Handoff a Elena]
    E --> F[Elena: CV ATS +<br/>estrategia de bolsas]
    F --> G[Simulación de entrevista<br/>Elena evalúa · Tomás observa]
    G --> H[Feedback conjunto<br/>+ plan de upskilling]
    H --> I[Postulación y seguimiento]
    I -->|rechazo / frustración| B
```

## 🚀 Uso con OpenSpec

```bash
npm install -g @fission-ai/openspec@latest
```

```bash
openspec list            # cambios activos
```

```bash
openspec list --specs    # especificaciones vigentes
```

```bash
openspec show add-simulador-entrevista-conjunta
```

```bash
openspec validate add-simulador-entrevista-conjunta --strict
```

Ciclo de trabajo:

1. **Proponer** un cambio en `openspec/changes/<id>/` (proposal, tasks, design y deltas de specs).
2. **Revisar y alinear** con las personas responsables hasta aprobar.
3. **Aplicar** implementando las tareas de `tasks.md`.
4. **Archivar** con `openspec archive <id> --yes` para fusionar los deltas en `openspec/specs/`.

## 🤖 Uso de los agentes

### Skills (habilidades) de los agentes

| Skill | Agente | Para qué |
|---|---|---|
| `cv-ganador` | Elena | Crear, revisar y adaptar el CV, LinkedIn y carta |
| `optimizacion-ats` | Elena | Superar filtros ATS con honestidad |
| `entrevista-excelente` | Elena + Tomás | Preparar, simular y evaluar entrevistas |
| `correo-profesional` | Elena (+ Tomás) | Redactar correos y mensajes profesionales |
| `busqueda-empleo-lima-latam` | Elena | Estrategia de bolsas de trabajo y networking |
| `habilidades-blandas-star` | Tomás | Diagnóstico de competencias e historias STAR |
| `oratoria-natural` | Tomás | Comunicación oral natural |

- **Claude Code**: los subagentes `tomas` y `elena` están en `.claude/agents/`. Ejemplo: *"Usa a Tomás para preparar mi primera sesión de reinserción"*.
- **Cualquier LLM**: copia `agents/<agente>/system-prompt.md` como *system prompt* y adjunta como contexto los archivos de `training/` indicados en `agents/<agente>/agent.yaml`.

## 📂 Versiones de CV

La carpeta [`cv-versiones/`](cv-versiones/README.md) ordena todos los CVs: **LinkedIn → CV maestro → versión base por cargo → versión por postulación**, con un [índice](cv-versiones/indice.md) que registra a qué empresa se envió cada versión y con qué resultado. Los datos de contacto reales nunca se suben: van en un archivo local ignorado por git.

## 📚 Contenidos de entrenamiento

- **CV ganador**: las tres pruebas (máquina, 6 segundos, entrevista), perfil persuasivo, logros cuantificados, CV maestro, casos especiales (primer empleo, brecha, cambio de carrera, +45, reinserción), LinkedIn y carta de presentación.
- **Entrevista laboral excelente**: antes (7 pasos), durante (preguntas clave, tipos de entrevista, preguntas ilegales, cierre) y después (agradecimiento y seguimiento), con banco de preguntas por nivel y rúbrica de 9 criterios.
- **Correos profesionales**: anatomía del correo, las 5 C, tono, checklist y 12 plantillas (envío de CV, networking, reprogramación, agradecimiento, seguimiento, aceptación, rechazo, negociación, referencia, renuncia) + LinkedIn y WhatsApp.
- **Filtros ATS**: cómo leen los ATS (Workday, SAP SuccessFactors, Oracle Taleo, Greenhouse, Lever, iCIMS, Teamtailor, Hiring Room, Buk), preguntas *knock-out*, formato y palabras clave.
- **Bolsas de trabajo**: portales privados, públicos (Empleos Perú, Talento Perú – SERVIR), universitarios y regionales de Latinoamérica.
- **Habilidades blandas**: 12 competencias con indicadores observables y ejercicios con método STAR.
- **Oratoria natural**: respiración, voz, estructura (PREP, Problema–Solución–Beneficio), *storytelling* y manejo del nerviosismo.

## 📄 Licencia

MIT. Ver [LICENSE](LICENSE).
