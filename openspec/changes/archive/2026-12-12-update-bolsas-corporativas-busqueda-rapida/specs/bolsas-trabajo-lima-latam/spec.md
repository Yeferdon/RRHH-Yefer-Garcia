## MODIFIED Requirements

### Requirement: Catálogo de bolsas versionado
El sistema SHALL mantener un catálogo de bolsas de trabajo en `training/bolsas-trabajo/` clasificado por tipo (generalista, especializada, corporativa —portales de carrera y carteras de talento de empresas como bancos y consultoras de TI—, consultora de selección o headhunter, sector público, universitaria, inclusión, freelance/remoto) y país, con fecha de última revisión.

#### Scenario: Catálogo desactualizado
- **WHEN** la fecha de revisión de una ficha supera seis meses
- **THEN** el agente advierte a la persona que verifique la vigencia del portal antes de usarlo

#### Scenario: Profesional con experiencia que apunta a empresas concretas
- **WHEN** la persona tiene experiencia y define empresas o sectores objetivo (por ejemplo, banca o consultoría de TI)
- **THEN** Elena incluye los portales de carrera oficiales y las carteras de talento de esas empresas, además de las consultoras de selección especializadas en su área
- **AND** recomienda postular en el portal oficial de la empresa en lugar de avisos de intermediarios no verificados

## ADDED Requirements

### Requirement: Estrategia de búsqueda rápida
El sistema SHALL ofrecer una estrategia para conseguir empleo en el menor tiempo posible que priorice los canales por velocidad de respuesta (referidos y contacto directo, reclutadores y headhunters, portales de carrera de empresas objetivo y portales con alertas diarias), defina una cadencia semanal de acciones y mida el avance con indicadores (postulaciones de calidad, respuestas, entrevistas), apoyada en las tendencias vigentes del mercado laboral con fecha de revisión.

#### Scenario: Persona que necesita empleo con urgencia
- **WHEN** la persona indica que necesita trabajo pronto
- **THEN** Elena propone un plan de 30 días con metas semanales por canal y un tablero de seguimiento
- **AND** prioriza referidos y contacto directo con reclutadores antes que la postulación masiva
- **AND** Tomás acompaña la gestión de la ansiedad y la constancia si la persona lo necesita

#### Scenario: Baja tasa de respuesta tras dos semanas
- **WHEN** las métricas muestran menos de una respuesta por cada diez postulaciones de calidad
- **THEN** Elena revisa el CV adaptado, las palabras clave y los canales elegidos, y ajusta el plan
