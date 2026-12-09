# Constitución: Asistente de entrevistas

Fecha: 2026-12-07 · Responsable: Vanesa · Estado: aprobado (Vanesa, 2026-12-07)

## Propósito

Una app personal para que Vanesa edite, practique y consulte su guion de entrevista en un solo sitio, y llegue a la pieza correcta en ≤ 1 s. Sirve para el ascenso interno a AI Engineer / Architect / FDE y para futuras ofertas.

## Principios no negociables

| # | Principio | Origen | Cómo se comprueba | Quién lo vigila |
|---|---|---|---|---|
| P1 | La IA nunca afirma ni sugiere decir algo que no esté respaldado por el CV o el guion; lo no verificado se marca (`[INVENTED]`, `[CONFIRM]`) y cada sugerencia cita su fuente | `DISCOVERY.md` §4 y tolerancia a errores; `PILOT-BRIEF.md` §4 | Regla dura de calidad de la IA: 0 sugerencias sin respaldo en el conjunto cerrado de evaluación; kill-switch a las 2 afirmaciones no respaldadas | Vanesa |
| P2 | La IA nunca modifica el guion; en modo entrevista el guion es solo lectura | `DISCOVERY.md` §4 | Revisión de la spec (ningún camino de escritura de la IA al guion) y comprobación en las pruebas de aceptación | Vanesa |
| P3 | Una sola fuente de verdad: el guion vive y se edita en la app. Sin sincronización con Google Docs ni importación del guion antiguo: Vanesa escribe uno nuevo en la app | `DISCOVERY.md` §5 ("decisión: no se hará") | Ninguna función de sincronización en la spec; idas al Doc = 0 en el piloto | Vanesa |
| P4 | Los datos internos de la empresa de Vanesa no se envían a servicios externos de IA | `DISCOVERY.md` §9; kill-switch de `PILOT-BRIEF.md` §4 | Revisar el guion antes de enviarlo a la IA; si sale un dato interno, se activa el kill-switch | Vanesa |
| P5 | No se pierde texto editado: guardado automático y copia de seguridad del guion | Kill-switch de `PILOT-BRIEF.md` §4 y riesgos §7 | Prueba de guardado automático y copia fechada del guion antes del piloto | Vanesa |
| P6 | Uso personal de un solo usuario; nada se comparte con terceros. La app va en ventana aparte, nunca compartida en pantalla | `DISCOVERY.md` §4 y §5 | Spec sin cuentas ni compartición; revisión de la spec | Vanesa |
| P7 | No se transcribe el audio de nadie mientras no se resuelvan las normas del proceso y la protección de datos | `DISCOVERY.md` §8 y §9 | La spec no incluye captura de audio; pregunta abierta sigue visible | Vanesa |

## Límites de coste, privacidad y seguridad

| Límite | Valor | Origen |
|---|---|---|
| Coste mensual de IA | Techo 10 €, objetivo 5 € | [Verificado] (`PILOT-BRIEF.md` §5) |
| Datos que pueden ir a la IA | Guion, CV, oferta y contexto de la entrevista. No datos internos de la empresa de Vanesa | [Verificado] (`DISCOVERY.md` §9) |
| Idioma por ahora | Español (entrevista de ascenso en trabajo actual) | [Verificado] (`DISCOVERY.md` §4) |

## Restricciones heredadas

Ninguna decidida: el stack, el almacenamiento y los repos se deciden en `specify-functional-architecture`.

## Cómo se cambia

Un principio solo cambia con tu aprobación y una fila en el registro de replanificación de [`ROADMAP.md`](ROADMAP.md). Tras cada puerta 2, `plan-project-roadmap` comprueba cada principio con evidencia.
