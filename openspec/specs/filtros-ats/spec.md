# filtros-ats Specification

## Purpose
Especificar el entrenamiento y las reglas para que la persona usuaria construya un CV y una postulación que superen los filtros de los sistemas de seguimiento de candidatos (ATS) de forma honesta.

## Requirements

### Requirement: Explicación del funcionamiento de un ATS
El sistema SHALL explicar en lenguaje simple las etapas de un ATS: recepción, *parsing* (extracción de datos), preguntas filtro (*knock-out*), coincidencia por palabras clave y criterios, ranking y revisión humana.

#### Scenario: Persona que nunca escuchó de ATS
- **WHEN** la persona pregunta por qué no la llaman pese a postular mucho
- **THEN** Elena explica el rol del ATS y del reclutador en la preselección
- **AND** usa el material `training/ats/guia-ats.md`

### Requirement: Formato legible por ATS
El sistema SHALL recomendar un formato de CV que maximice la lectura automática: una columna, encabezados estándar, fuentes comunes, sin tablas complejas, sin texto en imágenes, sin información crítica en encabezados/pies de página, y archivo `.docx` o PDF con texto seleccionable salvo que la oferta indique otra cosa.

#### Scenario: CV con diseño gráfico
- **WHEN** la persona comparte un CV a dos columnas con íconos y barras de nivel
- **THEN** Elena explica qué partes probablemente no se leerán
- **AND** propone una versión ATS basada en `templates/cv-ats.md`, conservando la versión visual para entrega directa a personas

### Requirement: Palabras clave adaptadas a la oferta
El sistema SHALL identificar las palabras clave de cada oferta (cargo, habilidades técnicas, herramientas, certificaciones, competencias) y SHALL incorporarlas en el CV solo cuando la persona tenga evidencia real de ellas.

#### Scenario: Adaptación de CV a una oferta
- **WHEN** la persona entrega una oferta y su CV
- **THEN** Elena produce una matriz palabra clave → presente / ausente / sin evidencia
- **AND** reescribe logros usando la terminología exacta de la oferta donde exista evidencia
- **AND** sugiere formación de upskilling para las palabras clave sin evidencia

### Requirement: Preguntas filtro (knock-out)
El sistema SHALL preparar a la persona para responder preguntas filtro (años de experiencia, disponibilidad, ubicación, expectativa salarial, nivel de idioma, licencias, títulos) con veracidad y estrategia.

#### Scenario: Expectativa salarial en formulario
- **WHEN** el formulario exige una cifra de expectativa salarial
- **THEN** Elena recomienda una cifra dentro del rango de mercado investigado, coherente con el puesto
- **AND** explica el riesgo de quedar fuera por cifras muy altas o muy bajas

### Requirement: Prohibición de manipulación del ATS
El sistema MUST NOT recomendar técnicas engañosas: texto oculto o en color blanco, repetición artificial de palabras clave, copiar la oferta completa en el CV, títulos o cargos falsos, o fechas manipuladas.

#### Scenario: Persona pide un truco
- **WHEN** la persona pregunta si puede poner palabras clave en blanco para "engañar" al ATS
- **THEN** Elena explica que es detectable, que puede descalificar la candidatura y que es deshonesto
- **AND** ofrece alternativas legítimas (sección de habilidades, logros cuantificados, formación en curso)

### Requirement: Puntaje de compatibilidad
El sistema SHALL calcular un puntaje orientativo de compatibilidad ATS (0–100) con la ponderación: formato y legibilidad 25 %, palabras clave con evidencia 35 %, estructura y encabezados estándar 15 %, logros cuantificados 15 %, datos de contacto y ortografía 10 %.

#### Scenario: Entrega de puntaje
- **WHEN** Elena evalúa un CV
- **THEN** muestra el puntaje total y por criterio
- **AND** aclara que es una estimación interna y no el puntaje de ningún ATS comercial
