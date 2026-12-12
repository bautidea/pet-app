# Flujo de trabajo

El mismo ejecutor realiza y verifica todas las operaciones del pedido. Conservá el objetivo, las decisiones y la evidencia al pasar de una operación a otra.

## 1. Entender la entrega

Partí de los [lineamientos originales](contexto-inicial-me.md) y contrastalos con los [acuerdos posteriores](memory/proyecto.md). Ante una diferencia, aplicá el cambio solo si consta la aprobación expresa del usuario para ese punto. Una sugerencia del plan, una plantilla o una actualización de un README por sí solas no modifican el stack.

Identificá qué pide el usuario y qué resultado permitiría darlo por cumplido. Para una consulta, respondé con la evidencia pertinente. Para una tarea de desarrollo, revisá el [estado de la sesión](context-session/actual.md) y los archivos que describen o implementan el comportamiento.

Si falta una decisión que cambia el resultado, aplicá `grill-with-docs`. Explicá qué depende de esa decisión, preguntá lo mínimo necesario y avanzá con lo que pueda resolverse de forma independiente.

Al iniciar o retomar el desarrollo de la aplicación, consultá el [plan completo de seis secciones](memory/proyecto.md#plan-de-desarrollo-acordado). Ubicá el incremento en el [roadmap](../docs/plan-de-trabajo.md#las-diez-etapas), seguí el [ciclo de trabajo](../docs/plan-de-trabajo.md#ciclo-de-trabajo-por-incremento) y contrastá el resultado con el criterio de la etapa antes de marcarla como completada.

## 2. Ejecutar por operación

Dividí el pedido en los pasos necesarios para alcanzar el resultado. Ordenalos por sus dependencias. Una corrección de texto puede resolverse en un paso. Un cambio de contrato requiere revisar qué envía el cliente, qué acepta el servidor y cómo se refleja la respuesta en la interfaz.

Aplicá estos pasos a cada operación, incluida la verificación.

1. Identificá la acción concreta y consultá la guía de cada [área afectada](../AGENTS.md#instrucciones-por-directorio). Conservá los criterios de aceptación de la tarea.
2. Aplicá el [selector](.skills/using-superpowers/SKILL.md) con la [tabla de tareas](skills-por-tarea.md). Leé las skills que correspondan a la acción y a la tecnología utilizada. Si al investigar cambia la acción, repetí la selección.
3. Usá las herramientas previstas para ese paso. Comprobá e instalá únicamente las dependencias necesarias para la entrega actual y explicá qué resuelve cada incorporación. Ejecutá el cambio acotado al objetivo.

## 3. Verificar y corregir

| Resultado pedido | Comprobación pertinente |
| --- | --- |
| Documento o instrucción | Recorré sus enlaces y contrastá la regla con un caso concreto. |
| Actualización de un README | Limitá la edición al alcance pedido. Verificá que el README raíz conserve el stack completo y sus condiciones de uso, incluso cuando falte instalar una herramienta. Distinguí lo previsto de lo que ya se puede ejecutar. |
| Cambio de interfaz | Comprobá en el navegador el recorrido afectado y el estado de error relevante. |
| Cambio de API | Probá una solicitud válida y el rechazo esperado. Revisá la compatibilidad con el cliente. |
| Cambio de persistencia | Comprobá la regla o migración en una base de prueba aislada. |
| Funcionalidad que cruza varias áreas | Además de comprobar cada parte, verificá el resultado desde el punto de entrada del usuario. |

Si una comprobación falla, volvé a la operación responsable, ajustá la selección y repetí la prueba. Si falta un requisito para ejecutarla, registrá qué quedó pendiente y por qué. Cerrá cuando cada resultado pedido tenga evidencia o un impedimento concreto.

## 4. Dejar continuidad

- Si se confirma o modifica un criterio duradero, actualizá los [acuerdos](memory/proyecto.md) y enlazá la especificación existente cuando corresponda. Mantené las alternativas en evaluación identificadas como propuestas.
- Si un avance, bloqueo o verificación cambia el próximo paso, actualizá el [estado de la sesión](context-session/actual.md). Reemplazá lo superado y conservá los pendientes relevantes. Usá ejemplos ficticios y omití credenciales y datos personales.
- Respondé en español con el resultado, las comprobaciones realizadas y los puntos abiertos. Al introducir un concepto full-stack, explicá cómo interviene en la funcionalidad.
