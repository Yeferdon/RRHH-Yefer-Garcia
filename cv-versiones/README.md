# 📂 Versiones de CV

Aquí se guardan **todas las versiones del CV en orden**, para saber siempre qué versión se envió a qué empresa, con qué resultado y cuál conviene reutilizar.

Spec: `openspec/specs/cv-ganador/spec.md` (requisitos de versionado) · Responsable: **Elena**

## Estructura

```
cv-versiones/
├── README.md                     # Esta guía
├── indice.md                     # Registro de TODAS las versiones (empezar aquí)
├── datos-contacto.local.md       # Tus datos reales (NO se sube a GitHub)
├── linkedin/
│   └── perfil-referencia.md      # Tu perfil de LinkedIn: fuente de información
├── maestro/
│   └── cv-maestro.md             # CV completo con TODOS tus logros (fuente única)
├── por-cargo/
│   └── cv-base_<cargo>_vX.Y.md   # Versión base por tipo de cargo objetivo
├── postulaciones/
│   ├── _plantilla/               # Copiar para cada nueva postulación
│   └── AAAA-MM-DD_empresa_cargo/ # Una carpeta por oferta
│       ├── cv.md                 # CV adaptado y enviado
│       ├── oferta.md             # Texto de la oferta
│       ├── matriz-keywords.md    # Palabras clave y evidencia
│       └── seguimiento.md        # Correos, entrevistas y resultado
└── archivo/                      # Versiones antiguas (no se borran)
```

## Flujo de trabajo

```mermaid
flowchart LR
    L[LinkedIn] --> M[CV maestro]
    M --> B[CV base por cargo]
    B --> P[CV por postulación]
    P --> I[Índice: estado y resultado]
    I -->|resultado: entrevista u oferta| B
```

1. **LinkedIn → CV maestro**: el maestro reúne toda tu experiencia. Se construye a partir de `linkedin/perfil-referencia.md`.
2. **CV maestro → CV base por cargo**: una versión resumida para cada cargo objetivo (p. ej., "Analista de RR. HH.", "Asistente administrativo").
3. **CV base → CV por postulación**: se copia `_plantilla/`, se adapta a la oferta y se registra en el índice.
4. **Resultado → mejora**: las versiones que consiguen entrevistas se reutilizan; las que no, se analizan.

## Convención de nombres

| Tipo | Formato | Ejemplo |
|---|---|---|
| Maestro | `cv-maestro.md` (versión dentro del archivo) | `cv-maestro.md` – v2.3 |
| Base por cargo | `cv-base_<cargo>_v<MAYOR>.<MENOR>.md` | `cv-base_analista-rrhh_v1.2.md` |
| Postulación | carpeta `AAAA-MM-DD_<empresa>_<cargo>/` | `2026-12-15_alicorp_analista-rrhh/` |
| Archivo | nombre original + fecha de retiro | `cv-base_analista-rrhh_v1.1_retirado-2026-12-20.md` |
| PDF para enviar (local) | `CV_Nombre_Apellido_<Cargo>.pdf` | `CV_Yefer_Garcia_Analista_RRHH.pdf` |

Todo en minúsculas, sin tildes ni espacios, con guiones.

## Numeración de versiones

- **MAYOR** (v1.0 → v2.0): cambia el cargo objetivo, la estructura o se agrega una experiencia nueva.
- **MENOR** (v1.0 → v1.1): ajustes de redacción, logros, palabras clave u orden.
- La versión anterior se mueve a `archivo/`: **nunca se borra**.

## 🔒 Datos personales

Este repositorio puede ser **público**. Por eso:
- Los CV del repositorio usan **marcadores**: `{{NOMBRE}}`, `{{TELEFONO}}`, `{{CORREO}}`, `{{UBICACION}}`, `{{LINKEDIN}}`.
- Tus datos reales van en `datos-contacto.local.md`, que **git ignora** (no se sube).
- Los PDF y DOCX finales tampoco se suben (`*.pdf` y `*.docx` están ignorados en esta carpeta).
- Nunca incluyas DNI, dirección exacta, estado civil ni fecha de nacimiento.

Para crear tu archivo local, copia este contenido en `cv-versiones/datos-contacto.local.md`:

```
NOMBRE: 
TELEFONO: +51 
CORREO: 
UBICACION: Distrito, Lima, Perú
LINKEDIN: linkedin.com/in/
```
