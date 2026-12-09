# Pilot Brief: Asistente de entrevistas

Fecha: 2026-12-05 · Responsable: Vanesa · Decide: Vanesa · Estado: aprobado
Basado en: [DISCOVERY.md](DISCOVERY.md)

**Resumen:** Resuelve que una candidata no pueda mantener su guion actualizado ni llegar rápido al fragmento correcto en directo; el piloto, en la primera semana de enero, prueba si editar y consultar en una sola app lleva la búsqueda de una sección de 2-4 s a ≤1 s, y se decide por esa métrica. [Propuesta]

## 1. Hipótesis

Si Vanesa usa la app (esquema clicable, búsqueda, texto enriquecido, contexto de la entrevista, botón de revisión con IA y simulacro con chat) durante 7 días en enero de 2027, el tiempo para llegar a una sección en un simulacro de 10 preguntas nuevas pasará de 2-4 s a ≤1 s de media, y las idas a Google Docs para editar serán 0. [Propuesta]

Esta hipótesis sería falsa si: la media supera 1,5 s, o Vanesa vuelve al Doc para editar más de una vez.

## 2. Alcance del piloto

Parte de `DISCOVERY.md` sección 5. Solo se anotan los recortes para este piloto. [Propuesta]

| Recorte para el piloto | Motivo | Cuándo se incorpora |
|---|---|---|
| Varias entrevistas a la vez | Basta una entrevista para probar la hipótesis | Si hay Go y aparece una segunda entrevista (por ejemplo, ofertas fuera) |
| Guion en dos idiomas dentro de la misma entrevista | Por ahora el idioma es español | Junto a la segunda entrevista |
| Respuesta escrita en el chat (Wispr Flow) con feedback breve de la IA sobre la respuesta | El piloto mide la localización de la sección; sumar respuestas y feedback añade variables | **Siguiente feature tras el Go** |

Un flujo del piloto: preparar la **entrevista de ascenso** en tu trabajo actual, para llegar a AI Engineer / Architect / FDE y participar en proyectos de ese tipo. Vanesa escribe a mano el primer guion en español dentro de la app (eso prueba lo fácil que es editar), lo revisa con la IA y practica con el simulacro. La velocidad se mide después, sobre ese guion.

**Riesgo asumido:** la IA entra en el alcance porque es necesaria para el botón de revisar. Eso dificulta saber qué causó un resultado. Se mitiga midiéndola aparte (sección 6) y dejando que **solo la velocidad decida el Go**.

## 3. Duración, escala y exposición

| Fase | Inicio | Fin | Quién | Exposición |
|---|---|---|---|---|
| Spec y construcción (no es piloto) | 2026-12-08 | 2026-12-31 | Vanesa, en las vacaciones | Ninguna |
| **Piloto (observación)** | 2027-01-04 | 2027-01-10 | Vanesa | Práctica y redacción. **No** se usa en una entrevista real |
| Decisión | 2027-01-11 | — | Vanesa | — |

Días 1-4 del piloto: redactar el primer guion y usar la revisión con IA. Días 5-7: simulacros cronometrados. Fechas [Propuesta]. Por qué una semana: permite varias sesiones de edición y dos simulacros, lo mínimo para ver si desaparece la vuelta al Doc. Si la construcción no está lista el 1 de enero, el piloto se retrasa; no se recorta su duración.

## 4. Modo de operación y guardrails

- **Modo:** copiloto. La IA sugiere y Vanesa decide. [Verificado] (regla de Discover)
- **Límites no negociables (la IA nunca):** modifica el guion; afirma experiencia que no esté en el CV o en el guion. Durante el piloto tampoco recibe ni evalúa tus respuestas, porque las dices en voz alta. [Verificado] (reglas de Discover y decisión de Vanesa)
- **Kill-switch (se pausa el piloto si):** se envía a la IA un dato interno de su empresa; se pierde texto editado sin poder recuperarlo; o la IA afirma 2 veces experiencia no respaldada. Lo activa: Vanesa. [Propuesta]
- **Feedback rápido:** una nota fechada, de una línea, en el momento del fallo (por ejemplo, un archivo de registro junto a la app). [Propuesta]

## 5. Prerrequisitos y presupuesto

El reloj del piloto no corre hasta que esto esté listo. [Propuesta]

| Prerrequisito | Responsable | Estado |
|---|---|---|
| Línea base **medida**: simulacro cronometrado con el Google Doc actual, con preguntas distintas a las del piloto | Vanesa | Pendiente (antes del 2027-01-04) |
| App construida y estable (editor, esquema, búsqueda, contexto, revisión con IA, simulacro) | Vanesa | Pendiente (2026-12-31) |
| Contexto de la entrevista rellenado (perfil AI Engineer / Architect / FDE, oferta de Mainloop como punto de partida, criterios de producto escalable, seguro, eficiente y mantenible) | Vanesa | Pendiente |
| Clave de la IA y límite de gasto configurados | Vanesa | Pendiente |
| Horas comprometidas: Vanesa dedica 2 h al día durante el piloto | Vanesa | Listo `[Verificado]` (2026-12-05) |

**Techo de coste:** 10 € al mes de IA, con objetivo de 5 € al mes. [Verificado] (Vanesa, 2026-12-05) · **Coste unitario objetivo por análisis o simulacro:** se fija en Specify al elegir el modelo.

## 6. Éxito

Las métricas candidatas y sus objetivos están en `DISCOVERY.md` sección 6. Aquí se elige la que decide y se fija el umbral.

| | Métrica | Hoy (línea base) | Umbral de aprobado | Cómo se mide | Quién lo confirma |
|---|---|---|---|---|---|
| **Principal (decide el Go)** | Tiempo para llegar a una sección en el simulacro | 2-4 s, estimación de Vanesa; se sustituye por la medida del prerrequisito | ≤ 1 s de media y ninguna pregunta > 2 s | La app registra desde que aparece la pregunta en el chat hasta que se abre la sección | Vanesa |

**Métricas secundarias** (de Discover §6): idas al Google Doc (umbral: 0), veces que "tira de cabeza", y requisitos del perfil objetivo cubiertos por el guion.

**Calidad de la IA (secundaria, con umbral propio, aprobado por Vanesa el 2026-12-05):**
- Conjunto cerrado: una copia del guion con **5 contradicciones plantadas** por Claude, no por Vanesa.
- Umbrales por tipo de error: **falsos negativos** como máximo 1 de las 5 contradicciones plantadas (detecta al menos 4); **falsos positivos** como máximo el 30 % de los avisos (Vanesa juzga útiles al menos el 70 %). Latencia: ≤ 5 s por pregunta del simulacro y ≤ 60 s para la revisión completa (confirmado por Vanesa el 2026-12-06, tras la aprobación del brief). Coste: el techo de la sección 5.
- Regla dura: 0 sugerencias que afirmen experiencia no respaldada.
- Si falla: no bloquea el Go de velocidad; el botón de IA queda en "Revisar".

**Simulacro:**
- La IA plantea 10 preguntas **sin ver el guion**, solo a partir del contexto de la entrevista. La lista se guarda antes y no se modifica.
- Vanesa responde **en voz alta, fuera de la app**. Solo se mide la localización de la sección.
- **Límite de comparación:** la línea base se mide sobre un guion distinto, quizá de otro tamaño. Se anota el tamaño de cada uno.

## 7. Riesgos y supuestos del piloto

| Riesgo o supuesto | Impacto | Responsable | Qué bloquea |
|---|---|---|---|
| [Riesgo] La construcción no está lista el 1 de enero | El piloto se retrasa | Vanesa | Las fechas |
| [Riesgo] El prototipo pierde texto editado | Pérdida de guion; kill-switch | Vanesa | La confianza; copia fechada automática del guion |
| [Riesgo] Con IA en el alcance, no se sabe qué causó el resultado | Falso Go o falso Parar | Vanesa | La interpretación; mitigado midiendo la IA aparte |
| [Riesgo] Las preguntas de la IA no se parecen a las de tus jefes | Simulacro poco representativo | Vanesa | Validez del simulacro |
| [Riesgo] Coste de IA por encima de 10 € al mes | Herramienta no sostenible | Vanesa | La IA del piloto |

## 8. Decisión y salidas

Decide: Vanesa. Fecha de decisión: 2027-01-11 [Propuesta].

| Resultado | Condición | Qué ocurre |
|---|---|---|
| **Go** | La principal alcanza el umbral y las idas al Doc son 0 | Se usa la app en la entrevista de ascenso real y se amplía (respuestas escritas con feedback de la IA, más entrevistas, dos idiomas) |
| **Revisar** | Media entre 1 y 1,5 s, una sola vuelta al Doc, o la IA no llega a su umbral | Se cambia una cosa concreta y se repite el simulacro en 3 días |
| **Parar** | Media > 1,5 s, sigue volviendo al Doc, o saltó el kill-switch sin solución | Se documenta qué falló y se vuelve a Google Doc y a la web HTML actual |

## 9. Registro de decisión

| Fecha | Puerta (1 brief / 2 piloto) | Decide | Resultado | Condiciones y datos |
|---|---|---|---|---|
| 2026-12-05 | 1 | Vanesa | Aprobado | Brief aprobado. Desbloquea `specify-functional-architecture` |
| 2026-12-06 | 1 (cambio) | Vanesa | Confirmado | Añadidos umbrales de latencia: ≤ 5 s por pregunta del simulacro, ≤ 60 s para la revisión completa. Umbrales de falsos positivos y negativos explicitados (coinciden con los ya aprobados) |
| — | 2 | Vanesa | Pendiente | Resultados del piloto |

## 10. Preguntas abiertas

| Pregunta | Quién puede responder | Qué bloquea |
|---|---|---|
