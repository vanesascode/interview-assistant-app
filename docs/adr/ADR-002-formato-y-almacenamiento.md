# ADR-002: Guion en Markdown sobre ficheros en disco, editado con TipTap

Fecha: 2026-12-07 · Estado: aceptada (Vanesa, 2026-12-07)

## Contexto

El guion (unos 160 KB, piezas con un ID corto de letra y número, por ejemplo `B4`; es solo un ejemplo del formato, no una pieza real) debe poder editarse con texto enriquecido y guardado automático, escribirse desde cero en la app (sin importación en esta fase), no perderse nunca (P5) y tener una sola fuente de verdad (P3). Los enlaces de concepto deben apuntar a piezas.

## Opciones consideradas

1. **Markdown en ficheros, con TipTap como editor:** un fichero `.md` por guion. Ventaja: es un formato abierto que ya usas, se lee y se copia a mano sin la app (copia de seguridad trivial), y encaja con las piezas con ID y los enlaces internos (`[texto](#B4)`). Coste: el paso Markdown a editor y vuelta puede perder detalle (existe un paquete oficial `@tiptap/markdown`, pero un registro de cambios cita un fallo de líneas en blanco en ciclos de ida y vuelta), y está limitado a lo que Markdown puede expresar.
2. **JSON propio del editor en ficheros:** ventaja: sin pérdida al guardar. Coste: formato que solo lee la app; la copia de seguridad no se puede leer a mano; la importación necesita conversión.
3. **SQLite:** ventaja: búsqueda y transacciones. Coste: más piezas para un solo documento; copia de seguridad menos legible; innecesario con 160 KB.

## Decisión

Opción 1, con una condición: la primera historia de la construcción es una **prueba de ida y vuelta** (cargar un guion de prueba en Markdown con IDs y enlaces, guardar y comparar). Si hay pérdida visible, se pasa a la opción 2 guardando también una exportación a Markdown.

Estructura de los enlaces y las piezas: cada pieza es un encabezado con ID (por ejemplo `## B4 Título`, donde `B4` es un ID de ejemplo); un enlace de concepto es un enlace Markdown a `#B4`. La búsqueda y el esquema se calculan al abrir leyendo los encabezados (datos derivados, no se guardan).

## Consecuencias

- Positivas: copia de seguridad legible; importación de ficheros sencilla cuando llegue su fase; una sola fuente de verdad.
- Negativas o riesgos: posible pérdida en la ida y vuelta (mitigada con la prueba inicial y las copias fechadas); limitado a las capacidades de Markdown (títulos, negritas, listas, enlaces: suficiente para el alcance).

## Cuándo reabrirla

Si la prueba de ida y vuelta pierde formato que importa, o si aparece una necesidad que Markdown no cubre (tablas complejas, imágenes embebidas).
