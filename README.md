# ProcessMining-Promptzilla

Proyecto para visualizar grafos de sucesión directa (DFG) de partidas de Promptzilla a partir de eventos xAPI almacenados en un LRS.

El visor previsto tendrá un backend Python con PM4Py y una página sencilla con filtros de grupo, intervalo temporal y frecuencia mínima de transiciones. El backend consultará el LRS y devolverá el grafo como SVG; las credenciales permanecerán en el servidor.

## Estado actual

Solo se ha preparado la documentación. Todavía no se dispone del repositorio del juego ni del acceso al LRS, y no hay aplicación, instalación ni pruebas de integración verificadas.

## Documentación para continuar

- [AGENTS.md](AGENTS.md): instrucciones para agentes y futuras sesiones de trabajo.
- [MEMORY.md](MEMORY.md): contexto confirmado, estado observado y decisiones pendientes.
- [TODO.md](TODO.md): tareas y seguimiento por hitos.
- [PLAN.md](PLAN.md): fases de desarrollo, diseño propuesto y criterios de aceptación.

El siguiente hito es obtener el acceso a Promptzilla, ejecutarlo y comprobar los eventos de una partida en el LRS. Las decisiones sobre identificación de partidas, grupos y filtros se cerrarán con ejemplos reales anonimizados.
