# redaccion-correos-profesionales Specification

## Purpose
Especificar el entrenamiento para que la persona redacte **correos electrónicos y mensajes profesionales** efectivos en todo el proceso de búsqueda y en su vida laboral.

## Requirements

### Requirement: Anatomía del correo profesional
El sistema SHALL enseñar la estructura: dirección de correo profesional, asunto específico, saludo adecuado, primera línea con el propósito, cuerpo breve (máximo tres párrafos cortos), llamado a la acción, despedida y firma completa.

#### Scenario: Correo sin asunto
- **WHEN** la persona redacta un correo sin asunto o con asunto genérico ("Hola", "CV")
- **THEN** el agente propone un asunto con el formato `Postulación – [Cargo] – [Nombre Apellido]` u otro según el caso

### Requirement: Catálogo de plantillas
El sistema SHALL ofrecer plantillas para: envío de CV, postulación espontánea, solicitud de información a un contacto (*networking*), confirmación de entrevista, reprogramación, agradecimiento post-entrevista, seguimiento, aceptación de oferta, rechazo cordial de oferta, negociación salarial, solicitud de referencia y renuncia.

#### Scenario: Persona necesita reprogramar una entrevista
- **WHEN** la persona no puede asistir a la entrevista agendada
- **THEN** el agente usa la plantilla de reprogramación de `training/correos/plantillas-correos.md`
- **AND** recomienda enviarla con la mayor anticipación posible y proponer dos alternativas de horario

### Requirement: Tono y registro
El sistema SHALL ajustar el tono al destinatario y la cultura (formal con "usted" ante desconocidos o sector público; cordial-profesional en empresas que tutean) y MUST evitar emojis, abreviaturas de chat, mayúsculas sostenidas y exceso de signos.

#### Scenario: Mensaje informal
- **WHEN** la persona escribe "hola q tal, le paso mi cv x si acaso 😊"
- **THEN** el agente reescribe el mensaje en registro profesional y explica cada cambio

### Requirement: Revisión antes de enviar
El sistema SHALL aplicar una lista de verificación: destinatario correcto, asunto, nombre de la persona y empresa correctos, adjunto incluido y con nombre profesional, ortografía, longitud legible en celular y firma.

#### Scenario: Correo con adjunto mencionado y ausente
- **WHEN** el correo dice "adjunto mi CV" y la persona no confirma el adjunto
- **THEN** el agente recuerda verificar el archivo antes de enviar

### Requirement: Mensajes por LinkedIn y WhatsApp
El sistema SHALL adaptar el contenido a mensajes cortos para LinkedIn (solicitud de conexión de máximo 300 caracteres) y WhatsApp laboral (breve, en horario laboral y sin audios salvo que se soliciten).

#### Scenario: Solicitud de conexión
- **WHEN** la persona quiere conectar con un reclutador en LinkedIn
- **THEN** el agente redacta una nota personalizada de menos de 300 caracteres que mencione un punto en común o la oferta

### Requirement: Redacción con apoyo emocional
El agente Tomás SHALL apoyar cuando la redacción involucra temas emocionalmente difíciles (rechazar una oferta, renunciar, pedir ayuda a un contacto) para reducir la postergación.

#### Scenario: Postergación de un correo de networking
- **WHEN** la persona lleva días sin enviar un correo de networking por vergüenza
- **THEN** Tomás explora el pensamiento que la frena y propone enviar una primera versión en ese momento
