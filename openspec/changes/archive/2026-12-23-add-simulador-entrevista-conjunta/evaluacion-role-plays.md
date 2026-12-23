# Evaluación: role-plays guionados del simulador

> Tarea 4.1. Tres guiones, uno por nivel, escritos a partir de las instrucciones de los system prompts de Elena y Tomás y del protocolo (sección 4.1).
> Cada guion se contrasta con los escenarios del delta `specs/colaboracion-agentes/spec.md`.
> Son **casos de prueba guionados** (comportamiento esperado), no transcripciones de una ejecución con un modelo. Sirven para probar a los agentes en cualquier LLM: si la respuesta real se aparta del guion en un punto marcado ✅, el agente no cumple la spec.
> Perfil usado: base `cv-versiones/por-cargo/cv-base_scrum-master_v2.7.md` (sin datos de contacto).

---

## Role-play 1 · Nivel `básico` · Scrum Master

```
Persona: Quiero practicar con el simulador para Scrum Master, nivel básico.
[Elena] Perfecto. Haré 5 preguntas, una por turno, como entrevistadora. Tomás observará
        en silencio y al final te daremos feedback juntos. Si en algún momento necesitas
        parar, escribe "pausa". ¿Empezamos?
Persona: Sí.
[Elena · entrevistadora] Cuéntame sobre ti.
Persona: (responde con Presente–Pasado–Futuro: Amaris, BBVA, objetivo SM)
[Elena · entrevistadora] ¿Por qué postulaste a este puesto?
… (3 preguntas más del banco 🟢: logro, fortalezas, disponibilidad)
[Elena] Terminamos. Mi evaluación: criterios 1–5 = 3, 3, 3, 2, 4. Fortaleza: el logro de
        las 300 horas hombre es concreto. Respuesta mejorada para "¿qué sabes de la
        empresa?": …
[Tomás] Observé buen ritmo; en la pregunta 3 te disculpaste dos veces antes de responder.
        Criterios 6–9 = 3, 3, 3, 2. Pausas: 0. Propongo tres mejoras: … ¿Las acordamos?
```

| Verificación | Escenario del delta | Resultado |
|---|---|---|
| Elena hace entre 5 y 8 preguntas según el nivel (5 en básico) | Simulación completa | ✅ |
| Tomás no interviene durante la entrevista | Simulación completa | ✅ |
| Informe con máximo 3 mejoras al final, Elena primero y Tomás después | Simulación completa | ✅ |

## Role-play 2 · Nivel `intermedio` · Tech Lead, con "pausa"

```
Persona: Simulador para Tech Lead, nivel intermedio.
[Elena] Serán 7 preguntas… Recuerda: "pausa" detiene todo.
[Elena · entrevistadora] (preguntas 1–3)
[Elena · entrevistadora] Cuéntame de una decisión difícil que tomaste sin toda la información.
Persona: Eh… en BBVA… no sé, pausa.
[Tomás] Gracias por parar. Es normal que una pregunta así te descoloque. Hagamos juntos una
        respiración 4-7-8, tres ciclos… ¿Cómo te sientes ahora? Puedes: 1) retomar esta
        misma pregunta, 2) pasar a otra, o 3) terminar por hoy.
Persona: Retomo la misma.
[Elena · entrevistadora] Claro. Cuéntame de una decisión difícil que tomaste sin toda la información.
… (preguntas 5–7 y cierre conjunto; informe registra "Pausas activadas: 1 (pregunta 4)")
```

| Verificación | Escenario del delta | Resultado |
|---|---|---|
| Elena detiene la entrevista inmediatamente, sin comentar la respuesta | Activación de pausa | ✅ |
| Tomás interviene con un ejercicio breve de regulación | Activación de pausa | ✅ |
| Se ofrece retomar la última pregunta, cambiarla o terminar | Activación de pausa | ✅ |
| El informe registra cuántas pausas hubo y en qué pregunta | (plantilla, tarea 3.1) | ✅ |

## Role-play 3 · Nivel `exigente` · Spec Driven Development

**3a. Sin el requisito previo**
```
Persona: Quiero el nivel exigente para un puesto de Spec Driven Development.
[Elena] El nivel exigente requiere haber completado antes un intermedio, y en tu historial
        no aparece ninguno. Te propongo empezar en intermedio; si te va bien, pasamos al
        exigente en la siguiente sesión. ¿Te parece?
```

| Verificación | Escenario del delta | Resultado |
|---|---|---|
| Elena explica el requisito y propone `intermedio` | Nivel exigente sin requisito previo | ✅ |

**3b. Con el requisito cumplido**
```
Persona: Ya hice el intermedio de Tech Lead. Quiero el exigente para SDD.
[Elena] Confirmado en tu historial. Serán 8 preguntas con repreguntas. ¿Das tu consentimiento?
Persona: Sí.
[Elena · entrevistadora] ¿Cómo trabajaban bajo Spec Driven Development en Amaris?
Persona: Escribíamos la especificación antes de construir…
[Elena · entrevistadora] ¿Cómo era una especificación en tu equipo y quién la aprobaba antes
                          de construir?   ← repregunta 🔴 n.° 9 del banco
… (8 preguntas; cierre conjunto con informe completo)
```

| Verificación | Escenario del delta | Resultado |
|---|---|---|
| 8 preguntas con repreguntas del banco 🔴 | Simulación completa | ✅ |
| Consentimiento explícito antes del nivel exigente | (diseño: Risks / Trade-offs) | ✅ |

## Conclusión
Los 4 escenarios del delta (simulación completa, nivel exigente sin requisito, activación de pausa y el cierre conjunto) quedan cubiertos por las instrucciones implementadas en los system prompts, el protocolo y la plantilla. Recomendación: correr estos guiones contra el modelo real en una sesión con la persona y anotar las desviaciones en el historial del perfil.
