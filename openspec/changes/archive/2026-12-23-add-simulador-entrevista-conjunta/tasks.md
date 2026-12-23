## 1. Especificación
- [x] 1.1 Redactar delta de `colaboracion-agentes` con el modo simulador
- [x] 1.2 Validar con `openspec validate add-simulador-entrevista-conjunta --strict`

## 2. Agentes
- [x] 2.1 Agregar al system prompt de Elena las instrucciones del modo simulador y niveles de dificultad
- [x] 2.2 Agregar al system prompt de Tomás el rol de observador silencioso y la checklist de observación
- [x] 2.3 Actualizar `agents/protocolo-colaboracion.md` con la palabra clave "pausa"

## 3. Plantillas y entrenamiento
- [x] 3.1 Agregar sección "Simulación" a `templates/informe-sesion.md`
- [x] 3.2 Agregar 10 repreguntas de nivel `exigente` al banco de preguntas (por rol: Scrum Master, Tech Lead y SDD)

## 4. Evaluación
- [x] 4.1 Ejecutar 3 role-plays guionados (uno por nivel) y verificar los escenarios del delta (ver `evaluacion-role-plays.md`: guiones de comportamiento esperado, no ejecución con un modelo)
- [x] 4.2 Archivar el cambio con `openspec archive add-simulador-entrevista-conjunta --yes`
