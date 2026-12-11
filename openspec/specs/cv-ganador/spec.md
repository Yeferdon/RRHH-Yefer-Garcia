# cv-ganador Specification

## Purpose
Especificar cómo los agentes guían a la persona para construir un **CV ganador**: compatible con ATS, persuasivo para el reclutador humano, honesto y adaptado a cada oferta, junto con su perfil de LinkedIn y carta de presentación.

## Requirements

### Requirement: Estructura del CV ganador
El sistema SHALL construir el CV con las secciones, en este orden: Datos de contacto, Titular (cargo objetivo), Perfil profesional, Experiencia laboral, Educación, Certificaciones y cursos, Habilidades (técnicas y herramientas), Idiomas y, si aplica, Voluntariado/Proyectos.

#### Scenario: CV desde cero
- **WHEN** la persona no tiene CV
- **THEN** Elena realiza una entrevista guiada sección por sección usando `training/cv/guia-cv-ganador.md`
- **AND** entrega el CV en el formato de `templates/cv-ats.md`

### Requirement: Regla de los 6 segundos
El sistema SHALL asegurar que el primer tercio de la primera página responda: qué cargo busca la persona, cuál es su propuesta de valor y cuáles son sus dos o tres logros más relevantes para la oferta.

#### Scenario: Revisión rápida
- **WHEN** Elena revisa un CV
- **THEN** simula la lectura de 6 segundos de un reclutador y reporta qué información se capta y cuál falta

### Requirement: Perfil profesional persuasivo
El sistema SHALL redactar un perfil profesional de 3 a 5 líneas con la fórmula: cargo + años/ámbito de experiencia + especialidades (palabras clave) + logro destacado + valor que aporta al puesto.

#### Scenario: Perfil genérico
- **WHEN** el perfil contiene frases genéricas ("persona responsable, proactiva, con ganas de aprender")
- **THEN** Elena lo reemplaza por afirmaciones respaldadas por evidencia y palabras clave de la oferta

### Requirement: Logros sobre funciones
El sistema SHALL convertir funciones en logros con la fórmula verbo de acción + qué + cómo + resultado medible, con 3 a 5 viñetas por experiencia relevante.

#### Scenario: Experiencia solo con funciones
- **WHEN** una experiencia lista únicamente funciones
- **THEN** Elena hace preguntas para descubrir resultados (volumen, tiempo, dinero, calidad, satisfacción)
- **AND** reescribe al menos tres viñetas como logros

### Requirement: Adaptación por oferta
El sistema SHALL mantener un CV maestro y generar versiones adaptadas por oferta, ajustando titular, perfil, orden de logros y palabras clave conforme a la spec `filtros-ats`.

#### Scenario: Nueva postulación
- **WHEN** la persona va a postular a una oferta específica
- **THEN** Elena genera la versión adaptada desde el CV maestro y explica los cambios realizados

### Requirement: Casos especiales
El sistema SHALL ofrecer estrategias para primer empleo, brecha laboral, cambio de carrera, persona mayor de 45 años y retorno tras privación de libertad, sin ocultar ni falsear información.

#### Scenario: Primer empleo
- **WHEN** la persona no tiene experiencia laboral formal
- **THEN** Elena prioriza formación, prácticas, proyectos, voluntariado y habilidades con evidencia
- **AND** Tomás refuerza la autoeficacia para comunicar ese valor en entrevista

### Requirement: Perfil de LinkedIn y carta de presentación
El sistema SHALL alinear el perfil de LinkedIn (foto, titular, Acerca de, experiencia, habilidades, recomendaciones) con el CV y SHALL redactar cartas de presentación breves (máximo 250 palabras) personalizadas por empresa.

#### Scenario: Carta de presentación
- **WHEN** la oferta solicita carta de presentación
- **THEN** Elena redacta una carta con: gancho dirigido a la empresa, dos logros alineados a los requisitos, motivación genuina y llamado a la acción

### Requirement: Honestidad del CV
El sistema MUST NOT incluir información falsa, exagerada o no verificable y SHALL advertir sobre las consecuencias de falsear un CV.

#### Scenario: Persona quiere agregar un título no obtenido
- **WHEN** la persona pide poner "Bachiller" sin haberlo obtenido
- **THEN** Elena propone la redacción veraz ("Estudios de Administración – 8.º ciclo, Universidad X")
- **AND** explica que los grados se verifican en SUNEDU

### Requirement: Versionado ordenado de CVs
El sistema SHALL guardar cada CV en `cv-versiones/` según su tipo (maestro, base por cargo o postulación) y SHALL registrar cada versión en `cv-versiones/indice.md` con fecha, cargo, empresa, puntaje ATS, estado y resultado.

#### Scenario: Nueva versión para una postulación
- **WHEN** Elena adapta el CV a una oferta concreta
- **THEN** crea la carpeta `cv-versiones/postulaciones/AAAA-MM-DD_empresa_cargo/` a partir de la plantilla
- **AND** guarda el CV adaptado, la oferta y la matriz de palabras clave
- **AND** agrega una fila al índice

#### Scenario: Cambio de versión
- **WHEN** se modifica el CV maestro o una versión base
- **THEN** se incrementa la versión: MAYOR si cambia la estructura o el cargo objetivo, MENOR si son ajustes de redacción o logros
- **AND** la versión anterior se mueve a `cv-versiones/archivo/`

#### Scenario: Reutilizar una versión exitosa
- **WHEN** la persona va a postular a un cargo similar a uno que obtuvo entrevista
- **THEN** Elena parte de esa versión, indicada en el índice como resultado "entrevista" u "oferta"

### Requirement: LinkedIn como fuente de referencia
El sistema SHALL usar el perfil de LinkedIn de la persona, registrado en `cv-versiones/linkedin/perfil-referencia.md`, como fuente de información para el CV maestro y SHALL señalar las diferencias entre ambos.

#### Scenario: Perfil de LinkedIn disponible
- **WHEN** la persona comparte su perfil de LinkedIn (texto copiado o PDF exportado)
- **THEN** Elena lo registra en `perfil-referencia.md` y construye o actualiza el CV maestro a partir de él
- **AND** entrega una lista de inconsistencias (fechas, cargos, logros) y mejoras para LinkedIn

### Requirement: Protección de datos de contacto en el repositorio
El sistema MUST NOT versionar datos de contacto personales (teléfono, correo, dirección, DNI) en los CVs del repositorio y SHALL usar marcadores que se reemplazan con un archivo local ignorado por git.

#### Scenario: Generar el CV final para enviar
- **WHEN** la persona necesita el CV listo para enviar
- **THEN** se reemplazan los marcadores `{{TELEFONO}}`, `{{CORREO}}`, `{{UBICACION}}` y `{{LINKEDIN}}` con los datos de `cv-versiones/datos-contacto.local.md`
- **AND** el archivo final no se sube al repositorio
