# Skills por agente

Al iniciar una tarea, elegí el perfil que corresponde al resultado pedido. Para cada operación, considerá sus skills compartidas y las de su perfil. Aplicá sólo las que cumplan la condición del [selector](.skills/using-superpowers/SKILL.md). Si el mismo agente pasa de especificar a implementar o probar, repetí la selección para esa etapa. Una skill compartida se lee una vez por operación.

## Skills compartidas

| Cuándo | Skills que corresponden a cualquier agente |
| --- | --- |
| Al recibir una tarea o cambiar de responsabilidad | `using-superpowers` selecciona las skills locales. |
| Al comunicarse con el usuario | `i-have-adhd` y `humanizer` se aplican juntas a cada respuesta. |
| Cuando queda una decisión material después de consultar la documentación | `grill-with-docs`. Si la decisión requiere una entrevista con varias preguntas relacionadas, también `grilling`. |
| Al definir vocabulario del dominio o registrar una decisión de diseño acordada | `domain-modeling`. |
| Al redactar instrucciones o archivos que consume exclusivamente el harness | `writing-for-agents`. |
| Antes de escribir o modificar código, SQL, pruebas o scripts | `ponytail`. |
| Al revisar un cambio, auditar código de todo el proyecto o inventariar deuda documentada | `ponytail-review`, `ponytail-audit` o `ponytail-debt`, respectivamente. |
| Ante un pedido explícito de ayuda sobre Ponytail o de su benchmark publicado | `ponytail-help` o `ponytail-gain`, respectivamente. |

## Perfiles y skills de especialidad

| Agente | Responsabilidad | Skills de especialidad según la operación |
| --- | --- | --- |
| Coordinación del harness | Delimitar la tarea, asignar una responsabilidad a cada etapa y mantener instrucciones y memoria. | Usa las compartidas. Al editar un AGENTS.md aplica `writing-for-agents`. |
| Documentación | Explicar al equipo el comportamiento del producto y sus decisiones. | Usa las compartidas. Aplica `domain-modeling` al definir términos o registrar una decisión acordada. Si debe decidir alcance, entra el perfil Producto. |
| Producto | Definir qué problema resolver y comparar alternativas para dueños y cuidadores. | `principle-experience-first` para decisiones de producto. `brand` para un encargo de marca con fuente y activos definidos. `slides` para una presentación solicitada. |
| UX | Diseñar o revisar una interacción antes o durante su implementación. | `principle-experience-first` para alternativas de interacción, `ui-ux-pro-max` para decisiones visuales y de accesibilidad, `frontend-design` para pantallas o componentes y `design-system` para especificaciones y estilos compartidos. `brand` y `slides` tienen las mismas condiciones que en Producto. |
| Frontend | Implementar o revisar el comportamiento visible en la web. | Diseño e interacción con `principle-experience-first`, `ui-ux-pro-max`, `frontend-design` y `design-system`. Componentes y estilos con `shadcn` y `ui-styling`. React y TypeScript con `vercel-react-best-practices`, `vercel-composition-patterns` y `typescript-best-practices`. Contrato HTTP con `api-design-principles`. Revisión de interfaz con `web-design-guidelines` y pruebas en navegador con `webapp-testing`. Si se adopta Better Auth, `create-auth` para la integración inicial y `better-auth-best-practices` para configuración y sesiones. |
| Backend | Implementar o revisar contratos, reglas del servidor, persistencia y acceso. | `api-design-principles` para HTTP, `supabase-postgres-best-practices` para PostgreSQL, `python-testing-patterns` para pytest y `typescript-best-practices` cuando interviene TypeScript. Si se adopta Better Auth, `create-auth` para integrarlo, `better-auth-best-practices` para configurarlo y `better-auth-security-best-practices` para revisar su seguridad. |
| QA | Comprobar un contrato, una regla o un recorrido desde el punto de entrada pertinente. | `webapp-testing` para recorridos locales, `web-design-guidelines` para accesibilidad e interacción, `api-design-principles` para contratos, `python-testing-patterns` para pytest, `typescript-best-practices` para pruebas o revisiones en TypeScript y `supabase-postgres-best-practices` para garantías de base de datos. `better-auth-security-best-practices` cubre la revisión de seguridad si el proyecto adopta Better Auth. |

Los paquetes `design` y `banner-design` están inactivos para todos los perfiles, incluso si otra skill los menciona.

## Ejemplo de cambio de responsabilidad

Ante «permitir que el cuidador edite las condiciones de su servicio», Backend define qué campos acepta la API y qué permiso necesita con `api-design-principles`. Frontend usa ese mismo contrato para enviar los cambios y representar el resultado. Si edita TSX, aplica también `typescript-best-practices`. QA usa `webapp-testing` para comprobar en el navegador que el cuidador puede guardar y volver a ver sus condiciones. Si QA escribe la prueba, aplica también `ponytail`. La sola mención de un permiso mantiene pendiente la elección del proveedor de autenticación.
