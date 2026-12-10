# Plan actual: SP1 Spike del editor (ida y vuelta en Markdown)

Historia: SP1 (incidencia #1) · Estado: aprobado (Vanesa, 2026-12-10)

> Este fichero es temporal: se sobrescribe en cada historia. Las casillas `[x]` se marcan solo con la prueba pasada o con el "bien" de la usuaria.

**Qué se quiere saber:** ¿puede el editor (TipTap) guardar y recuperar el guion en Markdown, con IDs en los encabezados, enlaces `[texto](#ID)`, formato y resaltado `==texto==`, sin perder nada? Tiempo máximo: **2 h**. Si el resaltado obliga a un conversor propio y se alarga, se para y se cuenta.

**Dónde:** clon local, rama `spike/sp1`, carpeta `spikes/sp1-editor/`. El código del spike es desechable; se conserva el guion de ejemplo, la prueba y la decisión. El guion de ejemplo es ficticio: el guion real no entra al repo.

## Criterios de aceptación y cómo se comprueba cada uno

| Criterio | Cómo se comprueba | Hecho |
|---|---|---|
| A15 (ida y vuelta del guion de prueba, ver SPEC §6): las piezas, sus IDs, los enlaces y el formato (negrita, cursiva, lista, cita, `==resalta==`) sobreviven | Prueba automática: cargar, guardar y comparar con el original | [x] |
| Estabilidad (propio, `[Propuesta]`): una segunda vuelta no cambia nada | Prueba automática: dos vueltas seguidas dan el mismo resultado | [x] |
| Uso real (propio, `[Propuesta]`): editar una pieza a mano, guardar y recargar no pierde nada | Comprobación con Playwright y punto de control de la usuaria | [x] |
| Decisión registrada | Nota con tabla de lo que sobrevive y lo que no; ADR-002 confirmado o ADR nuevo con paso a JSON | [x] |

**Qué cuenta como pérdida:** cambia el contenido, un ID, un enlace o el formato. **No** cuenta (si luego es estable): normalizaciones sin cambio de significado, como `*` por `-` en listas o espacios al final de línea.

## Pasos

| # | Paso (pequeño y probable por sí solo) | Archivos y capa | Punto de control | Hecho |
|---|---|---|---|---|
| 1 | Guion de ejemplo ficticio de ~20 piezas (`## B4 Título`), con enlaces `#ID`, negrita, cursiva, lista, cita y resaltado | `spikes/sp1-editor/fixtures/guion-ejemplo.md` | sí: la usuaria lo abre y confirma que se parece a un guion suyo en estructura | [x] |
| 2 | Proyecto mínimo (Node, TypeScript, Vitest) con TipTap y su soporte de Markdown. Versiones y nombre del paquete confirmados en la documentación oficial al instalar | `spikes/sp1-editor/` (package.json, config) | no | [x] |
| 3 | Prueba de ida y vuelta: cargar el Markdown, volver a convertirlo y comparar; resaltado `==` con extensión propia si hace falta | `spikes/sp1-editor/src/`, `…/tests/roundtrip.test.ts` | no (la cubre la prueba) | [x] |
| 4 | Prueba de estabilidad (dos vueltas) y tabla de diferencias | mismo sitio | no | [x] |
| 5 | Comprobación real con Playwright (editar una pieza, guardar, recargar) | `spikes/sp1-editor/e2e/` | sí: la usuaria mira el resultado y dice "bien" o qué falla | [x] |
| 6 | Nota de resultado y decisión (ADR-002 confirmado, o ADR nuevo y JSON) | `docs/adr/` | sí: la usuaria aprueba la decisión | [x] |

## Decisiones que son tuyas

| Decisión | Opciones con pros y contras | Recomendación | Elegido |
|---|---|---|---|
| Qué soporte de Markdown usar con TipTap | **Paquete oficial de TipTap, si existe en la versión actual:** mantenido por el mismo equipo; puede no cubrir `==`. **Paquete de la comunidad:** más maduro en algunos casos; depende de un tercero. **Convertir yo mismo:** control total; más trabajo y más riesgo de fallos | El oficial si existe; si no, el de la comunidad. Se confirma en la documentación antes de instalar | Paquete oficial `@tiptap/markdown` 3.35.2 (existe y trae el resaltado `==`), 2026-12-10 |
| Si falla la ida y vuelta | **Pasar a JSON del editor (D2):** sin pérdida, pero ilegible a mano; +3 a 4 h. **Arreglar el conversor:** conserva Markdown; riesgo de fallos futuros | Decidir con los datos de la tabla; no antes | pendiente |

## Qué podría hacerlo más grande de lo que parece

- El resaltado `==texto==` y los enlaces `#ID` no son Markdown estándar: pueden requerir extensión propia (+1 a 2 h).
- Los IDs van en el texto del encabezado (`## B4 Título`): el editor podría reescribirlos o separar el ID del título.
- La versión actual de TipTap puede haber cambiado su API de Markdown respecto a lo que se documentaba antes: la confirmo antes de escribir código.
- Windows: rutas y finales de línea (CRLF frente a LF) pueden dar diferencias falsas en la comparación. Se normalizan solo los finales de línea y se anota.

## Registro

- 2026-12-10: commit `50c4540` del `BACKLOG.md` (hook de commit en H1). Plan redactado, pendiente de aprobación.
- 2026-12-10: la usuaria aprueba: Markdown se confirma, ADR-002 sin cambios. Paso 6 hecho.
- 2026-12-10: plan aprobado por Vanesa. Rama `spike/sp1`. Paso 1 hecho: guion de ejemplo (18 piezas, 7 enlaces válidos, 4 resaltados); punto de control: Vanesa aprueba el guion. Regla nueva: todo push va con una PR que ella revisa.
- 2026-12-10: pasos 2 a 4 hechos. Instalado (con permiso): `@tiptap/core`, `pm`, `starter-kit`, `markdown`, `extension-highlight` (3.35.2), `vitest` 5.1.2 y `jsdom` 31.0.1. El resaltado `==` y los enlaces `#ID` funcionan con el paquete oficial, sin conversor propio. Resultado: 15 pruebas en verde. El guion de ejemplo vuelve idéntico salvo el salto de línea final (se añade al guardar). Tres normalizaciones en casos límite, estables y sin pérdida de contenido: espacio final de un título vacío; `==[x](#B4)==` pasa a `[==x==](#B4)`; `*` y `_` sueltos salen escapados (`\*`, `\_`). Pendiente: paso 5 (navegador real) y paso 6 (decisión).
- 2026-12-10: paso 5 hecho en lo automático, pendiente del "bien" de la usuaria. Vite 8.4.2 y `@playwright/test` 1.65.2 (con el Chromium 1234 que ya había en el equipo, sin descargar otro). 4 pruebas de navegador real en verde: guardar sin tocar devuelve el guion idéntico; escribir en una pieza, guardar y recargar conserva todo; resaltado (`Ctrl+Mayús+H`) y negrita (`Ctrl+B`) a mano se guardan como `==` y `**`; un enlace `#ID` se ve y su pieza existe. Hallazgos: (1) el StarterKit de TipTap añade un párrafo vacío al final tras editar si la última pieza acaba en lista; con `trailingNode: false` el fichero queda limpio y estable. (2) Los enlaces salen con `target="_blank"`: en H2 hay que configurarlos para saltar dentro de la página; no verificado aún el comportamiento al hacer clic en modo lectura.
- 2026-12-10: paso 5 hecho: 6 pruebas de Playwright en verde (Chromium 1234 ya instalado) y la usuaria confirma "todo va bien" tras añadir barra de formato y estilo de cita. Paso 6: nota de resultado escrita como sección nueva de ADR-002 (propuesta: Markdown se confirma); pendiente de aprobación.
