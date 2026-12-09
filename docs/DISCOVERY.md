# Discovery: Asistente de entrevistas (practicar y consultar en vivo)

Fecha: 2026-12-05 · Responsable: Vanesa · Estado: revisado

**Resumen:** Resuelve que una candidata no pueda mantener su guion de entrevista actualizado ni llegar rápido al fragmento correcto en directo, lo que le hace perder tiempo y fluidez en un proceso de selección; sabremos que funciona cuando el tiempo para llegar a una sección pase de 2-4 s a ≤1 s en un simulacro de 10 preguntas, y las idas al Google Doc para editar pasen de "siempre" a 0 en una semana de práctica.

## 1. Problema

A Vanesa le cuesta mantener actualizado su guion mientras practica y llegar al fragmento correcto en pocos segundos durante la entrevista, porque el texto vive o en un Google Doc (fácil de editar, sin navegación rápida entre conceptos) o en una web HTML (navegable, pero editar exige tocar el HTML), lo que provoca que vuelva siempre al Doc y que, en directo, acabe tirando de memoria en lugar de apoyarse en el guion.

Qué pasa si no se hace: sigue con el Doc, pierde 2-4 s por búsqueda en plena conversación y se arriesga a quedarse en blanco sin una red de seguridad fiable. Además, no hay revisión de coherencia entre el guion, el CV y la oferta.

## 2. Proceso as-is

| # | Paso | Quién | Herramienta | Dato de entrada | Dato de salida | Origen |
|---|---|---|---|---|---|---|
| 1 | Escribir y reescribir el guion mientras practica | Vanesa | Google Doc / `MY-SCRIPT.md` (~160 KB, solo de referencia; no se importa, piezas con ID A1, B4…) | Oferta, CV, experiencia real | Texto de respuestas | [Verificado] |
| 2 | Practicar leyendo y estructurando el texto a su manera | Vanesa | Doc impreso o en pantalla | Guion | Texto memorizado por ideas | [Verificado] |
| 3 | Tener una web de consulta | Vanesa | `2027-interview-web` (HTML, sidebar, buscador) | Exportación del Doc | Navegación rápida | [Verificado] |
| 4 | Corregir texto en la web | Vanesa | Editar el HTML a mano | Cambio de texto | HTML nuevo | [Verificado] |
| 5 | Volver al Doc porque editar en la web es incómodo | Vanesa | Google Doc | Cambios | Doc y web desincronizados | [Verificado] |
| 6 | En la entrevista: escuchar la pregunta y localizar la sección | Vanesa | Esquema a la izquierda del Doc, ventana junto a la videollamada | Pregunta oída | Sección abierta | [Verificado] |
| 7 | Revisar coherencia, CV y oferta | Vanesa + Claude en conversación | Chat con Claude Code, a mano | Guion, CV, oferta | Sugerencias sueltas | [Verificado] |

## 3. Actores y puntos de dolor

| Actor | Qué hace | Herramienta actual | Dónde pierde tiempo | Qué error comete |
|---|---|---|---|---|
| Vanesa (candidata) | Prepara, practica y consulta en directo | Doc + HTML + `.md` | 2-4 s por sección, aun con pocas secciones y muy visuales; edita en un sitio y consulta en otro | A veces ni busca y tira de cabeza para no perder tiempo |
| Entrevistador (no usa la herramienta, depende del resultado) | Evalúa si entiende lo que construyó y si sabe justificar decisiones | Videollamada | Silencios largos si ella se pierde | Puede confundir "estar leyendo" con "no entender" |
| Jefes de Vanesa en su trabajo actual (primeros entrevistadores, para un ascenso) | Evalúan si merece el ascenso | Reunión o videollamada | Silencios si ella se pierde | Pueden notar que lee en lugar de explicar |

## 4. Reglas de negocio y excepciones

| Regla | Quién decide | Criterio | Ejemplo real | Excepción | Origen |
|---|---|---|---|---|---|
| El guion se edita en la propia app y se guarda solo | Vanesa | Un solo sitio de verdad, con texto enriquecido y sin tocar HTML | "Voy leyendo, hago clic y edito" | Importar ficheros: aplazado a la fase siguiente (decisión de 2026-12-07) | [Verificado] (petición suya) |
| Cada entrevista es un espacio propio (guion, CV usado, oferta) | Vanesa | Un guion para back, otro para front, etc. | Mainloop vs Senior Backend (ya existen las dos carpetas) | CV y oferta pueden compartirse entre entrevistas | [Verificado] |
| En vivo, localizar de tres maneras: voz, escribir, clic en una palabra | Vanesa | Si la voz falla, siempre hay alternativa manual | Palabra clave con definición en otra parte → clic y salta | Sin conexión o sin micrófono: solo manual | [Verificado] |
| La IA no inventa experiencia | Vanesa | Solo propone con base en el CV y el guion; marca lo no verificado | Convención ya usada: `[INVENTED]`, `[CONFIRM]`, `[CODE]` | — | [Verificado] (CLAUDE.md de la carpeta) |
| El análisis de IA es un botón que ella pulsa | Vanesa | Revisa coherencia interna, contradicciones y encaje con CV y oferta | "¿Esta pieza contradice B6?" | — | [Verificado] |
| Nada de lo que el guion diga puede ser falso | Vanesa | Toda sugerencia de la IA debe apoyarse en el CV o en el guion; lo que no esté respaldado se marca, no se afirma | Sugerir "enfatiza tu experiencia con X" solo si X está en el CV | — | [Verificado] (petición suya: "sin mentir") |
| El guion debe cubrir lo que la oferta pide oír | Vanesa | Cada requisito clave de la oferta tiene respuesta en el guion, o queda marcado como hueco | La oferta pide "sizing de beneficio con números"; si ninguna pieza lo cubre, se señala | Un requisito que no se cumple se aborda con honestidad, no se tapa | [Verificado] |
| Coherencia interna del guion | Vanesa | La misma decisión explicada en dos sitios no puede diferir; la autoría debe ser consistente | Una decisión técnica con dos versiones distintas; "hice 1, 2 y 3" frente a "la 3 la hice con un compañero" | Diferencias de detalle según la pregunta, siempre que no se contradigan | [Verificado] (sus ejemplos) |
| Cada entrevista tiene su idioma | Vanesa | Inglés o español según la entrevista (por ahora, español: la primera entrevista es el ascenso en su trabajo actual; si no sale, se buscarán ofertas fuera); el análisis y la búsqueda respetan el idioma de ese guion | Mainloop en inglés, otra entrevista en español | Un guion con partes en dos idiomas | [Verificado] |
| El guion no cambia durante la entrevista | Vanesa | En modo entrevista el guion es solo lectura; ninguna IA lo modifica. Los cambios se hacen antes, al practicar | El guion es lo que ya ensayó; improvisar cambios en directo la desorientaría | — | [Verificado] (petición suya) |
| La IA se apoya en el contexto de la entrevista | Vanesa | Las preguntas del simulacro salen solo del contexto, sin ver el guion; las sugerencias de huecos comparan guion, CV y contexto, y citan de dónde sale cada una | El contexto dice "construir de forma segura y mantenible"; la IA señala que el guion no menciona ninguna decisión de seguridad | — | [Verificado] (petición suya) |
| Debe sonar natural, no leído | Vanesa | El guion es una red de seguridad: se consulta de un vistazo, no se lee de corrido | Tener el texto a la vista "por si me quedo en blanco" | — | [Verificado] |
| No se comparte pantalla | Vanesa | La app va en ventana aparte | Ventana junto a la videollamada | Si algún día se pide compartir, hay que cuidar qué ventana se comparte | [Verificado] |

**Tolerancia a errores** (revisión con IA del guion) [Confirmado por Vanesa, 2026-12-06]

| Tipo de error | Qué significa aquí | Quién lo sufre | Coste o impacto | Tolerancia | Límite del patrocinador |
|---|---|---|---|---|---|
| Falso positivo | La IA marca una contradicción o un hueco que no lo es | Vanesa | Pierde unos minutos revisando un aviso inútil | Media: hasta el 30 % de avisos inútiles (coincide con los umbrales ya aprobados) | Coste de IA 5-10 € al mes |
| Falso negativo | La IA no detecta una contradicción real | Vanesa, ante sus jefes | Entra a la entrevista con una incoherencia que un entrevistador puede notar | Baja: como mucho 1 de cada 5 (coincide con los umbrales ya aprobados) | Latencia: pregunta del simulacro ≤ 5 s; revisión completa ≤ 60 s [Confirmado por Vanesa, 2026-12-06] |
| Afirmar experiencia no respaldada | La IA sugiere decir algo que no está en el CV ni en el guion | Vanesa | Riesgo de decir algo falso en la entrevista | Cero (regla dura) | — |

## 5. Alcance del MVP

**Dentro**
- Varias entrevistas cargables (previsto 2-3 a la vez), cada una con guion, CV y oferta, y cada una en su idioma (inglés o español).
- Vista de lectura con **esquema lateral clicable** (como el esquema de Google Docs: un clic salta a la sección) y texto al otro lado, siempre visible. Además, enlaces entre conceptos y definiciones dentro del texto.
- Edición in situ con **texto enriquecido** (como en Google Docs: títulos, negritas, listas…) y guardado automático. Sin tocar HTML. El objetivo es dejar de editar en Google Docs para siempre.
- Localizar una sección por **texto escrito** y por **clic en una palabra** vinculada, con un objetivo de menos de 1 s.
- Seguimiento de la posición del scroll como contexto de "dónde estoy".
- Botón de IA que analiza el guion completo e informa de:
  - contradicciones, sobre todo una misma decisión explicada de dos formas o autoría incoherente (qué hice yo y qué hice con otros);
  - requisitos de la oferta sin respuesta en el guion;
  - sugerencias de qué enfatizar, con palabras clave y preguntas probables de la oferta, siempre citando de dónde sale cada una (CV o guion).
- Uso personal: un solo usuario.
- **Contexto de la entrevista:** un espacio editable por entrevista donde Vanesa escribe el perfil objetivo (AI Engineer / Architect / FDE), lo que busca la empresa, criterios para construir el producto final (escalable, seguro, eficiente, mantenible) y cualquier nota que se le vaya ocurriendo. Es la fuente que lee la IA para generar las preguntas del simulacro y para sugerir qué falta en el guion. Se puede partir de un documento existente (por ejemplo, la oferta de Mainloop).
- **Simulacro de entrevista (primera versión):** la IA plantea preguntas en un chat junto al guion; Vanesa responde **en voz alta, fuera de la app**, y la app registra cuánto tarda en llegar a la sección. En esta versión la IA no recibe ni evalúa las respuestas, y nunca toca el guion.
- Sin importación del guion antiguo: Vanesa crea uno nuevo en la app. La importación de ficheros queda para la fase siguiente (decisión de 2026-12-07).

**Fuera**

| Petición | Motivo | Condición para reabrir |
|---|---|---|
| Escucha en vivo con sugerencia automática de la pieza | Es lo más deseado pero también lo más frágil: el micrófono capta altavoces, requiere transcripción en tiempo real y el audio de un tercero pasa por un servicio externo | Cuando el MVP de búsqueda manual funcione y se resuelva la cuestión del audio y el consentimiento (ver preguntas abiertas) |
| IA que redacta respuestas nuevas en directo | Si se hiciera, sería un **chat aparte** que nunca modifica el guion. El guion es lo que ensayas y no puede cambiar durante la entrevista. Además, la entrevista evalúa entender, no leer, y podría incumplir las normas del proceso | Cuando Vanesa decida que lo quiere, como chat independiente y de solo lectura sobre el guion |
| **Siguiente feature:** respuesta escrita en el chat (con Wispr Flow, que escribe en cualquier campo) y **feedback breve de la IA** sobre la respuesta | El piloto mide la localización de la sección; sumar respuestas y feedback añade variables y alcance | Cuando el piloto dé Go (ya decidido como siguiente paso) |
| Sincronización con Google Docs (en cualquier sentido) | **Decisión: no se hará.** El MVP busca dejar Google Docs para siempre, y una sincronización reintroduciría dos fuentes de verdad | Ninguna |
| Colaboración o compartir con terceros | No pedido | Si quiere que alguien le revise el guion |

## 6. Métricas de éxito

| Métrica | Hoy (línea base) | Objetivo | Cómo se mide | Quién lo confirma |
|---|---|---|---|---|
| Tiempo para llegar a una sección en directo | 2-4 s (con pocas secciones) | ≤ 1 s con clic o búsqueda | Cronometrar 10 preguntas simuladas | Vanesa |
| Veces que "tira de cabeza" por no perder tiempo | Varias en la última entrevista (sin cifra) | Contarlas en cada simulacro y que bajen | Auto-registro en simulacros | Vanesa |
| Idas al Google Doc para editar | Siempre | 0 en una semana de práctica | Contar durante una semana | Vanesa |
| Requisitos clave de la oferta cubiertos por el guion | No medido | 100 % cubiertos o marcados como hueco consciente | Informe de IA, revisado por Vanesa | Vanesa |
| Contradicciones detectadas antes de la entrevista | Ninguna sistemática | Informe de IA antes de cada entrevista | Revisar el informe y confirmar cuáles eran reales | Vanesa |

## 7. Glosario

| Término | Significado | Sinónimos que NO se usan |
|---|---|---|
| Entrevista | Espacio con su guion, CV elegido y oferta | Proyecto, carpeta |
| Guion | Texto completo para una entrevista, dividido en piezas | Documento, script |
| Pieza | Fragmento con ID (A1, B4…) que se puede decir solo | Sección, bloque |
| Esquema | Lista lateral clicable de piezas para saltar a ellas | Menú, índice |
| Enlace de concepto | Palabra o frase que lleva a la pieza donde se profundiza | Hipervínculo, link |
| Análisis | Revisión de IA de coherencia y encaje con CV y oferta | Auditoría |
| Contradicción | Dos partes del guion que dicen cosas distintas sobre la misma decisión o sobre quién la hizo | Error, inconsistencia |
| Hueco | Requisito de la oferta que el guion no responde | Falta, carencia |
| Contexto de la entrevista | Espacio editable con el perfil objetivo y notas, que lee la IA para el simulacro y los huecos | Oferta (a secas), briefing |

## 8. Preguntas abiertas

| Pregunta | Quién puede responder | Qué bloquea |
|---|---|---|
| ¿Se podría transcribir el audio de la videollamada? Vanesa no sabe si el proceso lo permite ni tiene por qué consultarlo; hay que decidir si se hace y comprobar normas de grabación y protección de datos | Vanesa | Solo la fase posterior de escucha en vivo, no el MVP |

## 9. Supuestos y riesgos

| Supuesto o riesgo | Impacto si falla | Cómo se comprobará |
|---|---|---|
| [Supuesto] La búsqueda escrita y el clic en palabra bastan para bajar de 2-4 s a ≤1 s | La herramienta no mejora lo que ya tiene | Simulacro cronometrado con el prototipo |
| [Riesgo] Apoyarse en el texto durante la entrevista puede sonar a lectura | Se pierde el "entiende lo que construyó" | Practicar con el guion como red, no como guion a leer; se usa solo si se queda en blanco |
| [Supuesto, confirmado] Los datos (guion, CV, oferta) pueden enviarse a un servicio de IA | Si cambia, el análisis tendría que ser local | Confirmado por Vanesa el 2026-12-05; revisar si el guion incluye datos internos de la empresa de Vanesa |
| [Restricción] Coste de la IA entre 5 y 10 € al mes | Si se supera, la herramienta no es sostenible para uso personal | Fijar el tope en el brief y vigilar el gasto en el piloto |
| [Riesgo] Audio de un tercero a un servicio externo | Problema de privacidad o de normas del proceso | Resolver antes de la fase de escucha |
| [Riesgo] La IA sugiere experiencia que no es suya | Mentir en la entrevista | Marcar siempre `[INVENTED]`, y exigir que cada sugerencia cite el CV o el guion |
| [Riesgo] Datos internos de la empresa de Vanesa dentro del guion, enviados a un servicio externo | Exposición de información de empresa | Revisar qué datos internos aparecen en el guion antes de enviarlo a la IA (decisión técnica en Specify) |
| [Supuesto] 160 KB de guion caben bien en una vista de lectura rápida | Lentitud o búsqueda poco útil | Probar con un guion de prueba de ese tamaño |
