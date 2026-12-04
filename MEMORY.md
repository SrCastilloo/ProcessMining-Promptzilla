# Memoria del proyecto

Última actualización: 2026-12-04.

## Contexto confirmado por el usuario

Se necesita un visor de process mining para analizar partidas de Promptzilla mediante grafos DFG. Los eventos del juego se almacenan como statements xAPI en un Learning Record Store (LRS).

El flujo solicitado es:

1. Ejecutar Promptzilla en local, realizar una partida y comprobar la llegada de sus eventos al LRS.
2. Crear un backend Python que consulte `GET /statements` del LRS, identifique las partidas, ordene sus eventos y prepare trazas para PM4Py.
3. Crear una página sencilla con selección de grupo, fecha y hora inicial y final, y umbral de frecuencia.
4. Generar el DFG con PM4Py y devolver un SVG al frontend. Ocultar las transiciones inferiores al umbral y conservar los recuentos de las restantes.

Las credenciales deben permanecer en el backend. El usuario todavía no tiene acceso al repositorio del juego y avisará cuando esté disponible. La petición actual consiste en preparar los Markdown y explicar las fases de desarrollo; no implementar todavía la aplicación.

## Estado observado

- Repositorio de trabajo: `SrCastilloo/ProcessMining-Promptzilla`, en `/workspace/ProcessMining-Promptzilla`.
- Antes de crear esta documentación estaba vacío: sin archivos, commits ni objetos Git; rama local `work` sin commit inicial.
- En el onboarding, las consultas Git de lectura funcionaron y el remoto no anunció referencias, incluida `main`. Esto no demuestra acceso al repositorio del juego.
- El borrador de configuración cloud se guardó con el repositorio vacío y referencia `HEAD`. No se ha verificado su publicación ni la restauración en una tarea nueva.
- No había manifiestos, lockfiles, scripts, tests ni instrucciones de arranque. No se instalaron dependencias de aplicación ni se ejecutaron partidas.
- En esta tarea se crean únicamente `README.md`, `AGENTS.md`, `MEMORY.md`, `TODO.md` y `PLAN.md`.

## Requisitos y propuestas

Confirmado: backend Python, PM4Py, entrada xAPI desde LRS, frontend sencillo, filtros y salida SVG.

Propuesto, todavía no decidido:

- FastAPI para el backend y HTML/CSS/JavaScript para el frontend inicial.
- Umbral entero de frecuencia absoluta de transiciones; una arista se muestra cuando su peso es mayor o igual al umbral.
- Separar cliente LRS, normalización de eventos, construcción de trazas, descubrimiento/renderizado DFG y API.
- Normalizar fechas internamente a UTC y mostrar explícitamente la zona horaria en la interfaz.

No se han elegido versiones de Python o bibliotecas ni se ha creado un entorno de dependencias del proyecto.

## Información pendiente

- URL, rama e instrucciones del repositorio de Promptzilla; runtime, servicios y configuración para ejecutarlo.
- Proveedor y URL base del LRS, versión xAPI, autenticación, permisos de lectura y configuración segura disponible.
- Una muestra anonimizada de statements que cubra inicio, acciones y fin de una misma partida.
- Campo fiable para identificar partida, grupo y actividad; relación entre jugador y grupo y disponibilidad del catálogo de grupos.
- Semántica temporal: partidas iniciadas en el intervalo, partidas completas dentro de él, partidas que se solapan o eventos dentro de él.
- Tratamiento de partidas incompletas, eventos técnicos, datos inválidos, statements anulados y empates temporales.
- Confirmación del umbral y de cómo mostrar nodos aislados y marcadores de inicio/fin.

## Cómo retomar

Leer `AGENTS.md`, revisar `TODO.md` y empezar por el hito 1 de `PLAN.md` cuando llegue el acceso. Registrar evidencia real y decisiones a medida que se resuelvan. No pedir secretos en el chat: usar la configuración segura del entorno.
