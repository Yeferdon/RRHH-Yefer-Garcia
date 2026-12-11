## Why
Al adaptar el CV a cada oferta se generan muchas versiones. Sin un orden claro se pierde cuál se envió a qué empresa, con qué resultado y cuál conviene reutilizar. Además, el perfil de LinkedIn debe servir como fuente de referencia y mantenerse alineado con el CV.

## What Changes
- Nueva carpeta `cv-versiones/` con CV maestro, versiones base por cargo, versiones por postulación, archivo histórico e índice.
- Convención de nombres y numeración de versiones (`vMAYOR.MENOR`).
- Perfil de LinkedIn como fuente de referencia (`cv-versiones/linkedin/`).
- Protección de datos personales: los datos de contacto viven en un archivo local ignorado por git.

## Impact
- Spec modificada: `cv-ganador` (requisitos nuevos de versionado y referencia de LinkedIn)
- Archivos: `cv-versiones/`, `.gitignore`, `.claude/skills/cv-ganador/SKILL.md`, `agents/elena/system-prompt.md`
