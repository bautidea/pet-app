# Harness de pet-app

El harness reúne las instrucciones que guían el desarrollo de pet-app. Un único ejecutor conserva el objetivo del pedido mientras consulta la documentación, selecciona las skills de cada tarea y comprueba el resultado.

## Cómo iniciar una tarea

Con `general-harness/` junto a `pet-app/` y accesible en modo lectura, abrí `pet-app/` y describí la tarea en el chat. El [AGENTS.md raíz](../AGENTS.md) es el punto de entrada para pedidos como este.

> A partir del plan de trabajo, compará dos perfiles ficticios para un dueño que necesita cuidado para un perro grande. Indicá qué dato le permite elegir y qué falta definir.

El [plan de trabajo](../docs/plan-de-trabajo.md#primera-entrega-técnica) usa el tamaño del perro como ejemplo. El resultado esperado es una comparación que identifique al cuidador que admite perros grandes y deje abierta la decisión sobre los campos definitivos del perfil.

## Cómo se eligen las skills

El [selector](../../general-harness/.skills/using-superpowers/SKILL.md) consulta la [tabla de tareas](../../general-harness/skills-por-tarea.md) cada vez que cambia la operación. Al definir una respuesta HTTP corresponde `api-design-principles`. Al editar código TSX se combinan `ponytail` y `typescript-best-practices`. Para comprobar el recorrido en el navegador se aplica `webapp-testing`.

Al crear o actualizar un README, [github-readme-generator](../../general-harness/.skills/github-readme-generator/SKILL.md) contrasta las instrucciones y los ejemplos con los archivos del proyecto. Si pedís una auditoría, devuelve los hallazgos y las correcciones sugeridas.

## Dónde consultar cada decisión

| Documento | Qué contiene |
| --- | --- |
| [Lineamientos originales](contexto-inicial-me.md) | Primera lectura del ejecutor. Define el objetivo del producto, el stack de referencia y el desarrollo progresivo. |
| [Flujo de trabajo](../../general-harness/workflow.md) | Pasos para delimitar la entrega, resolver dudas y verificar el resultado. |
| [Acuerdos del proyecto](memory/proyecto.md) | Decisiones posteriores aprobadas por el usuario y cuestiones pendientes. |
| [Estado de la sesión](context-session/actual.md) | Último avance y punto de partida para retomar el trabajo. |
| [Catálogo de skills](../docs/skills-del-proyecto.md) | Aporte de las skills principales, agrupadas por tipo de tarea. |
| [Auditoría de skills](../../general-harness/auditoria-skills.md) | Evaluación de los paquetes compartidos y precauciones de uso. |

Las guías de [frontend](../frontend/AGENTS.md), [backend](../backend/AGENTS.md), [documentación](../docs/AGENTS.md) y [mantenimiento del harness](AGENTS.md) detallan las convenciones de cada área.

## Referencias de diseño

La entrada breve que dirige a documentación específica sigue la [experiencia de OpenAI con Codex](https://openai.com/index/harness-engineering/). La nota de sesión y la verificación por incrementos se apoyan en el [trabajo de Anthropic sobre continuidad entre sesiones](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents).
