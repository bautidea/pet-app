# Cómo trabajar en pet-app

Al recibir un pedido, leé primero los [lineamientos originales de pet-app](harness/contexto-inicial-me.md). Son la referencia principal para el producto, el stack y la forma de desarrollo. Conservá el stack definido allí salvo que el usuario apruebe expresamente un cambio. Si detectás una incompatibilidad, explicá su impacto y consultá antes de sustituir una tecnología.

Usá un único ejecutor. Tomá la raíz Git del proyecto activo como base, incluso desde una subcarpeta. Resolvé `../general-harness/` desde esa raíz. Leé el [flujo común](../general-harness/workflow.md) y aplicá su [selector](../general-harness/.skills/using-superpowers/SKILL.md) al iniciar y al cambiar de operación. Mantené el proyecto activo como directorio de trabajo y destino de su memoria. Si no podés acceder al central, indicá la ruta faltante, conservá las reglas locales y avanzá solo con lo que puedas verificar sin esa dependencia.

Al iniciar o retomar el desarrollo, contrastá el [estado actual](harness/context-session/actual.md) con los archivos de la tarea. Para decidir alcance o incorporar una tecnología, consultá los [acuerdos del proyecto](harness/memory/proyecto.md). El pedido vigente del usuario puede actualizarlos.

Al desarrollar, seguí el [plan aprobado](harness/memory/proyecto.md#plan-de-desarrollo-acordado), ubicá la etapa en el [roadmap](docs/plan-de-trabajo.md#las-diez-etapas) y aplicá el [ciclo por incremento](docs/plan-de-trabajo.md#ciclo-de-trabajo-por-incremento). Comprobá el criterio de cierre antes de avanzar. Al editar README, conservá el stack completo y sus condiciones en la raíz. Explicá los conceptos full-stack según la función que cumplen.

## Instrucciones por directorio

Antes de intervenir en un directorio, leé su guía además de esta. Si una tarea abarca varias áreas, aplicá cada guía a la parte que le corresponde.

| Área | Cuándo consultar su guía |
| --- | --- |
| [Frontend](frontend/AGENTS.md) | Diseñar, implementar o verificar lo que ve y puede hacer un dueño o cuidador en la web. |
| [Backend](backend/AGENTS.md) | Trabajar sobre un contrato HTTP, una regla de negocio, acceso a datos o permisos. Para cambios de contrato, revisá también cómo los consume el frontend. |
| [Documentación](docs/AGENTS.md) | Especificar un comportamiento del producto o explicar una decisión técnica al equipo. |
| [Harness](harness/AGENTS.md) | Mantener la integración local, los acuerdos y la continuidad entre sesiones. |

## Criterios compartidos al implementar

- Reutilizá las herramientas y convenciones presentes en el área. Antes de sumar una dependencia, identificá qué parte del incremento la necesita y por qué lo existente resulta insuficiente. Tomá los comandos y el gestor de paquetes de la configuración real del proyecto.
- Cuando un servicio necesite configuración, concentrá su lectura y validación en un punto. Un valor obligatorio ausente debe producir un error que identifique el ajuste pendiente sin revelar su contenido.
- Al cambiar un comportamiento compartido, revisá sus consumidores y verificá el resultado desde el punto de entrada que usarían. Explicá en español qué cambió para el usuario o para quien desarrolla la aplicación.
