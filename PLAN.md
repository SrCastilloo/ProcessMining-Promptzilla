# Plan de desarrollo y decisiones pendientes

## Resultado esperado

Un usuario selecciona grupo, intervalo temporal y umbral; el navegador solicita al backend un DFG en SVG construido a partir de las partidas seleccionadas. Las aristas visibles muestran sus frecuencias originales.

Flujo previsto:

```text
Promptzilla → statements xAPI → LRS
                                ↓ GET /statements
Frontend → Backend Python → normalización → trazas por partida
               ↑                                  ↓
               └──────── SVG ← renderizado ← DFG PM4Py
```

No se inicia la implementación en esta tarea. El primer paso depende del acceso al juego y al LRS; el diseño definitivo depende del esquema real de sus eventos.

## 1. Ejecutar Promptzilla y observar una partida

Inspeccionar el repositorio del juego, seguir su instalación y configurar el envío al LRS. Jugar una partida identificable y recuperar sus statements para contrastar acciones, identificadores y tiempos. La instrumentación existente determinará qué se puede analizar.

**Evidencia de finalización:** juego funcional y eventos de la partida consultables en el LRS. Conservar solo una muestra anonimizada para desarrollo y documentar los comandos de arranque verificados.

## 2. Definir el contrato de datos

Resolver estas cuestiones con los eventos reales antes de fijar la transformación:

| Tema | Decisión que falta |
| --- | --- |
| Partida/caso | Comprobar si `context.registration`, una extensión u otro identificador representa una partida. No usar únicamente el jugador. |
| Actividad | Elegir verbo, objeto o combinación según su significado; mantener una clave estable y una etiqueta legible. |
| Grupo | Localizar el campo o relación que identifica el grupo y la fuente de opciones para el selector. |
| Tiempo | Determinar el tiempo de la acción y cómo resolver ausencia, zona horaria y empates. `timestamp` y `stored` tienen significados distintos. |
| Intervalo | Elegir si selecciona partidas iniciadas, contenidas, solapadas o eventos; concretar inclusividad de los extremos. |
| Calidad | Definir deduplicación, anulaciones, eventos técnicos, inválidos y partidas sin cierre. |
| Frecuencia | Confirmar ocurrencias absolutas de cada transición frente a número de partidas que la contienen. |

Los filtros `since`/`until` de consulta xAPI pueden basarse en el almacenamiento del statement, según la versión del protocolo; no equivalen automáticamente al intervalo de juego solicitado. Debe comprobarse la versión y recuperar los eventos necesarios para construir las trazas correctas. Si se seleccionan partidas completas, una consulta temporal estrecha puede omitir parte de sus eventos.

Eliminar eventos intermedios puede crear una adyacencia que no existía en el juego. Cualquier selección de actividades o recorte de trazas debe definir su efecto y estar probado.

**Evidencia de finalización:** mapeo xAPI → evento normalizado, reglas de selección y ejemplos con resultados esperados documentados.

## 3. Implementar consulta y backend Python

Propuesta inicial: FastAPI y un cliente HTTP. Separar configuración, cliente LRS, transformación, análisis y endpoints. Elegir y fijar versiones compatibles cuando se inicie el desarrollo.

El cliente usará la URL base real del LRS y `GET /statements`, con la autenticación y cabecera de versión xAPI requeridas. Seguirá la paginación `more`, validando el destino antes de enviar credenciales, y gestionará tiempos de espera y errores. La consulta debe cubrir todos los datos necesarios y deduplicar por ID de statement.

Proponer entonces un endpoint para consultar grupos y otro para solicitar el DFG con grupo, intervalo y umbral. El contrato fijará nombres de parámetros, validación, tipo `image/svg+xml` y respuestas cuando no haya datos o falle el LRS. No son endpoints implementados todavía.

**Evidencia de finalización:** consulta real correcta, configuración segura y pruebas de paginación, errores y normalización.

## 4. Construir trazas y generar el DFG

Preparar eventos con al menos ID de caso, actividad y tiempo. Agrupar por partida, ordenar y adaptar al formato de PM4Py: por ejemplo, columnas `case:concept:name`, `concept:name` y `time:timestamp` si se usa un DataFrame. Registrar las reglas para empates y datos incompletos.

Descubrir el DFG de frecuencias antes de filtrar sus aristas. La propuesta es mostrar `(a,b)` si su frecuencia es `>= umbral`, sin recalcularla tras el filtro. Decidir por separado cómo representar nodos sin aristas visibles e inicios/finales; no inventar conexiones para mantener conectado el grafo. Verificar el renderizador y Graphviz si la vía elegida lo necesita.

Ejemplo de aceptación para la propuesta de frecuencia absoluta:

```text
Partida 1: A → B → A → B
Partida 2: A → C → B

Conteos: A→B = 2; B→A = 1; A→C = 1; C→B = 1.
Con umbral 2 solo permanece A→B y su etiqueta sigue siendo 2.
```

Este ejemplo distingue ocurrencias de transiciones de número de partidas. Añadir casos de actividad única, bucles y partidas distintas para comprobar que nunca se conectan entre sí.

**Evidencia de finalización:** conteos conocidos correctos y SVG válido que respeta el umbral, además de contraste con una muestra real anonimizada.

## 5. Construir la página de consulta

Propuesta inicial: HTML, CSS y JavaScript, preferiblemente servido por el mismo backend para simplificar la ejecución. Añadir selector de grupo, fechas y horas, zona horaria visible y umbral entero. Validar intervalo y umbral también en el servidor.

Mostrar carga, errores comprensibles, ausencia de partidas y ausencia de aristas tras el filtro. Tratar las etiquetas procedentes del LRS como datos no confiables y elegir una forma segura de generar y mostrar SVG. El navegador solo se comunica con el backend del visor y no recibe secretos del LRS.

**Evidencia de finalización:** los filtros producen el DFG esperado y los estados de error/vacío son comprensibles.

## 6. Validar el flujo y documentar el arranque

Ejecutar pruebas unitarias de conteos y filtros, pruebas de integración del cliente LRS y una comprobación completa desde una partida real hasta el SVG mostrado. Contrastar manualmente un caso pequeño con los eventos originales y probar los límites temporales.

Documentar las versiones, instalación, variables necesarias sin valores secretos, arranque y pruebas. Guardar instrucciones cloud reproducibles cuando se hayan ejecutado con éxito; los procesos deben arrancarse de nuevo en futuras tareas. La publicación o despliegue se abordará cuando se defina su destino.

**Evidencia de finalización:** otra sesión puede arrancar el proyecto siguiendo instrucciones verificadas; se distinguen claramente pruebas pasadas, pendientes y limitaciones.

## Fuera del alcance inicial

Salvo nueva necesidad, posponer métricas de rendimiento temporal, animación de trazas, edición del grafo y almacenamiento analítico adicional. Autenticación del visor, despliegue y acceso de otros usuarios se concretarán según el uso previsto. No confundir esa posible autenticación con las credenciales de lectura del LRS, necesarias para la integración.
