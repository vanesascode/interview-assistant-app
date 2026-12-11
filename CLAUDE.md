# Asistente de entrevistas: guía para agentes

> Este fichero va en la raíz del repo para que Claude Code lo cargue al arrancar aquí. Si usas `AGENTS.md`, que apunte a este.

## Por dónde empezar

1. Lee [`docs/ROADMAP.md`](docs/ROADMAP.md), bloque "Estado actual": dice qué funcionalidad está en curso y qué skill toca ahora.
2. Lee [`docs/CONSTITUTION.md`](docs/CONSTITUTION.md): reglas que no se rompen (la IA no inventa experiencia ni toca el guion; no se envían datos internos de tu empresa; tope de coste).
3. Si no sabes en qué orden se usan las skills o qué crea cada una, lee `ai-engineering-skills/AGENT-PROCESS-GUIDE.md` en el espacio de trabajo local (`learning-2027/ai-engineering-skills/`, fuera de este repo).
4. Lee los documentos de la funcionalidad en curso, en `docs/`.

## Documentos vivos

**Desde 2026-12-09, los documentos vivos son los de este repo (`docs/`).** La copia de `learning-2027/docs/interview-assistant/` queda como histórico y no se edita. Todo cambio a un documento aprobado se hace aquí, en un commit con su fecha. La carpeta `archive/` no existe en el repo: el historial de git hace de archivo (ver los commits de cada fichero).

## Mapa de repos

| Repo | Ruta local | Qué contiene | Se relaciona con |
|---|---|---|---|
| `interview-assistant-app` (privado, `vanesascode/interview-assistant-app`) | `learning-2027/interview-assistant-app/` | Documentos en `docs/`; después, interfaz Vue y servidor local FastAPI (Python) | Llama por HTTPS a la API de IA de Anthropic; guarda en una carpeta de datos local, fuera del repo (`DATA_DIR`) |

## Dónde está cada cosa

| Qué | Dónde |
|---|---|
| Problema, alcance y métricas | [`docs/DISCOVERY.md`](docs/DISCOVERY.md) |
| Piloto y decisión Go/Revisar/Parar | [`docs/PILOT-BRIEF.md`](docs/PILOT-BRIEF.md) |
| Qué hace y cómo se conecta | [`docs/SPEC.md`](docs/SPEC.md), [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md), [`docs/BRAND.md`](docs/BRAND.md) con su [guía de estilo](docs/prototype/style-guide.html), [`docs/adr/`](docs/adr/) y [`docs/prototype/index.html`](docs/prototype/index.html) (aprobado 2026-12-09) |
| Historias y sprints | [`docs/BACKLOG.md`](docs/BACKLOG.md) y las incidencias del repo en GitHub (el tablero manda sobre el estado) |
| Skills | `learning-2027/ai-engineering-skills/` (fuera de este repo) |
| Guion de Vanesa | Lo crea ella en la app cuando esté lista, en la carpeta de datos (fuera del repo) |

## Reglas del agente

- No inventes requisitos: pregunta o anótalo como pregunta abierta.
- Todo el código en inglés (identificadores, rutas de API, claves JSON, mensajes de error, nombres de ficheros y de pruebas); conversación y documentos en español.
- No ejecutes `build-implementation` hasta que Vanesa lo pida expresamente. La spec, BRAND, el prototipo, la arquitectura, los ADR y el backlog están aprobados o en revisión según su cabecera, pero ella decide cuándo empezar.
- Versiones de los documentos: antes de modificar un documento aprobado, actualiza su fecha y `Sustituye a:` con el motivo, y haz un commit con un mensaje claro. No hay carpeta `archive/`: el historial de git es el archivo.
- No subas nunca al repo el guion, el CV, la oferta, `config.json` ni la lista de términos sensibles: viven en la carpeta de datos.
- No hagas commit ni push sin su aprobación (ver `build-implementation`). **Todo push va a una rama con una PR que ella revisa y fusiona.** Nunca push directo a `main` y nunca fusiones tú.
