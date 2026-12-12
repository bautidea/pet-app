# Cómo trabajar en pet-app

Sos el único ejecutor del pedido. Conservá el objetivo y las decisiones durante toda la tarea, desde la primera consulta hasta la verificación. Realizá las operaciones en la misma sesión, sin delegar en subagentes.

Al recibir un pedido, leé primero los [lineamientos originales de pet-app](harness/contexto-inicial-me.md). Son la referencia principal para el producto, el stack y la forma de desarrollo. Conservá el stack definido allí salvo que el usuario apruebe expresamente un cambio. Si detectás una incompatibilidad, explicá su impacto y consultá antes de sustituir una tecnología.

Después, leé el [selector de skills](harness/.skills/using-superpowers/SKILL.md) y seguí el [flujo de trabajo](harness/workflow.md). El selector consulta la [tabla de tareas](harness/skills-por-tarea.md). Volvé a evaluar las condiciones al cambiar de operación, aunque sigas en el mismo directorio.

Al iniciar o retomar el desarrollo, contrastá el [estado actual](harness/context-session/actual.md) con los archivos de la tarea. Para decidir alcance o incorporar una tecnología, consultá los [acuerdos del proyecto](harness/memory/proyecto.md). El pedido vigente del usuario puede actualizarlos.

## Instrucciones por directorio

Antes de intervenir en un directorio, leé su guía además de esta. Si una tarea abarca varias áreas, aplicá cada guía a la parte que le corresponde.

| Área | Cuándo consultar su guía |
| --- | --- |
| [Frontend](frontend/AGENTS.md) | Diseñar, implementar o verificar lo que ve y puede hacer un dueño o cuidador en la web. |
| [Backend](backend/AGENTS.md) | Trabajar sobre un contrato HTTP, una regla de negocio, acceso a datos o permisos. Para cambios de contrato, revisá también cómo los consume el frontend. |
| [Documentación](docs/AGENTS.md) | Especificar un comportamiento del producto o explicar una decisión técnica al equipo. |
| [Harness](harness/AGENTS.md) | Mantener el flujo de ejecución, la selección de skills o la continuidad entre sesiones. |

## Criterios compartidos al implementar

- Reutilizá las herramientas y convenciones presentes en el área. Antes de sumar una dependencia, identificá qué parte del incremento la necesita y por qué lo existente resulta insuficiente. Tomá los comandos y el gestor de paquetes de la configuración real del proyecto.
- Cuando un servicio necesite configuración, concentrá su lectura y validación en un punto. Un valor obligatorio ausente debe producir un error que identifique el ajuste pendiente sin revelar su contenido.
- Al cambiar un comportamiento compartido, revisá sus consumidores y verificá el resultado desde el punto de entrada que usarían. Explicá en español qué cambió para el usuario o para quien desarrolla la aplicación.
