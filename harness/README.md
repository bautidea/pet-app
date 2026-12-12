# Guía de desarrollo de pet-app

El harness organiza el trabajo del agente que abre este proyecto. La entrada es [AGENTS.md](../AGENTS.md). Podés pedir una tarea en español, por ejemplo «definamos qué necesita ver un dueño en el perfil de un cuidador». El agente consulta el contexto, selecciona las skills locales y entrega el resultado que corresponde a ese pedido. Definir los datos de un perfil puede resolverse en documentación antes de crear una pantalla.

## Cómo se trabaja una tarea

1. **Recuperar el contexto.** Leé el [estado de la sesión](context-session/actual.md) y los [acuerdos](memory/proyecto.md) pertinentes. Ubicá los archivos que materializan el comportamiento actual. Si la sesión previa dejó una comprobación pendiente, retomála cuando sea relevante para el pedido vigente.
2. **Delimitar la entrega.** Identificá quién necesita el cambio, qué podrá hacer al terminar y cómo comprobarlo. Para tareas técnicas, el resultado puede ser un contrato, una decisión documentada o una prueba que reproduzca un problema. Si el pedido abarca varios pasos, hacelos en incrementos verificables.
3. **Resolver lo que falta.** Consultá primero la evidencia local. Si aún hay dos respuestas plausibles que cambian el resultado, aplicá `grill-with-docs`: explicá la diferencia práctica y preguntá por la decisión mínima. Mientras esperás, avanzá en lo independiente. Una opción sugerida adquiere estado de acuerdo cuando el usuario la confirma.
4. **Asignar las skills por agente.** Ubicá cada etapa en la [distribución por agente](skills-por-agente.md) y aplicá el [selector](.skills/using-superpowers/SKILL.md) a la operación concreta. Un mismo agente puede cubrir varios perfiles en secuencia. Si el cambio cruza la interfaz y el servidor, backend define el contrato, frontend comprueba cómo consumirlo y QA verifica el resultado acordado. Incorporá una dependencia cuando el incremento la use y explicá qué resuelve.
5. **Comprobar el resultado.** Usá la evidencia adecuada a la entrega. Para documentación, recorré sus enlaces y aplicá las reglas a un caso concreto. Para una API, comprobá una solicitud representativa y el error relevante. Para un recorrido ya implementado, verificá en el navegador qué puede hacer el usuario. Usá los comandos disponibles en el proyecto. Si algo falla, corregilo y repetí la comprobación o registrá el impedimento exacto.
6. **Cerrar y dejar continuidad.** Informá en español qué cambió, cómo lo verificaste y qué queda abierto. Explicá un concepto full-stack cuando resulte necesario para entender la decisión. Si cambió el estado del desarrollo, actualizá la nota de sesión con el resultado, la evidencia y el punto desde el que continuar.

## Qué se conserva entre sesiones

| Archivo | Cuándo escribir |
| --- | --- |
| [Acuerdos del proyecto](memory/proyecto.md) | Cuando el usuario confirma o modifica un criterio que seguirá aplicando. Anotá qué se decidió, por qué y qué propuesta reemplaza, si corresponde. Si ya existe una especificación de ese tema, enlazala. |
| [Estado de la sesión](context-session/actual.md) | Cuando un avance, bloqueo o verificación cambie el próximo paso. Reemplazá la información superada y conservá los pendientes relevantes. Al confirmar una decisión duradera, enlazá el acuerdo. |
| [Selector](.skills/using-superpowers/SKILL.md) y [auditoría](auditoria-skills.md) | El selector determina la activación. Consultá la auditoría al evaluar cobertura o revisar una incorporación. |

Guardá sólo información del proyecto necesaria para continuar. Los ejemplos de dueños, cuidadores o mascotas deben usar datos ficticios. El registro de sesión puede referenciar una prueba por su nombre sin copiar datos personales ni credenciales.

## Por qué este diseño encaja con pet-app

OpenAI documentó que un archivo de entrada breve permite dirigir al agente a las fuentes pertinentes del repositorio. En pet-app ya existe un selector por rol y tarea. Mantener una única tabla de activación permite que una corrección allí alcance a frontend, backend y QA. [Experiencia de OpenAI con Codex](https://openai.com/index/harness-engineering/)

Anthropic observó dos problemas al desarrollar entre sesiones: intentar implementar demasiadas funciones de una vez y dar por terminado trabajo pendiente. En pet-app, cada incremento tiene un resultado comprobable y la nota de sesión conserva la evidencia y las preguntas abiertas. Esto permite empezar por definir el producto aun antes de contar con servicios ejecutables. [Investigación de Anthropic](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)
