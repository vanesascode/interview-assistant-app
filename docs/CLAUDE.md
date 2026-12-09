# Asistente de entrevistas: guía para agentes

> Cuando exista el repo de la app, mueve este fichero (o crea otro igual) a la raíz de la carpeta que contenga los repos. Si usas `AGENTS.md`, que apunte a este.

## Por dónde empezar

1. Lee [`ROADMAP.md`](ROADMAP.md), bloque "Estado actual": dice qué funcionalidad está en curso y qué skill toca ahora.
2. Lee [`CONSTITUTION.md`](CONSTITUTION.md): reglas que no se rompen (la IA no inventa experiencia ni toca el guion; no se envían datos internos de tu empresa; tope de coste).
3. Si no sabes en qué orden se usan las skills o qué crea cada una, lee [`../../skills/PROCESS.md`](../../skills/PROCESS.md).
4. Lee los documentos de la funcionalidad en curso, en esta misma carpeta.

## Mapa de repos

Todavía no hay código. `ARCHITECTURE.md` propone un solo repo (interfaz en TypeScript y servidor local en Python). La ruta está pendiente de tu respuesta a Q1 de `SPEC.md`.

| Repo | Ruta local | Qué contiene | Se relaciona con |
|---|---|---|---|
| `interview-assistant-app` (propuesta, no creado) | `learning-2027/interview-assistant-app/` `[Propuesta]` | Interfaz Vue y servidor local FastAPI (Python) | Llama por HTTPS a la API de IA de Anthropic; guarda en una carpeta de datos local, fuera del repo |

## Dónde está cada cosa

| Qué | Dónde |
|---|---|
| Problema, alcance y métricas | [`DISCOVERY.md`](DISCOVERY.md) |
| Piloto y decisión Go/Revisar/Parar | [`PILOT-BRIEF.md`](PILOT-BRIEF.md) |
| Qué hace y cómo se conecta | [`SPEC.md`](SPEC.md), [`ARCHITECTURE.md`](ARCHITECTURE.md), [`BRAND.md`](BRAND.md) con su [guía de estilo](prototype/style-guide.html), [`adr/`](adr/) y [`prototype/index.html`](prototype/index.html) (aprobado 2026-12-09) |
| Historias y sprints | `BACKLOG.md` (aún no creado) |
| Skills | [`../../skills`](../../skills) |
| Guion de Vanesa | Lo crea ella en la app cuando esté lista. 

## Reglas del agente

- No inventes requisitos: pregunta o anótalo como pregunta abierta.
- No ejecutes `plan-backlog` ni `build-implementation` hasta que Vanesa lo pida expresamente. La spec y BRAND (2026-12-09), el prototipo (2026-12-09), la arquitectura y los ADR están aprobados, pero ella decide cuándo empezar.
- Versiones de la spec: antes de modificar un `SPEC.md` o `ARCHITECTURE.md` aprobado (por un delta o al rehacerlos), copia el vigente a `archive/SPEC-AAAA-MM-DD.md` (fecha de su aprobación) y después actualiza el de la raíz con la nueva fecha y `Sustituye a:`. Nunca edites ni uses `archive/` para decidir. Detalle en `specify-functional-architecture`.
- No hagas commit ni push sin su aprobación (ver `build-implementation`).
