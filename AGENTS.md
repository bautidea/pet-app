# Cómo trabajar en pet-app

Al recibir una tarea o cambiar de responsabilidad, leé [el selector de skills](harness/.skills/using-superpowers/SKILL.md). Aplicá automáticamente las entradas que correspondan a tu rol y a la operación actual. La regla también alcanza a los agentes que trabajan en frontend y backend.

Para asignar el trabajo, usá la [distribución de skills por agente](harness/skills-por-agente.md). Identificá qué perfil se ocupa de cada etapa y combiná las skills compartidas con las de ese perfil según la operación. La responsabilidad puede cambiar aunque sigas en el mismo directorio.

Para desarrollar el producto o modificar el propio harness, seguí el [flujo de trabajo](harness/README.md). Al iniciar o retomar una sesión de desarrollo, consultá el [estado actual](harness/context-session/actual.md) y contrastalo con los archivos de la tarea.

Para decidir alcance o incorporar una tecnología, consultá los [acuerdos del proyecto](harness/memory/proyecto.md). El pedido vigente del usuario puede actualizarlos. Los archivos `AGENTS_DRAFT.md` y `DRAFT_AGENTS.md` son material de referencia de otro producto. Consultalos únicamente cuando toque preparar instrucciones específicas de un área.

## Instrucciones por directorio

Antes de intervenir en un directorio, leé su guía además de esta. Si una tarea abarca varias áreas, aplicá cada guía a la parte que le corresponde.

| Área | Cuándo consultar su guía |
| --- | --- |
| [Frontend](frontend/AGENTS.md) | Diseñar, implementar o verificar lo que ve y puede hacer un dueño o cuidador en la web. |
| [Backend](backend/AGENTS.md) | Trabajar sobre un contrato HTTP, una regla de negocio, acceso a datos o permisos. Para cambios de contrato, revisá también cómo los consume el frontend. |
| [Documentación](docs/AGENTS.md) | Especificar un comportamiento del producto o explicar una decisión técnica al equipo. |
| [Harness](harness/AGENTS.md) | Mantener las instrucciones de los agentes, la selección de skills o la continuidad entre sesiones. |

## Criterios compartidos al implementar

- Reutilizá las herramientas y convenciones presentes en el área. Antes de sumar una dependencia, identificá qué parte del incremento la necesita y por qué lo existente resulta insuficiente. Tomá los comandos y el gestor de paquetes de la configuración real del proyecto.
- Cuando un servicio necesite configuración, concentrá su lectura y validación en un punto. Un valor obligatorio ausente debe producir un error que identifique el ajuste pendiente sin revelar su contenido.
- Al cambiar un comportamiento compartido, revisá sus consumidores y verificá el resultado desde el punto de entrada que usarían. Explicá en español qué cambió para el usuario o para quien desarrolla la aplicación.
