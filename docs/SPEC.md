# SPEC: Asistente de entrevistas

Fecha: 2026-12-09 · Responsable: Vanesa · Estado: aprobado (Vanesa, 2026-12-09), incluidos Flujo 5, Flujo 6, R14 a R17 y A17 a A23
Sustituye a: [archive/SPEC-2026-12-07.md](archive/SPEC-2026-12-07.md). Motivo: la versión aprobada nombraba los enlaces de concepto, el formato y la gestión de piezas, pero no definía cómo se hacen ni que se conservan al cerrar la app.
Basado en: [DISCOVERY.md](DISCOVERY.md) y [PILOT-BRIEF.md](PILOT-BRIEF.md) (estado aprobado) · Reglas: [CONSTITUTION.md](CONSTITUTION.md) · Arquitectura: [ARCHITECTURE.md](ARCHITECTURE.md) · Marca: [BRAND.md](BRAND.md)

## 1. Objetivo y alcance

Una app local para editar, practicar y consultar el guion de una entrevista en un solo sitio, y llegar a la pieza correcta en ≤ 1 s. En el piloto, una entrevista (la de ascenso, en español).

**Dentro** (alcance de `DISCOVERY.md` §5 menos los recortes del brief §2):
- Esquema lateral clicable y texto siempre visible, con enlaces de concepto.
- Edición con texto enriquecido y guardado automático.
- Búsqueda por texto escrito y clic en una palabra enlazada.
- Posición de scroll como contexto de "dónde estoy".
- Contexto de la entrevista, CV y oferta como textos editables.
- Botón de análisis con IA (contradicciones, huecos de la oferta, sugerencias con cita).
- Simulacro v1: la IA plantea 10 preguntas desde el contexto; Vanesa responde en voz alta fuera de la app; la app cronometra hasta la pieza.

**Fuera:**

| Qué | Motivo | Condición para incorporarlo |
|---|---|---|
| Varias entrevistas a la vez | Basta una para la hipótesis (brief §2) | Go y segunda entrevista. **El diseño no lo impide:** cada entrevista es una carpeta propia |
| Guion en dos idiomas | Por ahora español (brief §2) | Junto a la segunda entrevista |
| Respuesta escrita en el chat con feedback de la IA | Añadiría variables al piloto (brief §2) | Go del piloto (F2 del roadmap) |
| Escucha en vivo | Frágil y sin resolver el audio (Discover §5) | Búsqueda manual funcionando y audio resuelto (F4) |
| IA que redacta respuestas en directo | Sería un chat aparte de solo lectura | Cuando Vanesa lo decida |
| Sincronización con Google Docs | Decisión: no se hará (P3) | Ninguna |
| Colaboración, cuentas, nube | No pedido (P6) | Si cambia P6 |

## 2. Actores y permisos

| Rol | Ver | Crear | Editar | Borrar | Acciones especiales |
|---|---|---|---|---|---|
| Vanesa | Todo | Entrevista, guion, simulacro, notas | Guion, CV, oferta, contexto, configuración | Nada en el piloto (solo se añaden copias y eventos) | Analizar, crear simulacro, marcar "aquí está", juzgar hallazgos, apagar la IA |
| IA (sistema) | Guion, CV, oferta y contexto, solo al pedir un análisis; **solo el contexto** al generar el simulacro | Análisis y lista de preguntas | **Nada del guion (P2)** | Nada | Ninguna |

## 3. Entidades y estados

### Entrevista

Campos clave: nombre (obligatorio), idioma (obligatorio, hoy `es`), carpeta de datos. Cada entrevista es una carpeta, de modo que varias no se mezclan.

### Guion y pieza

Campos clave: texto Markdown (obligatorio); cada **pieza** es un encabezado con ID (`## B4 Título`). Piezas, esquema, enlaces y búsqueda son datos derivados.

Datos que no se sobrescriben: copias fechadas del guion; análisis ya generados; listas de preguntas de simulacro; eventos.

### Análisis y hallazgo

| Desde | Hacia | Quién lo dispara | Condición | Efecto secundario |
|---|---|---|---|---|
| — | en curso | Vanesa (botón Analizar) | IA activa, sin términos sensibles, bajo el techo, sin otro análisis en curso | Evento `ai_call` al terminar |
| en curso | listo | Sistema | Salida válida; cada hallazgo con cita verificada | Los hallazgos sin cita válida se descartan y se anota `citation_rejected` |
| en curso | fallido | Sistema | Timeout o salida inválida tras un reintento | Mensaje claro a Vanesa; sin hallazgos |
| listo | (cada hallazgo) útil o inútil | Vanesa | Veredicto manual | Evento `finding_verdict`; sirve para el 30 % de falsos positivos |

### Simulacro

| Desde | Hacia | Quién lo dispara | Condición | Efecto secundario |
|---|---|---|---|---|
| — | preparado | Vanesa | Contexto no vacío | Se guardan las 10 preguntas, **sin guion en la petición**; no se modifican |
| preparado | en curso | Vanesa | — | Empieza la pregunta 1 |
| en curso | en curso | Vanesa ("Aquí está") | Pregunta mostrada | Evento `found_marked`; siguiente pregunta |
| en curso | terminado | Sistema | Pregunta 10 marcada | Resumen: media, máximo y número de preguntas > 2 s |

## 4. Reglas de negocio

| # | Regla | Ejemplo | Origen |
|---|---|---|---|
| R1 | El guion se edita en la app y se guarda solo, sin tocar HTML | Escribes y, tras 1 s sin teclear, aparece "Guardado" | [Verificado] Discover §4; P3 |
| R2 | En modo lectura el guion es solo lectura; la IA nunca lo modifica | Pulsas Analizar y `guion.md` queda idéntico | [Verificado] Discover §4; P2 |
| R3 | Toda sugerencia o hallazgo cita una fuente existente; el texto citado se verifica | Un "enfatiza X" sin cita en el CV no se muestra | [Verificado] P1; ADR-004 |
| R4 | No se envía nada a la IA si hay un término sensible | El guion menciona un sistema interno de la lista: el envío se bloquea | [Verificado] P4; ADR-004 |
| R5 | Las preguntas del simulacro salen solo del contexto, sin ver el guion; la lista se guarda antes y no cambia | La petición a la IA no contiene el guion | [Verificado] Brief §6 |
| R6 | No se pierde texto: autosave, reintento y copias fechadas | Falla la escritura: el texto sigue en pantalla y se reintenta | [Verificado] P5 |
| R7 | Coste de IA: aviso a 5 €, bloqueo a 10 € al mes | A 10 € el botón Analizar se desactiva con mensaje | [Verificado] Brief §5 |
| R8 | El análisis, la búsqueda y las preguntas respetan el idioma de la entrevista | Entrevista en español, preguntas en español | [Verificado] Discover §4 |
| R9 | Un hallazgo solo cuenta como falso positivo si Vanesa lo marca "inútil" | Marcas inútil 2 de 8 avisos: 25 %, bajo el 30 % | [Verificado] Brief §6 |
| R10 | Tiempo hasta la pieza = de `question_shown` a `found_marked` de la misma pregunta; la media y el máximo se calculan sobre las 10 | Pregunta 3: 0,8 s | [Propuesta] (ver decisión D4) |
| R11 | Una pieza es un encabezado con ID; los enlaces de concepto son enlaces a `#ID` | `[caché](#B4)` | [Propuesta] ADR-002 |
| R12 | El guion se crea y se escribe dentro de la app, desde cero; no hay importación de ficheros ni sincronización en esta fase | — | [Verificado] decisión de Vanesa, 2026-12-07 |
| R14 | Un enlace de concepto se crea en modo Edición: seleccionas una palabra o frase, eliges la pieza de destino en un selector con búsqueda y queda guardado dentro de `guion.md` (como cualquier otro cambio, con el guardado automático). Solo puede apuntar a piezas existentes. No vive en memoria ni en caché: sigue ahí al cerrar y reabrir la app. Quitar un enlace conserva el texto | Enlazas "caché" a B7, cierras el navegador, reabres: "caché" sigue enlazada a B7 | [Verificado] petición de Vanesa, 2026-12-08 (persistencia); creación y destino [Propuesta] |
| R15 | En modo Edición se pueden **renombrar, añadir y borrar piezas**. El título se edita en el propio texto. El ID lo asigna la app al crear (letra de la pieza abierta + siguiente número libre) y **no cambia al renombrar**, así que renombrar no rompe enlaces. Una pieza nueva se inserta debajo de la abierta. Borrar pide confirmación, dice cuántas piezas tienen enlaces hacia ella y los deja marcados como rotos (R14). No se puede borrar la única pieza. Todo se guarda como cualquier cambio (Flujo 2) | Renombras B7 a "Resultados de latencia": sigue siendo B7 y `[caché](#B7)` funciona | [Verificado] petición de Vanesa, 2026-12-09; ID automático e inmutable [Propuesta] |
| R16 | El formato del texto es **solo Markdown**: negrita, cursiva, lista, cita, enlace de concepto y **resaltado** (`==texto==`, extensión de Markdown). No hay color de texto ni tamaño libres: el tamaño lo da la jerarquía de títulos y el color lo da el estilo (BRAND). La barra de formato aparece solo en modo Edición, encima del texto | Resaltas "latencia"; en `guion.md` queda `==latencia==` | [Verificado] decisión de Vanesa, 2026-12-09 |
| R17 | Al abrir la app se muestra la **primera pieza** del guion. Si la pieza abierta desaparece (se borra), se abre la más cercana. Si no hay ninguna pieza, se muestra "Aún no hay guion. Empieza a escribir." Ninguna pieza concreta (por ejemplo A1) se da por existente | Borras A1 y reabres: se muestra la que quedó primera, sin avisos de error | [Verificado] aprobado por Vanesa, 2026-12-09; fallo encontrado en el prototipo |
| R13 | El guion se muestra como **un solo documento continuo** que se recorre con scroll, como un Google Doc. El esquema lateral marca la pieza que estás viendo y, al hacer clic en una pieza, salta a ella (sin animación). Los enlaces de concepto también saltan | Abres B7 desde un enlace y sigues bajando hasta B8 sin cambiar de pantalla | [Verificado] petición de Vanesa, 2026-12-07 |

## 5. Flujos

### Flujo 1: Localizar una pieza (momento crítico)

Disparador: Vanesa oye o lee una pregunta.

| Paso | Componente | Acción | Si falla |
|---|---|---|---|
| 1 | Interfaz | Muestra la pregunta (en simulacro, barra fija arriba) y registra `question_shown` | — |
| 2 | Vanesa | Hace clic en el esquema, escribe en la búsqueda o hace clic en una palabra enlazada | — |
| 3 | Interfaz | Muestra la pieza (≤ 300 ms) y registra `section_opened` | Si la pieza no existe: aviso "No encuentro esa pieza" y no cambia la vista |
| 4 | Vanesa | Pulsa "Aquí está" (o tecla Espacio) | — |
| 5 | Interfaz | Registra `found_marked` | Si no se registra, el cronómetro sigue y se avisa |

Casos límite: búsqueda sin resultados (mensaje, no pantalla vacía); dos piezas con el mismo ID (se avisa al cargar y se resalta); clic en un enlace roto; pulsar "Aquí está" dos veces (solo cuenta la primera); pérdida de foco de la ventana (el cronómetro no se pausa).

### Flujo 2: Editar y guardar

Disparador: Vanesa escribe en modo edición.

| Paso | Componente | Acción | Si falla |
|---|---|---|---|
| 1 | Interfaz | Detecta una pausa de 1 s y envía el texto con su `revision` | Guarda en memoria y reintenta |
| 2 | ScriptStore | Escribe `guion.md`, incrementa la revisión y crea una copia fechada (como mucho cada 5 minutos) | Devuelve error; la interfaz avisa y conserva el texto |
| 3 | Interfaz | Muestra "Guardado" | — |

Casos límite: dos pestañas abiertas (la más antigua recibe 409 y se le pide recargar); disco lleno (aviso claro y texto en memoria); servidor caído (el texto se conserva en la pestaña y se reintenta cuando vuelve); cierre de la pestaña con cambios sin guardar (aviso del navegador).

### Flujo 5: Crear un enlace de concepto

Disparador: en modo Edición, Vanesa selecciona una palabra o frase y pulsa "Enlazar a pieza" (o Ctrl+K).

| Paso | Componente | Acción | Si falla |
|---|---|---|---|
| 1 | Interfaz | Abre el selector de piezas con un cuadro de búsqueda (lista del esquema; filtra mientras escribes) | Sin texto seleccionado: el botón está desactivado con su motivo |
| 2 | Vanesa | Elige la pieza con clic o con Enter | Esc cierra el selector y no cambia nada |
| 3 | Interfaz | Convierte la selección en enlace a `#ID` (subrayado violeto) y lo envía con el guardado automático del Flujo 2 | Si falla el guardado, mismo tratamiento que el Flujo 2 (el texto y el enlace siguen en pantalla y se reintenta) |
| 4 | ScriptStore | Escribe `guion.md` con `[texto](#ID)` | Devuelve error; la interfaz avisa |

Quitar o cambiar: clic en un enlace en modo Edición muestra "Ir a B7", "Cambiar destino" y "Quitar enlace" (conserva el texto).

Casos límite: selección que ya contiene un enlace (se pregunta si reemplazarlo); selección que cruza dos piezas (se rechaza con mensaje); pieza de destino que luego se borra (el enlace se marca roto al cargar y se resalta; renombrarla no lo rompe, R15); sin ninguna otra pieza (el selector muestra "No hay piezas a las que enlazar"); cerrar la pestaña justo después de enlazar (aviso del navegador si hay cambios sin guardar, como en el Flujo 2).

### Flujo 6: Dar formato y gestionar piezas

Disparador: en modo Edición, Vanesa usa la barra de formato (encima del texto) o los controles de piezas (botón "+ Pieza" bajo el esquema; "Borrar pieza" en la barra).

| Paso | Componente | Acción | Si falla |
|---|---|---|---|
| 1 | Vanesa | Selecciona texto y pulsa Negrita, Cursiva, Lista, Cita o Resaltar (Ctrl+B, Ctrl+I, Ctrl+Shift+H). Pulsar de nuevo quita el formato | Sin selección dentro de una pieza, o con selección que cruza dos piezas: no hace nada |
| 2 | Vanesa | Pulsa "+ Pieza": aparece una pieza nueva debajo de la abierta, con ID asignado y el título "Nueva pieza" seleccionado para escribir | — |
| 3 | Vanesa | Escribe el título en el propio encabezado (Enter termina; vacío queda "Sin título") | — |
| 4 | Vanesa | Pulsa "Borrar pieza", lee la confirmación y acepta | Cancelar no cambia nada |
| 5 | Interfaz | Envía el cambio con el guardado automático del Flujo 2; el esquema se actualiza al momento | Mismo tratamiento que el Flujo 2 |
| 6 | ScriptStore | Escribe `guion.md` con `## ID Título`, `**negrita**`, `*cursiva*`, `==resaltado==`, listas y citas | Devuelve error; la interfaz avisa |

Casos límite: dos piezas con el mismo ID (no puede pasar: el ID lo asigna la app); borrar una pieza con enlaces entrantes (confirmación con el recuento; los enlaces quedan rotos, A18); borrar la única pieza (se rechaza con mensaje); título vacío; resaltar texto que ya contiene un enlace.

### Flujo 3: Analizar el guion

Disparador: Vanesa pulsa "Analizar guion".

| Paso | Componente | Acción | Si falla |
|---|---|---|---|
| 1 | AnalysisService | Lee guion, CV, oferta y contexto (solo lectura) y pide el envío a AIGateway | Si no se pueden leer, error claro; no se llama a la IA |
| 2 | AIGateway (PrivacyFilter y CostGuard) | Comprueba IA activa, clave, techo de gasto, tamaño (< 100 000 tokens) y términos sensibles | Respuesta con el motivo (ver errores del contrato); no se llama a la IA |
| 3 | AIGateway (LLMClient) | Envía guion, CV, oferta y contexto, cada uno etiquetado, y el modelo de `config.json`; valida el esquema | Un reintento ante 429, 5xx o salida inválida; después, estado "fallido" |
| 4 | CitationVerifier | Verifica cada cita contra su fuente | Hallazgos sin cita válida descartados con evento |
| 5 | AnalysisService | Guarda el análisis y devuelve el informe | Error de escritura: aviso y se conserva el resultado en memoria |
| 6 | Interfaz | Muestra el informe con cada hallazgo, su cita y los botones útil o inútil | — |
| 7 | AIGateway y EventLog | Registra `ai_call` con modelo, tokens, coste y duración | — |

Casos límite: doble clic (un solo análisis); techo de gasto alcanzado (bloqueo); IA apagada (mensaje); guion vacío (no se llama); el análisis tarda más de 90 s (cancela y avisa).

### Flujo 4: Simulacro cronometrado

Disparador: Vanesa pulsa "Nuevo simulacro".

| Paso | Componente | Acción | Si falla |
|---|---|---|---|
| 1 | SimulacroSvc | Comprueba que el contexto no está vacío y genera 10 preguntas **sin enviar el guion** | Mensaje claro; no se crea el simulacro |
| 2 | SimulacroSvc | Guarda la lista (no se edita) | — |
| 3 | Interfaz | Muestra la pregunta 1 en la barra fija y registra `question_shown` | — |
| 4 | Vanesa | Localiza la pieza (Flujo 1) y pulsa "Aquí está" | — |
| 5 | Interfaz | Pasa a la siguiente; al terminar muestra media, máximo y cuántas > 2 s | — |

Casos límite: cerrar la pestaña a mitad (el simulacro queda "en curso" y se puede retomar desde la pregunta pendiente); preguntas repetidas o poco útiles (se anota con la nota rápida; no se regenera: la lista no cambia); la IA no responde (se puede reintentar la creación; no se crea simulacro vacío).

## 6. Criterios de aceptación

| # | Dado | Cuando | Entonces |
|---|---|---|---|
| A1 | Un guion abierto en edición | Vanesa deja de teclear 1 s | `guion.md` contiene el cambio y se ve "Guardado" |
| **A2** | Un simulacro cronometrado de 10 preguntas nuevas, en las condiciones del piloto | Vanesa localiza cada pieza y pulsa "Aquí está" | La media es ≤ 1 s y ninguna pregunta supera 2 s (métrica principal del brief) |
| **A3** | Un término sensible en el guion, o "Apagar IA" activado, o el techo de gasto alcanzado | Se pide un análisis o un simulacro | No se llama a la IA y se muestra el motivo (límites y kill-switch del brief §4) |
| A4 | Un fallo de escritura en el disco | Vanesa sigue editando | El texto permanece en pantalla, se reintenta y se avisa; existe una copia fechada anterior |
| A5 | Un guion cualquiera | Se ejecuta un análisis completo | El hash de `guion.md` antes y después es idéntico; no existe ninguna ruta de escritura de la IA sobre el guion |
| A6 | Una respuesta de la IA con una cita cuyo texto no está en la fuente | El servidor valida | Ese hallazgo no se muestra y se registra `citation_rejected` |
| A7 | Un envío con términos sensibles | Se pide el análisis | Respuesta 409 con los términos y las piezas, y ninguna llamada a la IA |
| A8 | Gasto del mes ≥ 5 € / ≥ 10 € | Se pide un análisis | Aviso a 5 €; bloqueo con mensaje a 10 € |
| A9 | Un análisis en curso | Vanesa pulsa Analizar otra vez | No se lanza un segundo análisis ni se cobra dos veces |
| A10 | Una copia del guion con 5 contradicciones plantadas por Claude | Se ejecuta el análisis | Detecta al menos 4 de 5; como máximo el 30 % de los avisos marcados inútiles; 0 sugerencias con experiencia no respaldada |
| A11 | Condiciones del piloto | Se genera una pregunta del simulacro y se ejecuta un análisis | Pregunta ≤ 5 s; análisis completo ≤ 60 s (confirmado 2026-12-06) |
| A12 | Un contexto rellenado | Se crea un simulacro | La petición a la IA no contiene el guion; son 10 preguntas; la lista no cambia después (hash) |
| A13 | Modo lectura | Vanesa escribe en el texto | No se modifica nada |
| A14 | Una pestaña con una revisión antigua | Guarda | Recibe 409 y no pisa la versión guardada |
| A15 | Un guion de prueba en Markdown (fichero de ejemplo del repo, con unas 20 piezas con ID y enlaces de concepto) | Se carga en el editor, se guarda y se compara | Las piezas, sus IDs, los enlaces y el formato (negrita, cursiva, lista, cita, `==resaltado==`) se conservan sin pérdida (prueba de ADR-002) |
| A16 | La IA con una sugerencia de enfatizar algo | Se muestra | Lleva una cita válida del CV o del guion |
| A17 | Un guion abierto en edición y una palabra seleccionada | Vanesa la enlaza a la pieza B7 desde el selector y espera "Guardado" | `guion.md` contiene `[palabra](#B7)`; al reiniciar el servidor y reabrir la app, la palabra sigue enlazada y al hacer clic abre B7 |
| A18 | Un enlace a una pieza que luego se borra | Se carga el guion | El enlace aparece marcado como roto; el clic muestra un mensaje y no falla; no se pierde el texto |
| A19 | Un guion abierto en edición con texto seleccionado | Aplica negrita, cursiva, lista, cita y resaltado, espera "Guardado", reinicia el servidor y reabre | `guion.md` contiene `**`, `*`, lista, `>` y `==`; todo se ve igual al reabrir |
| A20 | Una pieza B7 con un enlace entrante desde B4 | Renombra B7 | B7 conserva su ID, el esquema muestra el título nuevo, el enlace de B4 sigue funcionando y el cambio sobrevive al reinicio |
| A21 | Abierta la pieza B4 | Pulsa "+ Pieza" | Aparece debajo de B4 con un ID libre y el título en edición; el esquema la lista; sobrevive al reinicio |
| A22 | Una pieza con enlaces entrantes | Pulsa "Borrar pieza" y acepta | La confirmación dice cuántas piezas la enlazan; la pieza desaparece del texto y del esquema; esos enlaces quedan rotos (A18); cancelar no cambia nada; no deja borrar la única pieza |
| A23 | Un guion en el que se ha borrado la primera pieza (A1) | Se reabre la app, se enlaza, se quita un enlace y se pasa a modo Edición | Nunca aparece "No encuentro…"; se muestra la primera pieza que exista |

## 7. Requisitos no funcionales relevantes

- **Ventana pequeña:** usable desde 480 × 700 px `[Propuesta]` (pregunta Q2).
- **Presupuesto de tiempo:** abrir una pieza ≤ 300 ms de la parte técnica, para dejar margen a la persona dentro del 1 s.
- **Idioma:** español en la interfaz; el de cada entrevista en análisis, búsqueda y preguntas.
- **Coste:** techo 10 € al mes, objetivo 5 €; coste unitario objetivo propuesto en ADR-003 (análisis ≤ 0,15 $, preguntas ≤ 0,02 $), pendiente de aprobación.
- **Instrumentación:** `eventos.jsonl` con `question_shown`, `section_opened`, `found_marked`, `finding_verdict`, `ai_call`, `privacy_block`, `citation_rejected`, `save_failed`, `backup_created`, `kill_switch`, `note`. Sin ellos no hay puerta 2.
- **Privacidad:** el servidor solo escucha en `127.0.0.1`; los datos están en tu equipo; solo salen a la IA guion, CV, oferta y contexto, y nunca con términos sensibles.
- **Sin conexión:** todo funciona salvo el análisis y el simulacro.

## 8. Preguntas abiertas

| Pregunta | Quién responde | Qué bloquea |
|---|---|---|
| **Q1.** ¿En qué carpeta va el repo y en cuál los datos? Propuesta: repo en `learning-2027/interview-assistant-app/`, datos en una carpeta aparte fuera del repo | Vanesa | La historia del esqueleto |
| **Q2.** ¿Qué tamaño tiene la ventana junto a la videollamada? Propuesta: 480 × 700 px mínimo | Vanesa | Los wireframes y las comprobaciones de diseño |
| **Q3.** ¿Qué términos son datos internos de tu empresa (sistemas, clientes, nombres de proyecto)? La lista vive solo en tu carpeta de datos, fuera del repo y de GitHub, y se rellena antes del primer análisis | Vanesa | El primer análisis con IA |
| **Q4.** ¿En qué formato están el CV y la oferta? Propuesta: pegar texto en la app; la importación de ficheros (`.md`, `.txt`, PDF, Word) queda para la fase siguiente | Vanesa | Cómo se introducen el CV y la oferta |
| **Q5.** ¿Se podría transcribir el audio del entrevistador? (heredada de Discover §8) | Vanesa | Solo F4, no el MVP |

**Respuestas de Vanesa (2026-12-07):** Q1 y Q2 aceptan la propuesta (repo en `learning-2027/interview-assistant-app/`, datos fuera del repo; ventana mínima 480 × 700 px). Q3: la lista de términos se rellena con datos internos de su empresa y **no se publica**; ningún documento ni skill del repo nombra a la empresa. Q4: pegar texto; importación de ficheros en la fase siguiente. Q5: dice que sí se puede transcribir el audio del entrevistador; se anota para F4 y P7 sigue vigente hasta que lo confirme con la norma o el consentimiento concreto.

### Decisiones que requieren tu criterio

**Estado (2026-12-07):** D1 local para el MVP; D2 Markdown; D3 se decide con una evaluación (ver ADR-003); D4 propuesta aceptada; D5 bloquear con confirmación expresa (decidido 2026-12-07); D6 propuesta aceptada; D7 una sola llamada, **mostrando las preguntas una a una**.


| # | Decisión | Opciones (pros y contras) | Recomendación | Cuándo recomendaría la otra |
|---|---|---|---|---|
| D1 | Dónde se ejecuta | **Local en el navegador:** coste 0, datos en tu equipo, rápido; hay que arrancar un servidor. **Escritorio:** ventana propia; más trabajo. **Nube:** acceso desde cualquier sitio; cuenta, coste y datos fuera (ADR-001) | Local en el navegador | Escritorio si el arranque manual estorba; nube si necesitas usarla desde otro equipo |
| D2 | Formato del guion | **Markdown en ficheros:** legible, copia fácil; posible pérdida en el editor. **JSON del editor:** sin pérdida, ilegible a mano. **SQLite:** búsqueda; innecesario aquí (ADR-002) | Markdown, con prueba de ida y vuelta primero | JSON si la prueba pierde formato que te importa |
| D3 | Modelo de IA | **Sonnet 5.5:** más preciso, unos 0,13 $ por análisis. **Haiku 5.5:** unas 20 veces más barato, por medir. Medir ambos con el conjunto de las 5 contradicciones (ADR-003) | Empezar con Sonnet para el análisis, Haiku para las preguntas; elegir tras medir | Haiku también para el análisis si cumple 4 de 5 y el 30 %; Sonnet para las preguntas si salen pobres |
| D4 | Cómo se mide el tiempo hasta la pieza | **Pulsar "Aquí está":** mide lo que Vanesa considera la respuesta; añade una pulsación. **Última pieza abierta antes de la siguiente pregunta:** sin pulsación; incluye vacilaciones. **Primera pieza abierta:** puede no ser la correcta | "Aquí está" con Espacio | Última pieza abierta si la pulsación altera tu ritmo en el simulacro |
| D5 | Qué hace el filtro de términos sensibles | **Bloquea** hasta que corrijas o confirmes: más seguro, algo más lento. **Solo avisa:** rápido, pero un descuido envía el dato. **Revisión manual cada vez:** depende de que te acuerdes (ADR-004) | Bloquea y pide confirmación expresa | Solo aviso si resultara molesto y tu lista de términos es muy corta |
| D6 | Cómo es el "chat" del simulacro | **Barra de pregunta fija arriba con historial plegable:** cabe en 480 px y no tapa el texto. **Panel de chat lateral:** más fiel al chat, ocupa la mitad de la ventana. En el piloto no hay respuestas escritas, así que no necesitas un campo de texto | Barra fija con historial plegable | Panel lateral cuando llegue F2 (respuestas escritas con Wispr Flow) y haga falta escribir |
| D7 | Generación de las preguntas (decidido: una llamada; la interfaz muestra una pregunta cada vez, nunca la lista) | **Lista de 10 de una sola llamada, antes de empezar:** la pregunta aparece al instante; la espera ocurre una vez. **Una llamada por pregunta:** cumple "≤ 5 s por pregunta" literalmente; 10 esperas. Se mide en el piloto | Lista de 10 en una llamada, midiendo que no pase de 5 s | Una llamada por pregunta si la lista completa tarda demasiado o las preguntas se repiten |

## 9. Experiencia de usuario

**Marca y tono:** [BRAND.md](BRAND.md)

**Recorrido principal (simulacro; igual que en una entrevista real):**

`Pregunta mostrada ➔ ★ localizar la pieza ➔ mirar de un vistazo ➔ responder con tus palabras ➔ "Aquí está" ➔ siguiente`

El momento crítico es entre ver la pregunta y tener la pieza en pantalla. Todo se optimiza para que ocurra en ≤ 1 s con una sola acción.

| Paso | Objetivo del usuario | Qué ve / hace | Riesgo de duda o error |
|---|---|---|---|
| Pregunta mostrada | Entender qué se pregunta | Barra fija arriba con la pregunta y el cronómetro | No saber qué palabra buscar |
| ★ Localizar la pieza | Llegar a la respuesta ya | Clic en el esquema, búsqueda o clic en una palabra enlazada | Dudar entre dos piezas parecidas |
| Mirar de un vistazo | Recordar la idea | Título y primeras líneas legibles sin desplazarse | Texto largo que invita a leer de corrido |
| "Aquí está" | Marcar que ya está | Espacio o botón | Olvidarlo y que el tiempo se infle |

Recorridos secundarios: **editar** (clic en Editar, escribir, ver "Guardado") y **analizar** (Analizar, leer hallazgos, marcar útil o inútil). **Recuperación tras un error:** "No se pudo guardar" conserva el texto en pantalla y reintenta.

**Pantallas**

| Pantalla | Acción principal | Información visible siempre | Bajo demanda |
|---|---|---|---|
| Lectura | Llegar a una pieza | Esquema, texto de la pieza, búsqueda, estado de guardado, modo | Historial de preguntas, gasto |
| Edición | Escribir | Esquema, texto editable, barra de formato (negrita, cursiva, lista, cita, resaltar, enlazar, borrar pieza), "+ Pieza" bajo el esquema, título editable, estado de guardado | Selector de pieza |
| Contexto | Rellenar el contexto | Pestañas Contexto, CV, Oferta con su texto | — |
| Análisis | Entender los hallazgos | Lista de hallazgos con cita y botones útil o inútil | Detalle de la cita |
| Simulacro | Responder bajo cronómetro | Lectura con barra de pregunta fija, cronómetro y "Aquí está" | Historial plegable |

**Wireframes** (480 × 700 px, texto):

```
LECTURA (estado con datos)                      EDICIÓN
+--------------------------------------------+  +--------------------------------------------+
| [Buscar...........]  Guardado  [Editar]    |  | [Buscar...........]  Guardado  [Leer]      |
+--------------+-----------------------------+  +--------------+-----------------------------+
| Esquema      | B4 Decisión de la caché     |  | Esquema      | [N][K][Lista][Enlazar a...]  |
|  A1 Intro    | Elegí una caché porque...   |  |  A1 Intro    | B4 Decisión de la caché     |
| >B4 Caché    | (caché -> B7)               |  | >B4 Caché    | Elegí una caché porque|     |
|  B7 Métricas | ...                         |  |  B7 Métricas | ...                         |
+--------------+-----------------------------+  +--------------+-----------------------------+

SIMULACRO (barra de pregunta fija)
+------------------------------------------------------------+
| Pregunta 3/10: ¿Cómo garantizas que sea seguro?  [0:00,8]   |
|                                         [Aquí está (Espacio)]|
+--------------+---------------------------------------------+
| Esquema      | Texto de la pieza abierta                   |
+--------------+---------------------------------------------+

ESTADOS: Vacío: "Aún no hay guion. Empieza a escribir."
Cargando: esquema en gris con "Cargando guion..." · Error de guardado: banda roja "No se pudo guardar. Tu texto sigue aquí; reintentando en 4 s."
Sin resultado de búsqueda: "No hay piezas con «x»." · IA no disponible: botón Analizar desactivado con el motivo (apagada, techo, término sensible).
```

Zonas y datos: el esquema lo alimenta ScriptStore (piezas derivadas); la barra de pregunta, SimulacroSvc; "Guardado", ScriptStore; gasto, EventLog.

**Prototipo:** [prototype/index.html](prototype/index.html), HTML con datos falsos que permite recorrer el simulacro, usar el esquema, la búsqueda y los enlaces, y ver el cronómetro. Figma: el conector estaba sin autenticar y no se te propuso. El 2026-12-08 dijiste primero que no y después que sí; se conectó y se creó un archivo privado "Asistente de entrevistas - estilo visual" con una sola pantalla estática (Lectura, 480 × 700 px, tema claro) solo para valorar el estilo visual. La usabilidad se sigue probando en el prototipo HTML. Vanesa retocó la pantalla y la convirtió en estilo LCARS (Star Trek, ver `BRAND.md` sección 5). **Estilo aplicado al HTML el 2026-12-08:** tema oscuro único, colores de la pantalla de Figma, esquema en píldoras de colores que solo rotan, marco con codos y barras, y tipografías Oswald, Inter y JetBrains Mono incluidas en `prototype/fonts/` (licencia OFL, con sus textos). Debajo de la búsqueda y "Guardado" hay una segunda fila con Editar, Analizar y Simulacro (en ese orden) y "Apagar IA" a la derecha: a 480 px no caben todos en una sola línea. El marco superior e inferior usa las medidas exactas del Figma (codos, remate naranja junto al título, barras y bloques del pie alineados a la misma altura; el texto del pie alineado con los bloques). Comprobado con Playwright a 480 × 700 px: las tres fuentes cargan, 0 elementos fuera de la vista en lectura, en edición con el selector de enlaces abierto, en el simulacro (barra de pregunta con cronómetro) y en el informe de análisis (revisadas las capturas), sin errores de consola (salvo el 404 de `favicon.ico`). **No comprobado:** la banda de error de guardado y el estado de "Apagar IA" con el estilo nuevo, el contraste medido con una herramienta externa (calculado a mano en `BRAND.md`) y la lectura con un lector de pantalla. Comprobado el 2026-12-07 con Playwright a 480 × 700 px: carga sin errores propios (solo un 404 de `favicon.ico`), el esquema, la búsqueda y el enlace de concepto abren la pieza correcta, el simulacro avanza con la tecla Espacio y no hay desbordamiento horizontal. **Actualización 2026-12-08:** el prototipo ya permite crear, cambiar y quitar enlaces de concepto (Flujo 5) y conserva los cambios al recargar la página (usa el almacenamiento del navegador en lugar de `guion.md`; en la app real se guarda en el fichero; no hay botón de restablecer: los enlaces se quitan desde el propio enlace). Comprobado con Playwright a 480 × 700 px, servido por HTTP local: crear un enlace con el selector, que se guarde y siga tras recargar, cambiar el destino, quitarlo conservando el texto, enlace a pieza inexistente marcado como roto con mensaje, selección que cruza dos piezas rechazada y Esc que no cambia nada; sin errores de consola. Esa comprobación detectó un fallo que la del 2026-12-07 no vio: la cabecera se salía de la ventana a 480 px (Simulacro, Tema y Apagar IA); corregido, ahora 0 elementos fuera de la vista en lectura, edición y simulacro. No probado: selección con ratón real (se simuló por código) ni el reemplazo de un enlace existente (usa un cuadro de confirmación del navegador). Los tiempos de ese prototipo (1 ms) no son una medida del piloto: no hay red ni datos reales.

**Prueba de usabilidad** (se hará sobre el prototipo con tareas nuevas, sacadas del contexto y no ensayadas; el sesgo de ser la autora del guion se reduce con preguntas que no hayas visto):

| Tarea | Criterio | Resultado | Problema observado | Cambio |
|---|---|---|---|---|
| Encontrar la pieza que responde a 10 preguntas nuevas del simulacro | Media ≤ 1 s, ninguna > 2 s, 0 ayudas | Pendiente | — | — |
| Editar una frase y comprobar que se guardó | 0 vueltas a otra herramienta; "Guardado" visible | Pendiente | — | — |
| Crear un enlace de concepto desde una palabra (Flujo 5), cerrar el navegador y comprobar que sigue | Hecho en < 15 s, sin ayuda; el enlace sigue al reabrir | Pendiente | — | — |
| Ejecutar un análisis y marcar cada hallazgo | Hallazgos entendidos sin ayuda | Pendiente | — | — |

**Comprobaciones automáticas (Playwright):** se escriben una vez y se reutilizan como pruebas de aceptación.

| Comprobación | Umbral |
|---|---|
| Clic en un ítem del esquema hasta que la pieza es visible | ≤ 300 ms |
| Escribir en la búsqueda hasta ver resultados | ≤ 200 ms |
| Clic en un enlace de concepto hasta ver la pieza destino | ≤ 300 ms |
| Clics necesarios desde la pregunta hasta la pieza | ≤ 2 |
| Tamaño 480 × 700: nada cortado ni solapado | 0 elementos fuera de la vista |
| Solo teclado: llegar a una pieza y marcar "Aquí está" | Posible, con foco visible |
| Estados vacío, cargando, error y sin resultado | Se muestran con su texto |
| Modo lectura | El texto no es editable |

Playwright no mide si encuentras algo rápido ni si dudas: eso es la prueba con persona.

**Inventario de elementos de interfaz**

| Elemento | Dónde aparece | Estados | Qué dato muestra o acción dispara |
|---|---|---|---|
| Ítem del esquema | Lectura, Edición, Simulacro | normal, activo, sin resultado | Pieza (ID y título); abre la pieza |
| Barra de búsqueda | Todas las pantallas de guion | vacía, con texto, sin resultados | Texto; filtra y resalta |
| Resultado de búsqueda | Lectura, Edición | normal, activo | Pieza y fragmento |
| Texto de la pieza | Lectura, Simulacro | normal, vacío | Markdown de la pieza |
| Editor de texto | Edición | normal, guardando, error | Texto editable; guarda |
| Barra de formato | Edición | normal, desactivada | Negrita, lista, título, enlazar a pieza |
| Enlace de concepto | Texto de la pieza | normal, roto | Abre la pieza de destino; en Edición ofrece cambiar o quitar |
| Barra de formato | Edición | normal, botones inactivos sin selección | Aplica o quita negrita, cursiva, lista, cita, resaltado (R16) |
| Botón "+ Pieza" y título editable | Edición (bajo el esquema; encabezado de cada pieza) | normal, título vacío ("Sin título") | Crea una pieza debajo de la abierta; renombra (R15) |
| Selector de pieza | Edición (al pulsar Enlazar a pieza o Ctrl+K) | cerrado, abierto, sin resultados | Lista de piezas filtrable; elegir crea el enlace |
| Indicador de guardado | Cabecera | guardado, guardando, error | Estado de `guion.md` |
| Barra de pregunta | Simulacro | normal, última pregunta | Pregunta, cronómetro |
| Botón "Aquí está" | Simulacro | normal, ya marcado | Registra `found_marked` |
| Tarjeta de hallazgo | Análisis | normal, útil, inútil | Tipo, resumen, citas; marca el veredicto |
| Botón Analizar | Cabecera, Análisis | activo, en curso, desactivado (con motivo) | Lanza el análisis |
| Interruptor Apagar IA | Cabecera | activa, apagada | Kill-switch |
| Indicador de gasto | Cabecera | normal, aviso, bloqueado | Gasto del mes |
| Aviso de envío bloqueado | Análisis | visible, oculto | Términos sensibles y piezas |
| Nota rápida | Global (atajo) | cerrada, abierta | Añade una nota fechada |
| Pestañas de contexto | Contexto | Contexto, CV, Oferta | Texto editable de cada una |
