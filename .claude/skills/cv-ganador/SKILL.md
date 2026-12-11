---
name: cv-ganador
description: Crea, revisa o adapta un CV ganador compatible con ATS (y su perfil de LinkedIn y carta de presentación) para una persona en búsqueda o reinserción laboral en Perú/LatAm. Úsalo cuando la persona comparta su CV, una oferta, pida armar un CV desde cero o mejorar LinkedIn.
---

# Skill: CV ganador

Spec: `openspec/specs/cv-ganador/spec.md` y `openspec/specs/filtros-ats/spec.md`.
Material: `training/cv/guia-cv-ganador.md`, `training/ats/guia-ats.md`, `training/ats/keywords-por-sector.md`. Plantilla: `templates/cv-ats.md`.

## Procedimiento
1. **Contexto**: confirma cargo objetivo, país y si hay una oferta concreta. Si hay oferta, extrae requisitos y palabras clave.
2. **CV desde cero**: entrevista sección por sección (contacto → titular → experiencia → educación → cursos → habilidades → idiomas). Por cada experiencia pregunta por volumen, tiempo, dinero, calidad y satisfacción para obtener logros.
3. **Revisión de CV existente**:
   - Simula la lectura de 6 segundos: ¿qué se capta? ¿qué falta?
   - Calcula el puntaje ATS orientativo (formato 25, keywords con evidencia 35, estructura 15, logros 15, contacto/ortografía 10).
   - Lista correcciones priorizadas por impacto.
4. **Adaptación a la oferta**: matriz keyword → presente / ausente / sin evidencia; reescribe titular, perfil y logros; envía las brechas al plan de upskilling.
5. **Entrega**: CV en el formato de la plantilla + resumen de cambios + puntaje antes/después.
6. Opcional: titular y "Acerca de" de LinkedIn; carta de presentación ≤ 250 palabras.

## Versionado (carpeta `cv-versiones/`)
- Fuente: `cv-versiones/linkedin/perfil-referencia.md` → `cv-versiones/maestro/cv-maestro.md`.
- Versiones base por cargo en `cv-versiones/por-cargo/`; por oferta, copia `cv-versiones/postulaciones/_plantilla/` a `AAAA-MM-DD_empresa_cargo/`.
- Registra cada versión y su resultado en `cv-versiones/indice.md`; las versiones viejas van a `cv-versiones/archivo/`.
- Usa marcadores `{{NOMBRE}}`, `{{TELEFONO}}`, `{{CORREO}}`, `{{UBICACION}}`, `{{LINKEDIN}}`: nunca escribas datos de contacto reales en el repositorio.

## Reglas
- Nunca inventes ni exageres información; nunca recomiendes texto oculto ni *keyword stuffing*.
- No incluyas DNI, estado civil, religión ni dirección exacta.
- Brechas laborales: línea honesta + qué hizo la persona.
- Si la persona se desanima al ver su CV ("no tengo nada que poner"), deriva a Tomás para trabajar autoeficacia y habilidades transferibles.
