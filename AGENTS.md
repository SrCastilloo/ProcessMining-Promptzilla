# Instrucciones para trabajar en este repositorio

## Lectura al comenzar

1. Leer este archivo, `MEMORY.md`, `TODO.md` y `PLAN.md` antes de implementar.
2. Comprobar el estado de Git y los archivos existentes; conservar el trabajo del usuario.
3. Contrastar la documentación con el código y los datos disponibles. La memoria describe lo observado; no garantiza que los accesos o el estado sigan vigentes.

## Objetivo y alcance actual

Desarrollar un visor de grafos de sucesión directa (DFG) de partidas de Promptzilla, a partir de eventos xAPI consultados en un LRS. El backend será Python y usará PM4Py; el frontend ofrecerá filtros de grupo, intervalo temporal y umbral de frecuencia, y mostrará un SVG.

La tarea actual es preparar documentación. Todavía no se ha recibido acceso al repositorio del juego ni al LRS. No dar por ejecutado el juego, recibidos los eventos o implementada la aplicación. No confundir este repositorio del visor con el repositorio de Promptzilla, cuya ubicación está pendiente.

## Forma de trabajar

- Comunicarse y mantener esta documentación en español.
- Usar el checkout existente. Cada tarea cloud está aislada; no crear worktrees salvo petición explícita del usuario.
- Avanzar por los hitos de `TODO.md`; actualizar sus casillas solo con evidencia de realización.
- Marcar las propuestas y decisiones pendientes como tales. No inventar campos xAPI, identificadores de partida, grupos, endpoints del proveedor ni credenciales.
- Cuando llegue el juego, leer sus instrucciones, manifiestos y scripts antes de elegir herramientas o instalar dependencias.
- Mantener una implementación inicial sencilla. Python y PM4Py son requisitos; FastAPI y un frontend HTML/JavaScript son propuestas pendientes de validar.
- Registrar en `MEMORY.md` las decisiones confirmadas, sus motivos, los comandos verificados y los bloqueos; mantener `PLAN.md` y `TODO.md` coherentes.
- Durante onboarding, conservar código, pruebas, manifiestos y lockfiles existentes; la implementación se hará cuando corresponda a una tarea de desarrollo.

## Datos y seguridad

- Las credenciales del LRS se usan exclusivamente en el backend mediante configuración segura, nunca en el navegador o el repositorio.
- No escribir secretos en Markdown, fixtures, logs o commits; documentar solo nombres de variables. Inspeccionar las configuraciones existentes antes de pedir nuevas credenciales.
- Usar muestras sintéticas o anonimizadas para pruebas; no versionar identidades de jugadores ni exportaciones reales del LRS.
- Verificar TLS y limitar las peticiones y la paginación a destinos de confianza. No enviar autenticación a una URL arbitraria devuelta por `more`.

## Corrección del análisis

- Una partida debe corresponder a un caso; identificarla con evidencia del esquema real, no solo por jugador.
- Ordenar los eventos con una regla documentada y tratar explícitamente timestamps ausentes o empatados.
- Deduplicar por identificador de statement; no colapsar repeticiones legítimas de una actividad.
- No unir eventos de partidas distintas ni crear transiciones falsas al recortar o eliminar eventos.
- El significado del intervalo temporal debe confirmarse antes de implementar el filtrado definitivo. Los parámetros temporales del LRS no se deben asumir equivalentes al tiempo del evento.
- El umbral propuesto cuenta ocurrencias de transiciones y conserva los pesos originales de las aristas visibles; confirmar esta definición con el usuario.

## Verificación

- Probar transformación xAPI → trazas y conteos con casos sintéticos de resultado conocido.
- Cubrir paginación, duplicados, grupos, fechas, límites del umbral y ausencia de resultados.
- Validar que el SVG representa los conteos calculados y que las etiquetas se escapan de forma segura.
- La integración real requiere una partida de prueba y su consulta en el LRS. Distinguir pruebas sintéticas, integración real y comprobaciones pendientes.
