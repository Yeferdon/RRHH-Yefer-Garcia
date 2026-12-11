## ADDED Requirements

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
