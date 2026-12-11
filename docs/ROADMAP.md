# Roadmap: Asistente de entrevistas

Fecha: 2026-12-07 · Responsable: Vanesa · Estado: aprobado (Vanesa, 2026-12-07)
Reglas del proyecto: [CONSTITUTION.md](CONSTITUTION.md)

## Estado actual

- **Funcionalidad en curso:** F1, piloto del asistente de entrevistas
- **Fase:** Construcción en curso (desde 2026-12-10). SP1 hecho: Markdown con TipTap se confirma, ADR-002 sin cambios (PR #16). H1 construida el 2026-12-11 (esqueleto andante: servidor, interfaz, `check`, hook de commit, CI y README) y revisada con `review-code`; queda fusionar su PR. Antes, spec cerrada y revisada (2026-12-09): aprobados `SPEC.md` (con enlaces, formato y gestión de piezas), `BRAND.md` (estilo LCARS), prototipo, `ARCHITECTURE.md`, ADR-001, 002, 004 y 005, y ADR-003 como decisión provisional (se decide tras medir)
- **Siguiente paso:** fusionar la PR de H1 ([#2](https://github.com/vanesascode/interview-assistant-app/issues/2)) y comprobar que sus dos Actions pasan. Después, H2, leer el guion ([#3](https://github.com/vanesascode/interview-assistant-app/issues/3)): primero su plan en `docs/PLAN-ACTUAL.md` (se escribe y se aprueba antes de programar), y después la construcción, con la skill `build-implementation`. Orden de los sprints en `BACKLOG.md`.
- **Próxima puerta:** puerta 2 (Go / Revisar / Parar), 2027-01-11
- **Última actualización:** 2026-12-11

## Funcionalidades

Estados: `Idea` · `Discover` · `Brief` · `Spec` · `Backlog` · `Build` · `Piloto` · `Go` · `Revisar` · `Parar`.

| ID | Funcionalidad | Hipótesis o valor (una línea) | Depende de | Estado | Condición para empezar | Documentos |
|---|---|---|---|---|---|---|
| F1 | Editor, esquema clicable, búsqueda, contexto, revisión con IA y simulacro v1 (un guion, en español) | Tiempo para llegar a una sección de 2-4 s a ≤ 1 s y 0 idas al Doc | — | Build (SP1 y H1 hechas; H2 siguiente) | Spec, backlog y construcción del 2026-12-08 al 2026-12-31 | [DISCOVERY](DISCOVERY.md), [PILOT-BRIEF](PILOT-BRIEF.md) |
| F2 | Respuesta escrita en el chat (Wispr Flow) con feedback breve de la IA | Practicar respondiendo con feedback mejora las respuestas sin añadir ida al Doc | F1 (Go) | Idea | Go de F1 (ya decidido como siguiente paso) | — |
| F3 | Varias entrevistas a la vez y guion en dos idiomas | Preparar una segunda entrevista (por ejemplo ofertas fuera) en la misma app | F1 (Go) | Idea | Go de F1 y aparición de una segunda entrevista | — |
| F4 | Escucha en vivo con sugerencia automática de la pieza | Localizar la pieza sin teclear | F1 (Go) y resolver el audio | Idea | Búsqueda manual funcionando y pregunta de audio y consentimiento resuelta (Vanesa indica el 2026-12-07 que sí se puede; falta confirmar la norma o el consentimiento concreto, ver P7) | — |

## Siguiente funcionalidad en detalle

La siguiente tras F1 es F2. Va ahora porque Vanesa ya la fijó como el paso siguiente tras el Go y porque reutiliza el chat y el contexto del simulacro. Queda abierta una pregunta de Discover para F2: qué datos de la respuesta escrita recibe la IA (límite de P1 y P4 de la constitución).

## Descartado o aplazado

| Qué | Motivo | Condición para reabrir |
|---|---|---|
| Sincronización con Google Docs | Decisión: no se hará. Reintroduciría dos fuentes de verdad | Ninguna |
| IA que redacta respuestas nuevas en directo | Si se hiciera, sería un chat aparte de solo lectura. La entrevista evalúa entender, no leer | Cuando Vanesa decida que lo quiere |
| Importación de ficheros (guion antiguo, CV y oferta en `.md`, `.txt`, PDF o Word) | Decisión de Vanesa (2026-12-07): el guion nuevo se escribe en la app; el contexto se pega como texto | Al empezar la fase siguiente a F1 |
| Calidad de la IA medida con 5 contradicciones plantadas (H14, A10) y elección de modelo (ADR-003) | No cabe en las 44 h de construcción con margen; el brief dice que no bloquea el Go (2026-12-09) | En los días 1 a 4 del piloto, o antes si sobran horas al cerrar S3 |
| Colaboración o compartir con terceros | No pedido; choca con P6 | Si quiere que alguien revise el guion (cambiaría P6) |

## Registro de replanificación

| Fecha | Qué lo provocó | Qué cambió en el roadmap | Constitución respetada | Mejoras de proceso propuestas | Decisión |
|---|---|---|---|---|---|
| 2026-12-07 | Creación del roadmap y de la constitución (modo crear) | Se listan F1 a F4 a partir de Discover §5 y del brief §2 | — (aún no hay construcción que comprobar) | — | Aprobada por Vanesa (2026-12-07), junto con `CONSTITUTION.md` |
