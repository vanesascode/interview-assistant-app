# Plan actual: H1 Esqueleto andante

Historia: H1 (incidencia #2) · Tamaño: 3 h · Estado: **aprobado (Vanesa, 2026-12-10)**

> Este fichero es temporal: se sobrescribe en cada historia (el del SP1 queda en el historial de git). Las casillas `[x]` se marcan solo con la prueba pasada o con el "bien" de la usuaria. No se escribe código hasta que se apruebe.

**Qué se quiere:** que la usuaria arranque la app con un comando y vea una pantalla vacía en su navegador, y que las comprobaciones, el hook de commit y la Action del estado del proceso funcionen desde el primer día, antes de construir nada encima.

**Dónde:** clon local, rama `historia/h1-esqueleto`. Estructura nueva en la raíz del repo: `server/` (Python con `uv`, FastAPI) y `web/` (Vue con Vite, TypeScript), más `scripts/`, `.githooks/` y `.github/workflows/`. El código del spike (`spikes/`) no se reutiliza.

## Criterios de aceptación y cómo se comprueba cada uno

Todos son propios (`[Propuesta]`, del backlog): H1 no tiene criterios `A#` de la spec.

| Criterio | Cómo se comprueba | Hecho |
|---|---|---|
| El servidor arranca en `127.0.0.1` y `GET /api/health` responde | Prueba de servidor (pytest) y arranque a mano | [x] |
| Sin `DATA_DIR` el servidor no arranca y lo dice claramente | Prueba de servidor: sin la variable, sale con error y mensaje | [x] |
| Un comando arranca el servidor y sirve la interfaz: pantalla vacía en el navegador | Prueba de interfaz (Vitest) y punto de control de la usuaria | [x] |
| `check` (ruff, pyright, ESLint, Prettier, Vitest, pytest) pasa | Se ejecuta y la salida va al informe | [x] |
| El hook de commit ejecuta `check` y **bloquea** ficheros sensibles y el marcador `REVIEW CLAUDE` | Commits de prueba con cada caso: los rechaza; y uno limpio: lo acepta | [x] |
| La Action "Estado del proceso" (ya instalada en `main`, PR #17) falla una PR que toca el plan o el backlog sin actualizar el roadmap | Se ve en la PR de esta historia: con el roadmap actualizado debe pasar | [x] |
| Una CI en GitHub ejecuta `check` en cada PR | Se ve en la PR de esta historia: tick verde con el mismo comando que el hook | [x] |
| Una prueba de servidor y una de interfaz | Existen y pasan dentro de `check` | [x] |

## Pasos

| # | Paso (pequeño y probable por sí solo) | Archivos y capa | Punto de control | Hecho |
|---|---|---|---|---|
| 1 | Servidor mínimo: proyecto `uv`, FastAPI con `/api/health`, escucha solo en 127.0.0.1, lee `DATA_DIR` y se niega a arrancar sin ella. Prueba | `server/` | no | [x] |
| 2 | Interfaz mínima: Vue y Vite con una pantalla vacía que llama a `/api/health`. Un comando arranca ambos. Prueba de interfaz | `web/`, `scripts/` | **sí:** la usuaria arranca la app y confirma la pantalla | [x] |
| 3 | `check`: un comando que ejecuta ruff, pyright, pytest, ESLint, Prettier y Vitest | `scripts/`, config de cada herramienta | no | [x] |
| 4 | Hook de commit versionado: ejecuta `check` y bloquea los ficheros sensibles y `REVIEW CLAUDE`. Se activa con `git config core.hooksPath .githooks`. Pruebas con commits de ejemplo | `.githooks/`, `scripts/` | **sí:** la usuaria ve un commit rechazado con su mensaje | [x] |
| 5 | CI de `check`: un workflow corto que instala Python, `uv` y Node y llama al mismo comando `check`; actualización de `ARCHITECTURE.md` (fila "Integración continua"). La Action "Estado del proceso" ya está instalada (PR #17) | `.github/workflows/check.yml`, `docs/ARCHITECTURE.md` | no (se comprueba en la PR) | [ ] |
| 6 | README: cómo instalar, arrancar, ejecutar `check` y activar el hook | `README.md` | no | [x] |

## Decisiones que son tuyas

| Decisión | Opciones con pros y contras | Recomendación | Elegido |
|---|---|---|---|
| Qué ficheros bloquea el hook | **Lista de nombres** (`config.json`, ficheros `guion*`, `cv*`, `oferta*` y la lista de términos): sencillo y predecible; puede dar falsos positivos. **Solo la carpeta de datos**: casi nada que bloquear porque `DATA_DIR` ya está fuera del repo; deja pasar copias sueltas | Lista de nombres, **con una excepción por ruta para los ejemplos ficticios** (`spikes/**/fixtures/`, que ya se llama `guion-ejemplo.md`) y la de los tests futuros | **Elegido por la usuaria (2026-12-10):** lista de nombres con excepción por ruta |
| Action: qué se instala | **Solo "Estado del proceso":** mínimo, resuelve el problema de hoy. **Esa y una CI que ejecute `check` en cada PR:** red de seguridad si se salta el hook; más mantenimiento (versiones de Node y Python en el servidor de GitHub). **Ninguna:** coherente con ARCHITECTURE, pero el roadmap volvería a quedarse atrás | Solo "Estado del proceso" ahora; la CI de `check` se reconsidera al acabar el sprint 1, que es cuando ARCHITECTURE decía que se reconsideraría | **Elegido por la usuaria (2026-12-10):** Estado del proceso (ya instalada) + CI de `check` dentro de H1, tras el hook |
| Versión de Node | **24 LTS (instalada: 24.19.0):** funciona hoy, sin instalar nada. **26 LTS:** las fuentes de ARCHITECTURE se contradecían | 24, con los datos de la fuente oficial (ver Registro) | **Elegido por la usuaria (2026-12-10):** Node 24 |

**Instalaciones que necesitaré (pido permiso al llegar a cada una, con el comando exacto):** dependencias de Python con `uv` (FastAPI, uvicorn, ruff, pyright, pytest, httpx) y de la interfaz con `npm` (Vue, Vite, TypeScript, ESLint, Prettier, Vitest y sus complementos de Vue). Versiones confirmadas con `uv` y `npm view` al instalar, no de memoria.

## Qué podría hacerlo más grande de lo que parece

- **Entorno Windows:** rutas, `core.hooksPath` y finales de línea (el repo ya avisa de CRLF). Se fuerza LF en scripts y hooks con `.gitattributes`. Es el motivo de esta historia.
- **Las dos pilas a la vez:** Python y Node tienen cada una su configuración de lint y tipos; `check` las junta. Si se alarga, se corta primero lo menos esencial (Prettier del servidor no existe; solo ruff).
- **Tipos de la interfaz generados desde OpenAPI:** ARCHITECTURE dice que `check` falla si están desactualizados. **Se deja fuera de H1** (con `/api/health` no hay contrato que valga la pena) y se añade con el primer endpoint real. Lo anoto para no olvidarlo.
- **Las Actions no se pueden probar en local:** solo se ven en la PR. La lógica de "Estado del proceso" ya se probó en un repo temporal y pasó en la PR #17. La CI de `check` se ejecuta en Linux y tú desarrollas en Windows: puede fallar por mayúsculas en nombres, finales de línea o rutas, y puede costar una hora la primera vez.
- **Pruebas que dependen del navegador** quedan fuera: el spike ya probó Playwright; en H1 la interfaz se prueba con Vitest.

## Tras la fusión

> Siempre es el último bloque del plan. No se marca al cerrar la historia, sino cuando la PR se fusiona. Si al empezar la historia siguiente sigue sin marcar, se comprueba la PR en GitHub antes de sobrescribir este fichero.

- [x] PR fusionada: [#18](https://github.com/vanesascode/interview-assistant-app/pull/18), el 2026-12-11. Comprobado en GitHub (fusionada; sus tres comprobaciones, `check`, `estado` y GitGuardian, en verde).
- [x] Estado corregido tras la fusión: "Estado actual" de `ROADMAP.md` y estado de H1 en `BACKLOG.md` (2026-12-12).

## Registro

- 2026-12-10: plan escrito. El SP1 está fusionado (PR #16). Pendiente de aprobación. Se añadió a los criterios de H1 la Action del estado del proceso (decisión de la usuaria, 2026-12-10).
- 2026-12-10: decisión 1 (ficheros que bloquea el hook): lista de nombres con excepción por ruta para los ejemplos ficticios. El bloqueo de `REVIEW CLAUDE` queda igual.
- 2026-12-10: decisión 2 (Actions): se mantiene "Estado del proceso" y se añade una CI de `check` dentro de H1, tras el hook. El permiso `workflow` del acceso a GitHub ya está comprobado (la PR #17 se subió sin problema).
- 2026-12-10: decisión 3 (Node): 24. Comprobado en el calendario oficial de Node: 24 está en LTS de mantenimiento desde 2026-10-20 y tiene soporte hasta 2028-04-30; 26 es la LTS activa (desde 2026-10-28, soporte hasta 2029-04-30). La nota de ARCHITECTURE sobre fuentes contradictorias queda resuelta. Subir a 26 más adelante es un cambio de configuración y de la CI.
- 2026-12-10: plan aprobado por la usuaria. Empieza el paso 1.
- 2026-12-10: paso 1 hecho. Instalado con permiso en `server/`: fastapi 0.166.0, uvicorn 0.56.0, pytest 9.2.0, httpx 0.29.0, ruff 0.17.6, pyright 1.1.414 (versiones comprobadas en PyPI), Python 3.13. 5 pruebas en verde, ruff y pyright limpios. Comprobado a mano: sin `DATA_DIR` y con una ruta inexistente el servidor sale con error y mensaje claro; con una carpeta válida arranca solo en 127.0.0.1:8000 y `/api/health` responde 200. `uv init` puso nombre y correo en `pyproject.toml`: quitados. Añadido `.gitignore` en la raíz. Aviso pendiente: el cliente de pruebas de Starlette marca `httpx` como obsoleto y sugiere `httpx2`; no se cambia sin permiso.
- 2026-12-10: carpeta de datos creada fuera del repo, en `learning-2027/interview-assistant-data` (elegida por la usuaria). La variable de usuario de Windows que se creó primero se eliminó a petición de la usuaria: `DATA_DIR` va en `server/.env` (convención de FastAPI, leída con `pydantic-settings` 2.16.4 y `python-dotenv` 1.2.4, instalados con permiso). `server/.env` está en el `.gitignore`; `server/.env.example` (sin valores) se sube. Una variable de entorno real gana al `.env`, así que la clave de la IA puede seguir siendo variable de entorno (decisión pendiente para cuando llegue). Comprobado: con `.env` arranca y `/api/health` da 200; sin `.env` ni variable sale con error y mensaje. 8 pruebas, ruff y pyright limpios.
- 2026-12-10: endpoint renombrado a `/api/health` (respuesta `{"status": "ok"}`) y todo el código del servidor en inglés; regla anotada en ARCHITECTURE, `CLAUDE.md` y las skills.
- 2026-12-10: paso 2 construido, **pendiente del punto de control de la usuaria**. `web/` con Vue 3.5.47, Vite 8.4.2, TypeScript 6.0.3 (no la 7.0.2: `typescript-eslint` admite `<6.1.0`), ESLint 10.16.0, Prettier 3.10.2 y Vitest 5.1.2, versiones exactas comprobadas con `npm view`. `npm run dev` en la raíz arranca servidor e interfaz (`scripts/dev.mjs`). Interfaz verificada contra un servidor real a través del proxy de Vite: muestra "Servidor conectado". 2 pruebas de Vitest, lint, Prettier y build en verde.
- 2026-12-10: `npm audit` avisa de 5 vulnerabilidades moderadas, todas de desarrollo (`@vue/test-utils` → `js-beautify` → `glob`/`minimatch`); no llegan a la app. El arreglo propuesto degradaría `@vue/test-utils`; no se aplica. Se revisa cuando salga una versión corregida.
- 2026-12-10: las reglas de maquetación de `eslint-plugin-vue` que chocan con Prettier se desactivan en `eslint.config.js` (Prettier manda sobre el formato).
- 2026-12-10: la usuaria arrancó la app con `npm run dev` y confirmó que la pantalla funciona. Paso 2 hecho.
- 2026-12-10: paso 3 hecho. `npm run check` (raíz) ejecuta 8 comprobaciones: ruff (lint y formato), pyright, pytest, ESLint, Prettier, tipos y build de la interfaz, Vitest. Sigue aunque una falle y lista todas al final; sale con error 1 si falla alguna. Comprobado: con un fichero malo a propósito fallan 3 y sale 1; al quitarlo, las 8 pasan. No se instaló nada.
- 2026-12-10: paso 4 construido, **pendiente del punto de control de la usuaria**. `.githooks/pre-commit` ejecuta `scripts/guard-commit.mjs` (bloqueos) y luego `scripts/check.mjs`. Bloquea por nombre (sin mayúsculas ni acentos): `config.json`, `guion*`, `cv*`, `oferta*`, `terminos*`, `sensitive*`, `.env` y `.env.*` salvo `.env.example` (esto último lo añadí yo: es el secreto más probable de subir por error). Excepción por ruta: `spikes/*/fixtures/`, `server/tests/fixtures/`, `web/tests/fixtures/`. Bloquea `REVIEW CLAUDE` solo en líneas añadidas y fuera de `docs/`. `check` incluye ahora 5 pruebas del guardián (9 comprobaciones). Probado en un repo temporal con commits reales: guion rechazado (0 commits), marcador rechazado con fichero y línea, ejemplo en `fixtures/` aceptado, `.env` rechazado y `.env.example` aceptado. Añadido `.gitattributes` para forzar finales de línea LF en `.githooks` y `*.mjs`. El hook aún no está activado en el clon de la usuaria.
- 2026-12-10: la usuaria activó el hook (`git config core.hooksPath .githooks`), intentó un commit con un fichero `guion` y el hook lo bloqueó. Paso 4 hecho. Queda por ver el commit limpio aceptado, que se verá con el commit real de la PR.
- 2026-12-10: paso 5 escrito, **falta verlo en verde en la PR** (las Actions no se prueban en local). `.github/workflows/check.yml`: `actions/checkout@v7`, `astral-sh/setup-uv@v10.4.2` (esta Action no publica etiqueta de versión mayor, por eso la completa), `actions/setup-node@v7` con Node 24; instala con `uv sync --frozen` y `npm ci` (usan `uv.lock` y `package-lock.json`, que hay que subir) y ejecuta `npm run check`. Versiones comprobadas en la API de GitHub. Revisado a mano lo que suele romper en Linux (mayúsculas en imports, rutas, shell): sin hallazgos. Fila "Integración continua" de ARCHITECTURE actualizada.
- 2026-12-10: paso 6 hecho. `README.md` reescrito a partir de lo que la usuaria ya había anotado (`npm run dev`, `npm run check`): requisitos, primera instalación, carpeta de datos y `.env`, arranque, `check`, hook y mapa de carpetas. Probado desde cero en una carpeta temporal con sus pasos (`uv sync`, `npm ci`, `npm run check`): 9 de 9 en verde. En esa prueba falló una vez por no copiar `server/README.md` (vacío, pero `pyproject.toml` lo referencia): **ese fichero debe ir en el commit**. Criterios de H1 por cumplir: solo los dos que se ven en la PR (Action "Estado del proceso" y CI de `check`).
- 2026-12-10: revisión con `review-code` (revisor independiente, 8 hallazgos, ninguno HIGH; informe en `docs/review/h1-review-code.md`). La usuaria decide uno a uno. #1 (saltos de línea): `.gitattributes` fuerza LF en todo el repo (`* text=auto eol=lf`). #2 (guardián): el nombre se mira entero y también las carpetas; palabras `guion`, `cv`, `oferta`, `offer`, `resume`, `curriculum`, `terminos`, `sensitive`, `secret(s)`, `credential(s)`; claves `.pem`, `.key`, `.p12`, `.pfx` e `id_rsa`. Sin falsos positivos sobre los 69 ficheros actuales del repo.
- 2026-12-10: revisión, #3 (etiqueta): la excepción pasa de "todo `docs/` y los ficheros del hook" a "cualquier `.md`" (hace falta fuera de `docs/` porque el README habla de la etiqueta; el código nunca puede llevarla). El guardián construye la etiqueta con dos palabras, así su propio fichero no la contiene y no necesita excepción (en vez de ignorar su línea, como se había elegido: mismo efecto, más simple).
- 2026-12-10: revisión, #4 (rutas con espacios o acentos): el guardián pide a Git las rutas sin escapar, quita el tabulador final y no confunde una línea añadida `+++ ` con una cabecera; probado con Git real (ruta con espacios y ñ) y con 7 pruebas. #5 (`dev`): sale con el código del proceso que cae (sin DATA_DIR: 1; Ctrl+C: 0) y ya no imprime el aviso DEP0190; probado con y sin `DATA_DIR`.
- 2026-12-10: revisión, #6: la prueba de 127.0.0.1 ahora llama a `main()` con `uvicorn.run` simulado y comprueba el `host`; verificado que falla si se cambia a `0.0.0.0`. #7: descripción del paquete en inglés; quitados los comentarios que solo describían lo que hace el código, dejados los que explican un porqué.
- 2026-12-10: revisión, #8 (permiso de ejecución del hook y `check` sobre el disco, no sobre lo preparado): decidido no hacer nada; limitación conocida. Marcadores retirados; `npm run check` pasa (9/9). La decisión de cada hallazgo está en `docs/review/h1-review-code.md`.
- 2026-12-10: revisión crítica hecha (`docs/review/h1-critica.md`; antes me la había saltado y solo había pasado la segunda opinión). Encontré dos fallos míos y los arreglé: `DATA_DIR` relativa (cambiaba según desde dónde se arrancara) y un fichero tomado por "carpeta que no existe"; 2 pruebas nuevas (10 en el servidor). El `.env` con comillas rompe las rutas de Windows: `.env.example` y README lo dicen. Anotado sin arreglar: el puerto 8000 está en `config.py` y en el proxy de Vite.
- 2026-12-11: el puerto 8000 ya no está duplicado: host y puerto viven solo en `server-address.json` (raíz), que leen `config.py` y `web/vite.config.ts`. Verificado con el puerto en 8123 (servidor y proxy lo siguieron) y vuelto a 8000; `npm run check` 9/9.
- 2026-12-11: estado cerrado en los documentos. BACKLOG: SP1 "hecha (PR #16)" (estaba en "pendiente"), H1 "hecha al fusionar su PR". ROADMAP: "Estado actual" con H1 construida y revisada, siguiente paso fusionar su PR y luego H2 (#3); última actualización 2026-12-11; fila F1 en "Build (SP1 y H1 hechas; H2 siguiente)". Con esto la Action "Estado del proceso" debería pasar en la PR.
- 2026-12-12: se añade el bloque "Tras la fusión" (plantilla nueva de las skills). Comprobado en GitHub: la PR #18 está fusionada (2026-12-11) y sus tres comprobaciones pasaron; se marcan los dos criterios de las Actions. Estado corregido en ROADMAP ("Estado actual" ya no dice que falta fusionar) y BACKLOG (H1 "hecha (PR #18)").
