# Lista de trabajo

Las casillas completadas reflejan acciones realizadas, no planes. Cada hito se detalla en `PLAN.md`.

## 0. Preparar el trabajo

- [x] Documentar objetivos, alcance actual y accesos pendientes.
- [x] Crear instrucciones de agentes, memoria y plan de desarrollo.
- [x] Comprobar el estado inicial del repositorio del visor.
- [ ] Recibir acceso al repositorio de Promptzilla y verificar su revisión de trabajo.
- [ ] Identificar LRS, permisos, configuración existente y acceso seguro.

## 1. Ejecutar el juego y verificar xAPI

- [ ] Inspeccionar documentación, dependencias y servicios del juego.
- [ ] Instalar y arrancar Promptzilla según sus instrucciones.
- [ ] Realizar una partida de prueba identificable.
- [ ] Comprobar en el LRS los eventos de esa partida, incluido su inicio y fin si existen.
- [ ] Preparar una muestra anonimizada y documentar el esquema observado.

## 2. Definir los datos y las reglas

- [ ] Confirmar campos de partida, actividad, grupo y tiempo.
- [ ] Acordar límites y significado del filtro temporal y zona horaria.
- [ ] Acordar frecuencia de transiciones, umbral y tratamiento de nodos/inicio/fin.
- [ ] Definir política para partidas incompletas, duplicados, anulaciones y eventos inválidos.
- [ ] Documentar contrato de API, errores y datos de prueba con resultados esperados.

## 3. Construir el backend y el cliente LRS

- [ ] Elegir versiones compatibles, instalar dependencias y registrar configuración reproducible.
- [ ] Implementar configuración de credenciales exclusiva del backend.
- [ ] Implementar consulta xAPI con versión, autenticación, paginación y tiempos de espera.
- [ ] Comprobar consulta real y pruebas de paginación, errores y deduplicación.

## 4. Construir trazas y DFG

- [ ] Transformar statements en eventos normalizados con referencia a su origen.
- [ ] Agrupar por partida, aplicar reglas temporales y ordenar con criterio determinista.
- [ ] Verificar trazas con muestras sintéticas y una partida real anonimizada.
- [ ] Descubrir DFG de frecuencias con PM4Py y aplicar el umbral acordado.
- [ ] Renderizar SVG y comprobar las dependencias de renderizado, como Graphviz si procede.
- [ ] Probar conteos, bucles, fronteras del umbral, ausencia de datos y SVG válido.

## 5. Crear el frontend

- [ ] Obtener y mostrar grupos desde una fuente definida.
- [ ] Añadir filtros de grupo, fecha/hora inicial y final, zona horaria y umbral.
- [ ] Validar entradas en frontend y backend.
- [ ] Solicitar y mostrar el SVG con estados de carga, error y ausencia de resultados.
- [ ] Comprobar que el navegador no recibe credenciales del LRS.

## 6. Validar y entregar

- [ ] Verificar el flujo partida → LRS → trazas → DFG → navegador.
- [ ] Comparar manualmente las transiciones de una muestra con el resultado visible.
- [ ] Probar filtros y confirmar que no crean transiciones artificiales.
- [ ] Documentar instalación, arranque, configuración y pruebas realmente ejecutadas.
- [ ] Actualizar memoria, decisiones pendientes y limitaciones conocidas.
- [ ] Guardar instrucciones cloud de instalación/arranque cuando existan comandos verificados.
